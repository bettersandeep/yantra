# yantra

This repo is the first try. The hackathon entry is lekha: https://github.com/bettersandeep/lekha. The factory lives there, in the folder `yantra/`.

A factory that makes software factories.

A spec and a public test suite go in.
A production line comes out: failing tests become tickets, coding agents make them pass, every pull request gets a Qodo review, and a gate merges or sends the change to a human.

Built for the Qodo Software Factory Hackathon, November 2026.

## Status

Seed commit.
Nothing is built yet.
Every feature after this commit arrives as a GitHub issue and leaves as a reviewed pull request.

## Run

```
go build ./cmd/yantra
./yantra version
```

`yantra referee diff --base main --head HEAD` compares the Go test files of two commits.
It reports removed assertions, deleted tests, new skips and new lint suppressions.
It exits 0 when clean, 1 on findings, and 2 when it could not run.

## Verify

```
go vet ./...
go test -race ./...
```

## License

MIT

`yantra ticket show <number>` reads one GitHub issue through the `gh` tool and prints it as JSON, with its acceptance criteria and scope paths.
`yantra ticket list` does the same for the open issues with the `ticket` label.
A ticket with no acceptance criteria or no scope paths is not ready.
Exit code 0 means ready, 1 means not ready, 2 means that the ticket could not be read.

`yantra referee scope --ticket <number> --base <rev> [--head <rev>]` compares two commits and reports each changed file that is outside the scope paths of the ticket.
A scope path that ends with `/` covers all files below it, and other scope paths match one file exactly.
Exit code 0 means that all changed files are in scope, 1 means findings, 2 means that the check could not run.
