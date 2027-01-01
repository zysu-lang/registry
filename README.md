# zysu registry

The list of packages of the [zysu](https://github.com/zysu-lang/zysu) language.
Each package is one file, `packages/NAME.toml`, that points to the repository
of its author: the code stays there. `zysu search`, `zysu add` and
`zysu update` read this list.

The list is empty for now. A library can also be used from a git repository or from
a folder, without being here: see the
[guide](https://github.com/zysu-lang/zysu/blob/main/GUIDE.md#packages).

## Publish a package

In the folder of your library, with a `[project]` that has `name`, `version`,
`description` and `repository`:

    zysu publish

It checks the library, shows what it will send and asks before sending. The
new version comes here as a change in the file of the package.

## Rules

- A name belongs to who published it first.
- A published version never changes and is never deleted. It can be marked as
  withdrawn, with the reason.
- The first version of a new name waits for a person to look at it.

Being listed here is not a review of the code of the package.
