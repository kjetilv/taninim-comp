# Add an `upgrade` selector that changes the version of one dependency

## Problem

Upgrading one library is a common task, but Jenesis has no command for it. In a `module-info.java` build,
the version can be in several places:

- `@jenesis.pin` lines in each `module-info.java`
- shared `pin-<name>.properties` files
- `@jenesis.bom <groupId>/<artifactId> <version>` lines
- a pin by module name and a pin by `<groupId>/<artifactId>` for the same jar
- pins in other groups, such as `plugin/` or `<tool>:tool/`
- `@jenesis.pin maven/<groupId>/<artifactId>/pom <version> <checksum>` lines, one for each POM that the
  resolution read
- a version inside a tag, as in `@jenesis.plugin maven/<groupId>/<artifactId>/<version>`
- `jenesis.plugins.pin.properties`, for the plugins of the project

One library can also have several lines in one file: one for each platform guard, or one for each classifier.

Today I must find and edit each version by hand. After that, `pin` can do part of the work, but the result
depends on where the version is and on the pin mode:

- **Only in `module-info.java`:** `-Djenesis.dependency.pin=versions pin` replaces the checksums and the `/pom`
  lines. With the mode unset, `pin` fails on the first old checksum.
- **In a shared `pin-<name>.properties` file:** `pin` does not change the file, so its old checksums stay. It
  writes the new pins into the module declarations that import the file. These pins then override the file, and
  the next upgrade has more places to edit.
- **In a shared file, with `-Djenesis.pin.file=<that file>`:** `pin` updates the checksums, but it also writes the
  whole closure of the project into the file. A Jackson file with 4 lines became a file with 18 lines, `slf4j`
  included. If two modules resolve one library at two versions, `pin` refuses to write the file.
- **With platform guards:** `pin` replaces the checksum only for the platform that it runs on. The lines for other
  platforms keep the old checksum, and a build with `jenesis.dependency.pin=strict` fails there.
- **A version inside a tag:** the version in `@jenesis.plugin maven/<groupId>/<artifactId>/<version>` overrides the
  pin line for the same tool. If I edit only the pin line, `pin` changes it back without a message.
- **In `jenesis.plugins.pin.properties`:** in the `versions` mode, `pin` replaces the checksum here too.

`-Djenesis.dependency.pin=ignore pin` is not a solution. It keeps the pinned version of a module that is
required by name, so it does not upgrade it. It drops the pin of a library that only a POM brings in. Thus it
can change a library that I did not want to change.

It is also easy to miss a place. If a shared pin file sets `tools.jackson.core/jackson-core` to 3.3.1, and one
module still has its own `@jenesis.pin tools.jackson.core/jackson-core 3.2.4`, the build passes and that module
uses 3.2.4. A separate issue covers how the build reports such differences.

## Proposal

```
jenesis -Djenesis.upgrade.versions=tools.jackson.core/jackson-core=3.3.1 upgrade
```

The library and the version are a setting, because Jenesis reads each other argument as a selector. The
setting takes a comma-separated list, to upgrade more than one library in one run.

The selector would:

1. Change the version in each place that already sets it, in every group. These are the places in the list
   above.
2. Treat a module name and its `<groupId>/<artifactId>` as the same library.
3. Update the checksum where one is recorded, and add none where there is none.
4. Replace the `/pom` lines of the old version with lines for the POMs that the new version reads, parents and
   BOMs included. It does this only where such lines exist. Without the new lines, a build with
   `jenesis.dependency.pin=strict` fails after the upgrade.
5. Keep each platform guard and each classifier, and update the checksum of each line for its own artifact.
6. Leave all other pins as they are.
7. Fail before it changes a file, if no place sets the version of the library.

Example output:

```
tools.jackson.core/jackson-core  3.2.4 -> 3.3.1
  changed   build.jenesis/pin-jackson.properties
  changed   foo/src/main/java/module-info.java
```

### Versions that a published BOM sets

A published BOM can set the version of the library:

```
/// @jenesis.bom tools.jackson/jackson-bom 3.2.4
```

The selector must not add a pin that overrides the BOM. It reports the BOM, and names the coordinate to
upgrade:

```
tools.jackson.core/jackson-core
  managed   foo/src/main/java/module-info.java: tools.jackson/jackson-bom 3.2.4 sets this version
            (upgrade tools.jackson/jackson-bom instead)
```

This upgrades the BOM line itself:

```
jenesis -Djenesis.upgrade.versions=tools.jackson/jackson-bom=3.3.1 upgrade
```

### Scope

The first version covers only the layouts that read `module-info.java`. It does not change a `pom.xml`.

In a `pom.xml` build, Jenesis keeps its pins in `<!--jenesis.pin-->` comments, and Maven itself reads the
other versions in the file. An upgrade there must decide which of the two to change, so it is left out. The
selector fails in that layout, and says why.

## Later additions

These are not part of the request. They show where the selector can go.

- **A preview:** `-Djenesis.upgrade.preview=true` prints the changes and writes nothing.
- **A pattern for a library family:** `tools.jackson.core/*=3.3.1`.
- **No version given:** `tools.jackson.core/jackson-core` takes the newest stable release. The Maven version
  negotiator already selects this version for `RELEASE`.
- **A list of available upgrades:** an `outdated` selector shows the pinned versions that have a newer
  release.
- **Drift from a Maven build:** if a project has a Maven build beside Jenesis, warn when the `pom.xml` has
  another version of the upgraded library.
- **A cascade to other pins:** see below.

### Cascade

The new version can need a newer version of another library than the one that is pinned. A pin wins, so
the build then uses an older version than the new library asks for. A pattern does not solve this, because
the other library can have another `groupId`. For example, `jackson-databind` 3.3.1 asks for
`jackson-annotations` 2.23, which has the `groupId` `com.fasterxml.jackson.core`.

By default, the selector would upgrade only the named library and warn:

```
tools.jackson.core/jackson-databind  3.2.4 -> 3.3.1
  behind    com.fasterxml.jackson.core/jackson-annotations is pinned at 2.22, and 2.23 is required
            (-Djenesis.upgrade.cascade=true raises it)
```

With `-Djenesis.upgrade.cascade=true`, it raises these pins too, and repeats this until no pin is behind.
The cascade:

- only raises a version, and never lowers one
- changes only pins that exist, and adds none
- does not change a version that a published BOM sets, but reports it
- fails before it changes a file, if it needs a newer version than one named in `jenesis.upgrade.versions`

## Environment

Jenesis 0.19.0, layout `modular_to_maven`, `jenesis.dependency.pin=versions`

The output above is an example of the proposal. It is not captured from a build.
