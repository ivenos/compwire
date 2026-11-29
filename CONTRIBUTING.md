# Contributing

Everyone here follows the [Code of Conduct](.github/CODE_OF_CONDUCT.md).

## How to contribute

### Issues

- Ask questions with the Question form.
- Report security issues privately, as [SECURITY.md](.github/SECURITY.md) describes.
- Read the [decisions](docs/decisions/README.md) before you propose a change.
- Bigger changes, new features and anything that touches a decision start as an issue. Wait for the maintainer's go-ahead there before you open a pull request.
- A fix closes its issue. A declined request is closed as not planned and gets a row in the decisions.

### Pull requests

- Small fixes go straight to a pull request.
- One concern per PR, with tests and a changelog entry for behavior changes.
- At most five open pull requests per person. Drafts don't count.
- Only the PR author and the maintainer commit to it.
- `shellcheck` and both test suites must pass.
- Fill in the PR template. The test plan names the role, the scenario and the tests that cover it.
- Pull requests are squash-merged. The PR title becomes the commit, so it follows Conventional Commits.
- Every pull request needs the [Contributor License Agreement](.github/CLA.md).

### AI tools

- AI tools are fine.
- You understand the problem, what your change does and why it's built that way.
- Read and correct everything a tool wrote before you submit it.
- No autonomous agents. A person opens every issue, pull request and comment.
- Fill in "AI assistance" in the PR template.
- Commits name no co-authors besides the PR author and the maintainer. AI tools go in the PR template.

## Development

### Build

There is nothing to compile. The project is `entrypoint.sh` and the image that wraps it:

```bash
docker build -t compwire:test .
```

### Tests

- Unit tests mock `wg` and `wg-quick` and check the generated config. They need neither Docker nor a WireGuard kernel module:

```bash
sh tests/run_tests.sh
```

- Run them under the image's busybox ash as well. The permission cases skip themselves as root:

```bash
tar c entrypoint.sh Dockerfile tests | docker run --rm -i "$(awk '/^FROM /{print $2; exit}' Dockerfile)" sh -c 'mkdir /w && cd /w && tar x && sh tests/run_tests.sh'
```

- Lint:

```bash
shellcheck entrypoint.sh tests/run_tests.sh tests/integration_test.sh
```

- Integration tests start real containers on a Docker bridge network. They need Docker, `NET_ADMIN` and a kernel with WireGuard (5.6 or newer, `modprobe wireguard` if the module is not loaded):

```bash
sh tests/integration_test.sh compwire:test
```

- CI runs lint, the unit suite under the runner's shell and under busybox ash, and the integration tests on amd64 and arm64 before anything is published.

### Code style

- POSIX sh, no bashisms. The image ships busybox ash.
- Quote every expansion. Validate every environment variable before it reaches the config file.
- A comment only earns its place when it records something the code cannot. One or two lines.

### Environment variables

- A new variable touches four places: the validation in `entrypoint.sh`, the line it writes to the config, a case in `tests/run_tests.sh` with an accepted and a rejected value, and a row in the README table for its role.
- A variable that is not in the README does not exist.

### Commits

- Conventional Commits (https://www.conventionalcommits.org/en/v1.0.0/) with a short imperative subject.
- A commit that does more than one thing lists its changes in the body, under the changelog section names as plain words. Changes to CI and tests are listed there too:

```
Added
- genpsk prints a pre-shared key

Changed
- CI runs the unit suite under busybox ash

Fixed
- A trailing comma in an address list went unnoticed
```

### Changelog

- `CHANGELOG.md` follows Keep a Changelog (https://keepachangelog.com/en/1.1.0/), with `Breaking changes` as the first section and `Dependencies` as the last.
- Every commit that changes something for users adds its entry under `Unreleased`. CI, tests and refactoring stay out.
- An entry is one short sentence in plain words that anyone understands. Details belong in the README.
- What users have to act on after an update goes under `Breaking changes`.
- An entry that goes back to an issue or a pull request ends with its number: `(#12)`.

### Coding agents

- Read the [decisions](docs/decisions/README.md) first and open the linked files your change touches.
- If your task goes against a decision, tell the user which one and check whether you bring a case or finding it doesn't cover. Name that case in the pull request.
- Run the commands under Tests. Report what failed or didn't run.
- Fill in "AI assistance" with the tool, the model and what you wrote. The user checks it before submitting.
- Leave the boxes under Checklist and Contributor License Agreement to the user.
- Open a pull request only when the user asks, and as a draft.

## Maintenance

### Decisions

- Every decision is a row in [docs/decisions/README.md](docs/decisions/README.md). IDs count up from ADR-0001.
- A decision with weighed options or consequences for the design also gets a file `NNNN-title-with-dashes.md` in the MADR 4.0.0 minimal format, with `status` and `date` in the front matter. Its row links the file.
- A row that gets a file keeps its ID.
- Decisions aren't rewritten. A change of course gets a new ID, and the old row becomes `superseded by ADR-NNNN`.
- A decision is discussed in its issue and lands with the pull request that implements it.
- `sh .github/scripts/decisions.sh` checks the table against the files.

### Releases

- Run the Release workflow with the new version, such as `1.5.0`. It turns `Unreleased` into that version, tags the commit, publishes the image and builds a draft release with the notes from `CHANGELOG.md`.
- A tag pushed by hand builds the draft too, from the section of its version.
- A merged Alpine patch is released on its own as the next patch version, without a draft. If `Unreleased` lists more than dependencies, it waits for the next release.
- Every release and every tag pushed by hand publishes the image to GHCR and Docker Hub, for amd64 and arm64. A release moves `latest`, a prerelease such as `v2.0.0-rc1` does not. Commits on `main` publish `dev`.
- Every image carries an SBOM and a build provenance signed by GitHub.
- A published release is final. Its tag and files can't change.

### Dependencies

- GitHub Actions and base images stay on version tags, never commit SHAs or digests.
- Alpine carries its full version, such as `3.24.3`, so Renovate sees every patch and merges it on its own.
- Renovate opens the bumps and adds those that reach users to the changelog, not GitHub Actions or test tools. The release adds the numbers of their pull requests. Other PRs leave dependencies alone.
- Renovate also opens fixes for known vulnerabilities in direct dependencies.
