# Firebreak
The human verification gate for AI-generated code. Provenance, chunked review, AST security co-review, and a local merge gate.
[README.md](https://github.com/user-attachments/files/36212297/README.md)
# Firebreak

**AI writes the code. Humans hold the line.**

Firebreak is a local-first verification workbench for AI-authored code. It scans a Git diff, attributes changes to models and prompts where provenance is available, breaks the diff into reviewable chunks, and runs security checks. The local merge gate passes once a human has accepted every chunk and high and critical findings have been fixed and rescanned.

## The Problem

AI can generate changes faster than a person can review them. Firebreak makes the review workload explicit and gives reviewers a way to work through it. The gate does not claim the code is correct. It claims a human finished the verification load that AI volume would otherwise skip.

## Features

- **Provenance.** Use explicit records, commit trailers, Git blame, and AI-generated line markers to identify the origin of changes where evidence is available.
- **Chunking.** Review Python functions and classes identified by AST parsing, JavaScript and TypeScript function and class spans, and remaining diff hunks.
- **Security co-review.** Flag patterns such as shell execution through `os.system()`, SQL string construction, insecure deserialization, non-literal URLs that warrant SSRF review, disabled JWT verification, and recognizable hardcoded secrets.
- **Intent mapping.** Describe allowed changes in `.proofloop/intent.yaml`. Changed files outside the declared scope receive an `intent_gap` flag.
- **Local gate.** Store decisions in SQLite and bind them to a fingerprint of the reviewed repository state. Changes require a new scan and review.

## 100% Local

Your code never leaves your machine during review. Firebreak parses code locally, stores review records in a local SQLite database, and serves the workbench on loopback with FastAPI. Review makes no cloud API calls.

## Install

Use Python 3.11 or newer and Git. From the root of this checkout, run:

```bash
python -m pip install -e ".[dev]"
```

The current prototype installs as `proofloop`. Use that command for the workflow below.

## Quick Start

Initialize the workspace in the Git repository you want to review:

```bash
cd path/to/your/repo
proofloop init
```

Edit `.proofloop/intent.yaml` to describe what the change is allowed to do. After an AI agent edits the code, record provenance on the working-tree diff:

```bash
proofloop record --model "cursor-composer" --prompt "the instruction you actually gave"
```

Stage the changes and scan against an existing base branch:

```bash
git add path/to/changed/files
proofloop scan --base main
```

Start the local workbench and open [127.0.0.1:7840](http://127.0.0.1:7840). Use **a** to accept, **r** to reject, **w** to mark needs work, and **j/k** to move between chunks.

```bash
proofloop serve
```

In a second terminal, from the same repository, run:

```bash
proofloop gate
```

The gate exits with status 1 while chunks are unverified, high or critical findings remain, or the review snapshot is stale.

## What It Checks

- **Line-level uncertainty.** Provenance, security-sensitive operations, nesting, test-file presence, and intent coverage contribute to review priority.
- **Security patterns.** Alongside the AST rules, text rules flag patterns such as unsafe HTML insertion and disabled authentication.
- **Snapshot integrity.** Reviews are bound to file contents, the Git index, HEAD, the base revision, intent, configuration, and provenance. Older scans without a fingerprint fail closed.

## Integrity and Limits

- Each changed chunk requires acceptance. Acceptance never suppresses a high or critical finding.
- Stage new files before scanning. Untracked files, binary changes, and unsupported changes fail explicitly. Deleted lines get their own review units with original line numbers.
- The file endpoint stays within the repository and excludes Git internals. Keep the server bound to loopback.
- Scores rank review priority using heuristics. Test-file presence does not establish execution or coverage, and intent text does not establish correctness.
- The gate does not execute project tests, authenticate reviewers, or transport approvals to CI. A fresh CI scan starts without approvals.

## License

License selection is pending.
