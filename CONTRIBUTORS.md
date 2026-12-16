# Contributors of Owl

Owl is the package manager and the project tool of the Mire language. This
file names the people who maintain it and the automated identities that
wrote parts of it.

The record for the whole ecosystem is in
[mire-lang/libs](https://github.com/mire-lang/libs/blob/main/CONTRIBUTORS.md);
the rule it sets is the rule of this repository.

## The rule

A contribution counts as a **human contribution** when it was written by one
of the maintainers named below. A commit written by an automated identity
does **not** count as a human contribution.

The history is not rewritten to hide the agent, and it is not rewritten to
give the work to a person who did not write it either. The name of the
agent stays on the commits it wrote, and the record of what the agent did
stays here.

The commits that an agent wrote under the direction of a maintainer carry
the author of the maintainer and this trailer:

```
Agent-Assisted-By: opencode (AI coding agent)
```

A commit with that trailer was written by the agent, was reviewed by the
maintainer whose name is on the commit, and the maintainer is the one who
answers for it.

## The maintainers

| Maintainer | GitHub | Address | Commits in this repository |
|---|---|---|---|
| Shukensha-sys | [@Shukensha-sys](https://github.com/Shukensha-sys) | `182382533+Shukensha-sys@users.noreply.github.com` | 111 |
| Evelynx-Dev | [@Evelynx-Dev](https://github.com/Evelynx-Dev) | `249654264+Evelynx-Dev@users.noreply.github.com` | 82 |
| GibbyVi | [@GibbyVi](https://github.com/GibbyVi) | `182381076+GibbyVi@users.noreply.github.com` | 38 |

The counts are the commits of each maintainer in the whole history of the
repository, all branches. The names are spelled in several ways in the
history, because the same person committed from several machines and from
several accounts; the spellings below are the same person:

| Maintainer | Other spellings in the history |
|---|---|
| Shukensha-sys | `主権者`, `shukensha-sys`, `shukensha` (at `mire-lang.org`, `users.noreply.github.com`, `example.com`) |
| Evelynx-Dev | `Evelyn Delacroix Moreau` (at `Evelyn.DelacroixMoreau@gmail.com`), `Evelynx-dev`, `evelynx-dev` (at `users.noreply.github.com`, `mire-lang.org`) |
| GibbyVi | `GiVi` (at `anonymousviolette@outlook.com`), `gibbyvi`, `gibby` (at `mire-lang.org`, `users.noreply.github.com`) |

`GiVi` is the display name of the account `GibbyVi` on GitHub, and
`Evelyn Delacroix Moreau` is the display name of the account `Evelynx-Dev`.

## The automated identities

These identities wrote code in this repository. They are not people, and
their work is **excluded from the human contribution credit**.

| Identity | Commits | What it wrote |
|---|---|---|
| `Owl Project <owl@mire-lang.org>` | 110 | The tool: the commands, the lockfile, the registry client and the migration of the tool to the platform layer of Mire |
| `Evelyn <evelyn@mire-lang.org>` | 6 | The same agent under another machine name |
| `Evelyn <evelyn@evile.net>` | 1 | The same agent under another machine name |

## What the agents did in this round of work

The work that was pending in this repository at the end of the review of
the ecosystem was written by an AI coding agent under the direction of the
maintainers, and it was committed with the author of the maintainer who
reviewed it and with the trailer named above. It covers the migration of
the tool to the platform layer of Mire, which is the API the compiler
publishes under `mire::pal`, and the fix of the crash of the resolution of
the dependencies, which left the lockfile of a project in a state that the
next build could not read.

The review found two faults in the protocol module of the tool, and they
were fixed in the same round: the varint decoder and the UTF-8 validator
read a slice of one character where they needed the byte at an offset, so
the module did not compile against the compiler that checks the language;
and the structs that carry a decoded message had private fields, which the
same compiler keeps private to the module that declares them. The fields of
the decoded messages are public now.

The package was also given a workflow of its own, so that a change in the
compiler that breaks it is caught by the repository and not by a user: the
workflow builds the compiler, compiles the two libraries the package is
built against, builds the package with that compiler and runs its suite
against the same libraries. The five commands of the uninstaller were in
one block, so the copy button of the rendered page copied all of them; each
command is a block of its own now, with the name of the command above it.
