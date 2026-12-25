# Make `pin/divergence` easier to find, and say where each version comes from

## Problem

When modules resolve different versions of one library, a normal build does not report it.

This project has three modules, and a shared pin file that sets Jackson to 3.3.1:

```
# build.jenesis/pin-jackson.properties (checksums left out here)
tools.jackson.core/jackson-core=3.3.1
tools.jackson.core/jackson-databind=3.3.1
tools.jackson.databind=3.3.1
```

```java
/// @jenesis.release 25
/// @jenesis.bom pin-jackson.properties
module demo.bar {
    requires tools.jackson.core;
    requires tools.jackson.databind;
}

/// @jenesis.release 25
/// @jenesis.bom pin-jackson.properties
/// @jenesis.pin tools.jackson.core/jackson-core 3.2.4
module demo.foo {
    requires tools.jackson.core;
    requires tools.jackson.databind;
    exports foo;
}

/// @jenesis.release 25
/// @jenesis.test abstract
/// @jenesis.pin tools.jackson.databind 3.2.3
module demo.foo.test {
    requires tools.jackson.databind;
}
```

- `foo` has an old pin of its own, which overrides the shared file.
- `foo-test` has no pin for `jackson-core`. It gets 3.2.3 because `jackson-databind` 3.2.3 asks for it.

The build passes, and its output does not mention the difference. This command shows it:

```
$ java build/jenesis/Make.java -Djenesis.print.divergence=true pin/divergence
[DIVERGED]  main/maven/com.fasterxml.jackson.core/jackson-annotations is pinned at 2.22 (foo-test), 2.23 (bar foo)
[DIVERGED]  main/maven/tools.jackson.core/jackson-core is pinned at 3.2.3 (foo-test), 3.2.4 (foo), 3.3.1 (bar)
[DIVERGED]  main/maven/tools.jackson.core/jackson-databind is pinned at 3.2.3 (foo-test), 3.3.1 (bar foo)
[DIVERGED]  main/module/tools.jackson.core is pinned at 3.2.4 (foo), 3.3.1 (bar)
[DIVERGED]  main/module/tools.jackson.databind is pinned at 3.2.3 (foo-test), 3.3.1 (bar foo)
```

The report finds the differences, but it has three limits:

1. I must know that it exists, and ask for it.
2. It does not say why a module differs, or where to change the version.
3. It says "is pinned at", but it reads the resolved closure. No pin sets `jackson-core` 3.2.3 in `foo-test`,
   and no pin sets `jackson-annotations` in any module.

If `foo` pins the module name instead (`@jenesis.pin tools.jackson.core 3.2.4`), the build fails:

```
Pinned version 3.3.1 for tools.jackson.core:jackson-core conflicts with pinned version 3.2.4
```

So the same mistake stops the build in one form, and passes without a message in the other form.

## Proposal

The three parts are independent. They are in order of size, smallest first.

### 1. Change the wording

Say "resolves to" and not "is pinned at":

```
[DIVERGED] main/maven/tools.jackson.core/jackson-core resolves to 3.2.3 (foo-test), 3.2.4 (foo), 3.3.1 (bar)
```

The same wording is in the `print.divergence` description and in the `skill` text.

### 2. Say where each version comes from

For each module, name the source of the version:

```
[DIVERGED] main/maven/tools.jackson.core/jackson-core
  3.2.3  foo-test   no pin or BOM
  3.2.4  foo        @jenesis.pin in module-info.java
  3.3.1  bar        pin-jackson.properties
```

The possible sources are:

- a pin in the module declaration
- a named local pin file
- a named published BOM
- nothing, so that the resolver selected the version

The step does not get this data today. It gets the resolved versions and the modules, so the source of each
version must be recorded or found again.

### 3. Report divergence after a normal build

Print one line at the end of a normal build when versions differ, and name the selector to run:

```
[DIVERGED] 5 coordinates resolve to more than one version: run pin/divergence
```

The `skill/pinning` page calls divergence "the signal that a shared version table is overdue". A normal build
does not give that signal today.

The divergence step is part of the `pin` module, so this needs a change to the build graph. A setting can
switch the line off for a project that uses different versions on purpose.

## Question

Is part 3 acceptable in a normal build, or must it be a setting that is off by default?

## Environment

Jenesis 0.19.0, layout `modular_to_maven`, `jenesis.dependency.pin=versions`

The output in the "Problem" section is from a build with the current `main` (`d1e15dc4`). The output in the
"Proposal" section is an example.
