# Git Repository Statistics — developer handoff

This Go service reads a Git checkout to show who contributed, when they were active, and which files changed most often. Git supplies the history. Go turns each commit into counts and serves the results over HTTP. You can run a report once with `GET /stats` or save a scan in memory and ask several questions about it by ID.

## Run your first report

The PowerShell examples assume the service source is at `D:\atad-project-git-stats` and the full Prettier checkout is at `D:\prettier`. If you need the sample data, clone it once with `git clone https://github.com/prettier/prettier.git D:\prettier`.

**With Docker.** Start Docker Desktop and run the following in one terminal. The left side of the mount is the checkout on Windows. The right side is where the service sees it. The `ro` flag makes the mount read-only. Host port 18080 works alongside an application already using 8080.

```powershell
docker run --rm -p 127.0.0.1:18080:8080 -v "D:\prettier:/repos:ro" ghcr.io/bettinagotiu/atad-project-git-stats:v0.1
```

To try your own edits in Docker, run `docker build -t git-stats .` from the source directory and use `git-stats` as the image name in that command.

**From source.** With Go 1.27+ and Git on your PATH and host port 8080 available, run these commands in one terminal. The environment variable points the server at the repository it can inspect.

```powershell
Set-Location D:\atad-project-git-stats
$env:GIT_STATS_ROOT = 'D:\prettier'
go run ./cmd/app --version
go run ./cmd/app
```

**In a second terminal**, use port 18080 for Docker or 8080 for a source run. Start at Prettier's first commit to get a small result you can check by eye.

```powershell
$base = 'http://127.0.0.1:18080'
Invoke-RestMethod "$base/health"
$first = '29627ee520307494c45073701b20ef64effd3a8f'
$report = Invoke-RestMethod "$base/stats?revision=$first"
$report.total_commits
$report.contributors | Format-Table name, commits, lines_added, lines_removed
```

Health should return `status` equal to `ok`, and `total_commits` should be **1**. Drop `revision` to read everything reachable from the current commit (`HEAD`). For a weekly, human-readable report about JavaScript under `src`, run `curl.exe -s "$base/stats?dir=src&glob=*.js&period=week&format=text"`. A full scan can take several minutes on a Windows directory mounted into Docker. Stop the service with Ctrl+C in its terminal.

## Follow one request through the code

1. Open `cmd/app/main.go`. The `run` function loads startup aliases, creates the job store, and starts the web server. In `cmd/app/service.go`, `routes` connects `GET /stats` to a Go function named `liveStats`. A function handling an HTTP request is called a *handler*.
2. Open `cmd/app/stats.go`. `liveStats` reads the query parameters and resolves the checkout path. `reportOptions` validates choices such as `period=week` and constructs a filter and an empty counter for this request.
3. Follow `gitlog.Read` into `internal/gitlog/gitlog.go`. It resolves the revision once and starts a single `git log --numstat` scan. Git emits counts of lines added and removed for each path. The reader processes one commit at a time and calls `options.add` when that commit is ready.
4. Follow `options.add` back to `cmd/app/stats.go`. It checks the merge policy, filters by date and path, applies author aliases, and passes the result to `Counter.Add`. The counter updates three maps keyed by contributor, calendar period, and file path.
5. `Counter.Report` sorts those maps into lists. The handler adds `duration_ms` and writes JSON or plain text. The live request's counters can then be released.

**What the numbers mean.** The small repository in `cmd/app/stats_test.go` makes a good example. It has a root commit adding one line to `hello.txt`, an empty feature commit, and a merge. With `merge_policy=count` the report counts **3 commits, 1 line added, and 1 file touch**. With `ignore` it counts **2 commits** with the same line and file totals. A path filter for `hello.txt` leaves **1 matching commit**. This is why a contributor's commit count and a file's change count can differ.

The service uses author timestamps in UTC. Weeks begin on Monday. Dates in `from` and `to` are inclusive. The default churn list shows the 20 paths touched by the most commits. A binary change adds a file touch and zero measured lines. For author aliases, the service checks a configured email match first, then a name match.

## Work with a saved scan

A job runs in the background so the client can receive an ID before a large scan finishes. Try this against the server above.

```powershell
$body = @{ path = '.'; merge_policy = 'count' } | ConvertTo-Json
$job = Invoke-RestMethod "$base/repositories" -Method Post -ContentType 'application/json' -Body $body
$jobUrl = "$base/repositories/$($job.id)"
do {
    $status = Invoke-RestMethod $jobUrl
    if ($status.state -eq 'analysing') { Start-Sleep -Seconds 2 }
} while ($status.state -eq 'analysing')
if ($status.state -ne 'ready') { throw $status.message }
$status | Select-Object id, commits, analysed_in_ms
(Invoke-RestMethod "$jobUrl/churn?limit=5").churn | Format-Table
```

