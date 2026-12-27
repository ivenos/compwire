# Contributing

Everyone here follows the [Code of Conduct](.github/CODE_OF_CONDUCT.md).

## How to contribute

### Issues

- Report security issues privately, as [SECURITY.md](.github/SECURITY.md) describes.
- Read the [goals, non-goals and decisions](docs/architecture/README.md) before you propose a change.
- Open an issue first for new features, bigger changes and changes to a decision. Open the pull request once the maintainer agrees.

### Pull requests

- Small fixes don't need an issue.
- A pull request changes one thing. If it changes behavior, it includes tests and a changelog entry.
- At most five open pull requests per person. Drafts don't count.
- Only you and the maintainer add commits to your pull request.
- `shellcheck` and both test suites must pass.
- Fill in the pull request template.
- Pull requests are squash-merged. The title becomes the commit subject, so it follows [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Tick the [Contributor License Agreement](.github/CLA.md) box in the pull request description.

### AI tools

- You can use AI tools.
- Submit only changes you understand: the problem, what the change does and why it's built that way.
- Read and correct everything a tool wrote before you submit it.
- No autonomous agents. A person posts every issue, pull request and comment, or tells a tool to post it.
- Fill in "AI assistance" in the pull request template. If you didn't use AI, write "None".
- Only you and the maintainer can be co-authors of a commit.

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

- Integration tests start real containers on a Docker bridge network. They need Docker, `NET_ADMIN` and a kernel with WireGuard (5.6 or newer, `modprobe wireguard` if the module is not loaded):

```bash
sh tests/integration_test.sh compwire:test
```

- CI runs the unit suite under the runner's shell and under busybox ash, and the integration tests on amd64 and arm64 before anything is published.

### Code style

- POSIX sh, no bashisms. The image ships busybox ash.
- Formatters run with their defaults and `.editorconfig`, and CI checks the formatting.
- Shell scripts pass [ShellCheck](https://www.shellcheck.net/) and [shfmt](https://github.com/mvdan/sh): `bash .github/scripts/shell-scripts.sh | xargs -0 shellcheck -S warning` and `bash .github/scripts/shell-scripts.sh | xargs -0 shfmt -d`.
- Quote every expansion. Validate every environment variable before it reaches the config file.
- American English in code, comments, tests and docs.
- Comment only what the code can't show, in one or two lines.
- Scripts that a workflow or the maintainer runs live in `.github/scripts/`.

### Docs

- Write for someone who uses the project. Every sentence helps them install, use or configure it.
- The README takes a new user from the installation to normal use. No step needs something that only a later section explains.
- Its sections come in this order: Features, Installation, Usage, Configuration or Environment variables, sections only this project has, Documentation, License. Leave out the ones the project doesn't need, except the last two.
- Settings go in the README if one table covers them. Otherwise the README links the page that describes them.
- Special cases and long references go in `docs/<topic>.md`. Documentation in the README links these pages, first what most users need, then special cases, then Architecture and Contributing.
- Short bullets in plain words, one fact each, stated once. No reasons, no recommendations and no comparisons with other software.
- Change only the docs that your change makes wrong or incomplete. Open a separate pull request to reword something or add other sections.
- One line per paragraph or list item, no hard wraps.
- Links to files in this repository and image paths are relative. Link a project or tool at its first mention on each page.

### Environment variables

- A new variable touches four places: the validation in `entrypoint.sh`, the line it writes to the config, a case in `tests/run_tests.sh` with an accepted and a rejected value, and a row in the README table for its role.
- Document every variable in the README.

### Commits

- Conventional Commits with a short imperative subject.
- If a commit changes several things, list them in the body under the names of the changelog sections, without Markdown headings. Include changes to CI and tests:

```
Added
- genpsk prints a pre-shared key

Changed
- CI runs the unit suite under busybox ash

Fixed
- A trailing comma in an address list went unnoticed
```

### Changelog

- `CHANGELOG.md` follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with the sections in the order Security, Removed, Changed, Deprecated, Fixed, Added.
- Every commit that changes something for users adds an entry under `Unreleased`. Changes to CI, tests and internal code get none.
- An entry is one short sentence in plain words that anyone understands. Details belong in the README.
- If users have to do something after an update or can no longer do something that worked before, the entry starts with `**Breaking:**` and goes under `Changed` or `Removed`.
- If an entry comes from an issue or a pull request, it ends with the number: `(#12)`. The release turns the numbers into links.
- `sh .github/scripts/changelog.sh check` checks the format.

### Coding agents

- AGENTS.md is this file. Don't add CLAUDE.md, GEMINI.md or agent skills to the repository.
- Read the [goals, non-goals and decisions](docs/architecture/README.md) first. If a goal or decision that affects your change links a file, read that file too.
- If your task goes against a non-goal or a decision, tell the user which one. Look for a concrete case where it causes a problem, and describe that case in the pull request.
- Run the commands under Tests. Report what failed or didn't run.
- Fill in "AI assistance" with the tool, the model and what you wrote. The user checks it before submitting.
- Leave the boxes under Checklist and Contributor License Agreement to the user.
- Open a pull request only when the user asks, and as a draft.

## Maintenance

### Architecture

- [docs/architecture/README.md](docs/architecture/README.md) describes how the project works, its goals, its non-goals and its decisions. It always shows the current state: a pull request that changes a decision also updates its text, and decisions that no longer apply are removed.
- A non-goal is a whole area the project leaves out. A decision is a single change the project won't make, although someone is likely to propose it. Don't list what the code, the README or the docs already show.
- If a goal or decision needs a longer explanation, it also gets its own file, `docs/architecture/<topic>.md`. The README there sums it up and links the file. The file starts with what applies. `## Rationale and alternatives` gives the reasons and compares the other options, and `## Drawbacks` lists the disadvantages.
- If a decision comes from an issue or a pull request, it ends with the number, linked with the full URL: `([#12](https://github.com/ivenos/compwire/issues/12))`.
- To refer to a line of `docs/architecture/README.md` in an issue, pull request or review, use a permalink. `gh browse docs/architecture/README.md:12 --commit -n` prints one.

### Releases

- To make a release, run the Release workflow and enter the new version. It has to be higher than the last release.
- If you enter no version, the workflow takes it from the `Unreleased` heading, written as `## [Unreleased] (1.2.0)`. If the heading names a version, only that version or a prerelease of it can be released.
- The workflow runs the tests, turns `Unreleased` into the new version, tags the commit, publishes the image and creates a draft release with the notes from `CHANGELOG.md`.
- The version of a prerelease ends in `-alpha.N`, `-beta.N` or `-rc.N`. A prerelease gets no section in the changelog. Its notes come from `Unreleased`, which stays as it is until the next release.
- If a run failed or you pushed a tag by hand, the tag has no release yet. Re-run the failed jobs, or run the Release workflow with the version of the tag.
- The workflow refuses a tag that is older than the newest release, unless it is a prerelease.
- `main` is always ready for a release. Work that shouldn't ship yet stays on a branch.
- A merged Alpine update releases `main` on its own, without a draft. It takes the version that the `Unreleased` heading names, or the next patch version.
- If `Unreleased` has a `**Breaking:**` entry but names no version, or a prerelease is out, the update waits for a release by hand and the Release run fails.
- Every release publishes the image to GHCR and Docker Hub, for amd64 and arm64. A release also updates the `latest` tag, a prerelease doesn't. Every commit on `main` updates the `dev` tag.
- A release updates the description on Docker Hub. To update it without a release, run the Docker Hub workflow.
- Images build in this repository's own jobs, not with docker/github-builder.
- A published release is final. Its tag and files can't change.

### Dependencies

- Alpine carries its full version, such as `3.24.3`, so Renovate sees every patch and merges it on its own.
- [Renovate](https://docs.renovatebot.com/) opens pull requests for updates. [Dependabot](https://docs.github.com/en/code-security/dependabot) stays off.
- Renovate merges most updates on its own once CI passes. `.github/renovate.json` lists the ones the maintainer merges.
- After the first release, Renovate adds updates that affect users to the changelog under `Changed`. Don't update dependencies in other pull requests.
- [GitHub Actions](https://docs.github.com/en/actions) and base images use version tags, not commit SHAs or digests.
- If Renovate doesn't track a dependency, add its update to the changelog with `sh .github/scripts/changelog.sh dependency NAME FROM TO`.
