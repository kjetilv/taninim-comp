# Add an `upgrade` command that changes the version of one dependency

## Problem

Upgrading one library is a common task, but Jenesis has no command for it. The version can be in
several places:

- `@jenesis.pin` lines in each `module-info.java`
- shared `pin-<name>.properties` files
- `@jenesis.bom <groupId>/<artifactId> <version>` lines
- a pin by module name and a pin by `<groupId>/<artifactId>` for the same jar
- pins in other groups, such as `plugin/` or `<tool>:tool/`

Today I must find and edit all of these by hand, and replace each checksum.

`-Djenesis.dependency.pin=ignore pin` does not solve this. It resolves everything again, so it can
also change libraries that I did not want to upgrade.

It is also easy to miss a place, and the build does not report it. In a project with about 50 modules,
I upgraded Jackson from 3.2.4 to 3.3.1 in the shared pin file. The build passed, but:

- one module still had its own pin of 3.2.4, which overrides the shared file
- one test module had no Jackson pin, and resolved 3.2.3

`pin/divergence` reports the versions that the modules resolve, so it can show both cases. But I must
know that it exists and ask for it (`-Djenesis.print.divergence=true pin/divergence`). It also does not
say why a module differs, or where to change the version.

## Proposal

```
jenesis upgrade tools.jackson.core/jackson-core=3.3.1
```

The command would:

1. Change the version in each place that already sets it: module declarations, local pin files and BOM
   lines, in every group.
2. Treat a module name and its `<groupId>/<artifactId>` as the same library.
3. Update the checksum where one is recorded, and add none where there is none.
4. Leave all other pins as they are.
5. Point to `pin/divergence`, or run it, to show each module that still gets another version.

Example output:

```
tools.jackson.core/jackson-core  3.2.4 -> 3.3.1
  changed   build.jenesis/pin-jackson.properties
  changed   foo/src/main/java/module-info.java
  differs   foo/src/test/java/module-info.java resolves 3.2.3: no pin or BOM sets it
```

### Useful additions

- **A pattern for a library family:** `upgrade 'tools.jackson.core/*=3.3.1'`
- **No version given:** `upgrade tools.jackson.core/jackson-core` takes the newest release, and skips
  pre-releases.
- **A preview:** a setting that prints the changes and writes nothing.
- **A list of available upgrades:** `jenesis outdated` shows pinned versions that have a newer release.

## Smaller first step

If a full command is too much, these changes to `pin/divergence` would already help:

- Print one line at the end of a normal build when versions differ, and name the selector to run.
- For each module, say where its version comes from: its own pin, a named BOM or pin file, or nothing.
- Say "resolves to" and not "is pinned at", because the version can come from no pin at all.

## Open questions

- Should the command also update `pom.xml` in a Maven layout, or only `<!--jenesis.pin-->` comments?
- If the new version needs a newer version of another pinned library, should the command stop, or only
  report it?

## Environment

Jenesis 0.19.0, layout `modular_to_maven`, `jenesis.dependency.pin=versions`