`POST /repositories` returns **202** when it accepts the job. Once it is ready, `/contributors`, `/activity` and `/churn` under the same job URL reuse its in-memory copy of the history. You can pass an HTTPS URL for a public GitHub repository in place of `path`. The worker reads it from a temporary bare clone and removes the clone afterwards.

`PUT /identities` replaces the current alias rules. The body wraps the list in `{"rules":[...]}`. A startup file supplied through `GIT_STATS_ALIASES` contains the list itself. The next report on an existing job uses the updated rules. On a development instance, `POST /reset` cancels workers, removes all jobs, restores startup rules and starts the next ID at 1. Restarting also clears the in-memory jobs. The [API reference in the main README](README.md#api) lists every route.

## File-by-file walkthrough

Go builds the files in a directory together as a *package*. `cmd/app` contains the executable. The directories under `internal` hold the parts it uses. Files ending in `_test.go` run with `go test`.

### HTTP service

| File | What to look for |
| --- | --- |
| [cmd/app/main.go](cmd/app/main.go) | Starts the server on port 8080, handles the version flag, and gives active requests time to finish during shutdown. |
| [cmd/app/contract.go](cmd/app/contract.go) | Implements the required landing page, health, version, and reset routes and provides the shared JSON response writer. |
| [cmd/app/service.go](cmd/app/service.go) | Connects routes to handlers, resolves paths and symlinks under the configured root, and gives errors a consistent JSON shape. |
| [cmd/app/stats.go](cmd/app/stats.go) | Turns query parameters into report options, runs a live scan, and writes the result with its merge policy and duration. |
| [cmd/app/repositories.go](cmd/app/repositories.go) | Accepts analysis jobs, returns their status by ID, and builds contributor, activity, or churn reports from completed jobs. |
| [cmd/app/identities.go](cmd/app/identities.go) | Reads JSON request bodies and checks a replacement set of alias rules before making it active. |

### Git, counting and state

| File | What to look for |
| --- | --- |
| [internal/gitlog/gitlog.go](internal/gitlog/gitlog.go) | Converts Git output into Go commit and file records, using zero-byte separators so a tab or newline inside a filename survives parsing. |
| [internal/gitlog/remote.go](internal/gitlog/remote.go) | Validates a public GitHub URL, clones its default branch into temporary storage, and passes it to the same reader as a local checkout. |
| [internal/stats/filter.go](internal/stats/filter.go) | Selects commits by author date and selects file changes by exact path, directory subtree, or filename pattern such as `*.go`. |
| [internal/stats/aliases.go](internal/stats/aliases.go) | Builds a lookup table from the rules so that several names or email addresses can count toward one contributor. |
| [internal/stats/stats.go](internal/stats/stats.go) | Counts lines, commits and file touches, tracks each contributor's earliest and latest timestamps, and sorts the finished report. |
| [internal/jobs/store.go](internal/jobs/store.go) | Assigns IDs and protects shared job state with a lock so that polling, worker completion and reset can happen safely at the same time. |
| [internal/version/version.go](internal/version/version.go) | Supplies the same app name, version, commit SHA and build time to `--version` and `GET /version`. |

### Tests and benchmark

| File | What it proves |
| --- | --- |
| [cmd/app/main_test.go](cmd/app/main_test.go) | Checks the required route responses, page identity, and fields in the version JSON. |
| [cmd/app/stats_test.go](cmd/app/stats_test.go) | Builds the three-commit fixture and calls the real live-report handler to check counts, output formats, and bad requests. |
| [cmd/app/repositories_test.go](cmd/app/repositories_test.go) | Follows a job from creation to completion and checks that merge policies, identity updates and reset behave through HTTP. |
| [cmd/app/benchmark_test.go](cmd/app/benchmark_test.go) | Times full and filtered HTTP reports against a pinned Prettier revision and checks the full commit count. |
| [internal/gitlog/gitlog_test.go](internal/gitlog/gitlog_test.go) | Exercises tricky filenames, binary records, empty and merged histories, cancellation, and an optional full Prettier read. |
| [internal/gitlog/remote_test.go](internal/gitlog/remote_test.go) | Checks accepted URL forms and reads a temporary bare repository, the kind of checkout used for remote scans. |
| [internal/stats/stats_test.go](internal/stats/stats_test.go) | Checks contributor totals, merge handling, UTC period boundaries and the ordering of tied paths. |
| [internal/stats/aliases_test.go](internal/stats/aliases_test.go) | Checks that an alternate email, a name and a canonical email all resolve to the same person. |
| [internal/stats/filter_test.go](internal/stats/filter_test.go) | Checks combined date and file filters, including the instant after the last allowed day and invalid filter inputs. |
| [internal/jobs/store_test.go](internal/jobs/store_test.go) | Starts a worker that waits for cancellation, resets the store, and checks that the worker stops and its ID disappears. |

### Build, workflow and course files

| File | What it contains |
| --- | --- |
| [go.mod](go.mod) | Names the module `atad-project` and sets the Go version to 1.27. |
| [Dockerfile](Dockerfile) | Compiles the service in a Go image and copies the binary into an Alpine image with Git, TLS certificates and the unprivileged `app` user. |
| [.dockerignore](.dockerignore) | Excludes Git history, documentation, coverage, executables and credential files from the Docker build context. |
| [.gitignore](.gitignore) | Keeps generated binaries, coverage output and local credential files out of ordinary Git staging. |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | Defines the automated tests, container checks, image publication and release steps described below. |
| [README.md](README.md) | Gives users the setup commands, API reference, and definitions of the reported metrics. |
| [README-HANDOFF.md](README-HANDOFF.md) | Walks a developer through running a scan, finding its implementation, testing changes, and following a release. |
| [docs/README.md](docs/README.md) | Records the course requirements for the architecture note and final Word report. |
| [docs/architecture.md](docs/architecture.md) | Describes the flow of data, what stays in memory, and the reasons for the main design decisions. |
| [docs/benchmark.md](docs/benchmark.md) | Records the reference revision, machine, measured durations, and commands needed to repeat the measurements. |
| [docs/report.docx](docs/report.docx) | Contains the draft course report, with student details and a personal account still pending. |
| `atad.json` | The local course template holds submission metadata and still needs completion. It is untracked in this checkout and absent from a fresh clone of v0.1. |

## Run the tests

From the project root, start with one test you can read and then run the whole suite.

```powershell
go test ./cmd/app -run '^TestLiveStats$' -v
go vet ./...
go test ./... -count=1
```

`-run` selects a test by name. `./...` includes every package in the module. `go vet` checks source code for suspicious constructs, while `go test` executes the test cases. The HTTP tests use temporary Git repositories and Go's in-process HTTP test tools, so you can run them with the server stopped.

To reproduce the Linux CI checks on a machine with a supported race-detector toolchain, run the following from PowerShell. The race detector catches concurrent access to shared data during tests. Coverage counts which statements the suite executed.

```powershell
New-Item -ItemType Directory -Force coverage | Out-Null
go test -race -coverprofile=coverage/coverage.out ./...
go tool cover -func=coverage/coverage.out
```

For the large-repository check, set `PRETTIER_REPO` to the full local checkout. The integration test and benchmark use `6ba1dee64a6cacabd237746f9c62060b10747aed`. The full report at that revision should count **12,148 commits**. The recorded native median was **26.601 seconds**. Use your own measurements when comparing machines.

```powershell
$env:PRETTIER_REPO = 'D:\prettier'
go test ./internal/gitlog -run '^TestPrettierHistory$' -count=1
go test ./cmd/app -run '^$' -bench BenchmarkPrettier -benchtime=1x -count=3 -timeout 20m
```

## What GitHub runs

There is one GitHub Actions workflow, `CI`, with two jobs on Ubuntu. A job is a group of commands run by GitHub on a fresh machine. In the repository's **Actions** tab, select **CI**, open a run, and expand a step to see its output.

| Trigger | Checks and publication |
| --- | --- |
| Pull request | Runs `test`, then builds and smoke-tests the image. |
| Push to `main` | Runs both jobs and publishes the image to GitHub Container Registry (GHCR) as `0.1-dev` and `latest`. |
| Push a tag matching `v*`, such as `v0.1` | Runs both jobs, publishes the tag and `latest`, then creates the matching GitHub release if it is missing. |

1. **`test`** checks out the code, installs Go 1.27, runs `go vet` and the race-enabled tests, and uploads the coverage profile as the `coverage` artifact that you can download from the run.
2. **`image`** waits for `test` to pass. It builds the Docker image with the exact commit SHA, version and UTC build time, then runs `--version` to check that the binary reports that SHA.
3. The image job starts a container, mounts the checked-out project read-only, calls `/health`, and checks that `/stats?repo=sample` returns a positive commit count. On a publishing trigger, it logs into GHCR with GitHub's built-in workflow token and pushes the image tags. A tag run also uses that token to publish the release.

If the image job is skipped after a test failure, open the first failing step in `test`. If the container starts but a local report returns 422, check that the requested path resolves to a Git checkout inside `GIT_STATS_ROOT`. A 409 on a saved report means the worker is still reading history. Poll the job's status URL and retry when it is `ready`.
