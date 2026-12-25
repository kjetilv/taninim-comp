# Running jenesis's native-image step in a Linux container (version 4)

Checked against jenesis `d1e15dc4` (v0.19.0-14, merge of pull request #328). Version 3 was checked against
`7b1ca567` (merge of pull request #327). The section [Changes since version 3](#changes-since-version-3) lists
what changed.

## Requirement

Uplift deploys AWS Lambda functions as GraalVM native images. Lambda runs Linux, so the binary must be a
Linux binary. Developers build on macOS.

The Maven build does this with `uplift-maven-plugin` (`NativeLambdaMojo`, `uplift-plugin-core/NativeImage`):

1. Download a Linux GraalVM tarball.
2. Render a Dockerfile that installs gcc, zlib and the libc headers.
3. Run `native-image` in that container with a class path that the plugin builds itself.
4. Zip the binary as the single entry `bootstrap`.

The jenesis build must produce the same zip. It should use jenesis's own `native-image` step, not a second
copy of the class path and command line logic.

## What jenesis does today

### The native-image step

`step/NativeImage.java` already does most of what uplift needs. The file has not changed since version 3.

- It places artifacts and runtime dependencies on the module path or class path (`ModuleGraph`).
- It reads the main class or module from `launcher.properties`.
- It reads the reachability metadata that the `reachability` step collects, including what the
  native-image agent recorded during tests (`project/NativeImageMetadata.java`).
- It copies legal notices from dependency jars, and the GraalVM `release` file and licences.
- An SBOM step (`native-sbom`) follows it.
- Its output is cached and only rebuilt when its inputs change.
- `NativeImage.ofEnvironment(environment, pathPlacement, factory)` takes the process factory as an argument.
  The assembler uses the overload without a factory, which passes `ofCommand("native-image")`.

The step only runs the host's `native-image`. `ProcessHandler.OfProcess.ofCommand("native-image")`
(`step/ProcessHandler.java:382`) calls `locate` (line 408). `locate` looks in `GRAALVM_HOME`, then
`java.home`, then `PATH`. On macOS the result is a Darwin binary, or no binary. No setting replaces the
program.

### Container support

- `jenesis.project.docker` runs the whole build in a container (`Project.java:5129-5222`).
- `jenesis.execute.docker` runs a launched program in a container. Its settings are in the record
  `Execution.Container` (`Execution.java:24-41`), and the container starts at lines 150-167.
- Both use `docker/DockerizedJava.java`. It mounts the working directory at the same absolute path,
  runs as the host user (`--user uid:gid`), and adds extra mounts and environment variables. It
  also takes a container runtime (`runtime(String)`, `--runtime`).
- `DockerizedJava.command` runs `docker version` to detect a Windows daemon, unless the object already knows
  the answer. An object made with a named image does not know it, and no setter exists. So building the
  command line needs a Docker daemon.
- `DockerizedJava` never passes `--entrypoint`. The program name comes after the image name, so an image with
  its own entry point receives it as an argument.
- `DockerizedJava.command` always runs `<java home mount>/bin/java`. The java home is the host's
  `java.home`, mounted read-only. On macOS that is a Darwin JDK, which cannot run in a Linux container.
  `DockerizedJava` has a `home(Path)` wither, but no setting reaches it. `home(null)` makes `command` throw.
- `DockerizedJava.execute` starts `docker` through `OfProcess.inheriting`, with `ProcessBuilder.inheritIO()`
  and the full environment of the build.
- No `--platform` is passed. The container uses the Docker daemon's own architecture.

### Settings

- Every setting is read once, in the `ofEnvironment` of the object that uses it.
- The reader decides who may set a value, with `Environment.Setting`. `MACHINE` allows only the command line
  and the user's own `~/.jenesis` files. A `MACHINE` setting that a project file supplies is refused when it
  is read. There is no separate list of refused keys.
- `Make.CONTAINED` lists the `jenesis.project.*` keys that start a container build. A `project.docker` build
  passes every other setting into its container (`Project.java:5131`).
- Settings are named after the tool first. The catalogue already has `native.observe` (the native-image
  reachability agent). `dependency.native` is a separate setting about native access.

### Process handling

- `ProcessHandler` is a sealed interface: `permits ProcessHandler.OfTool, ProcessHandler.OfProcess`
  (`step/ProcessHandler.java:9`). A new kind of handler cannot be added outside that file. A container
  handler must be an `OfProcess`, or `ProcessHandler` must be changed to permit a third type.
- `OfProcess.of(List<String> program)` builds a process from any program and its arguments. A container
  factory can use it.
- `OfProcess` starts with a filtered environment: `PATH`, `HOME`, `LANG`, `TMPDIR`, `LC_*` and the
  Windows equivalents only (`PLATFORM`, lines 216-218, applied at lines 260-266). `DOCKER_HOST`,
  `DOCKER_CONTEXT` and `DOCKER_CONFIG` are not in that list. A context selected with `docker context use`
  still works, because `HOME` is in the list.
- `EnvironmentalProcessBuildStep.environment` adds the variables from `environment-native-image.properties`
  and the step's `inherits` list (`INCLUDE`, `LIB`, `CPATH`, `SDKROOT`, and others) to the process
  environment. A variable with an empty value in that file takes its value from the host.
- Dependency jars are hard links or copies in the `target` folder (`BuildStep.linkOrCopy`). Jenesis makes no
  symbolic links. In a small test build, all 28 paths in the dependency indexes were inside `target`.
- `ProcessBuildStep.execute` (lines 209-210) hands an `OfProcess` marked `shared` to a shared warm JVM
  through `process.scoped(terms.shared())`. `jenesis.process.shared` defaults to `true`. A plain
  `ofCommand` or `of` process is not shared and forks.
- The process modes `aot` and `native` apply only to Java main calls (`OfProcess.execute`, lines 610-622).
  A `docker` command is not one, so it forks in every mode.

### Plugins

- A `+package` plugin is wired at `project/InferredMultiProjectAssembler.java:669`. It receives
  `handed`: the same `inputs` as the stock native step, plus `images` (line 662).
- `PluginModule.accept` passes all inherited folders on to the plugin.
- The plugin does not receive the `reachability` step, which is added next to the stock step only
  (line 645).
- The package phase inherits the test-phase folders only when `packaging.nativeImage()` is true
  (line 690). A plugin that replaces the stock step needs `native` off, so it loses the reachability
  metadata recorded during tests.
- `NativeImage.handler()` copies the GraalVM `release` file and licences only when the program's file
  name starts with `native-image` (`NativeImage.java:70`). A plugin that wraps the command in `docker`
  loses this data, and the SBOM loses the GraalVM version.
- A step returns `BuildStepResult(boolean next, boolean cached)`. `new BuildStepResult()` hands the output on
  and lets a build cache store it. The one-argument constructor of earlier versions is gone.

So a plugin can only add a weaker copy of the stock step. The changes below are in jenesis.

## Gap

| Need                                                 | Jenesis today                                                                          |
|------------------------------------------------------|----------------------------------------------------------------------------------------|
| Run `native-image` inside a Linux container          | Host program only, found by `locate`                                                   |
| Use a Linux GraalVM, or the image's own GraalVM      | `DockerizedJava` mounts the host `java.home`; no setting for `home`                    |
| Run any program in a container, not only `java`      | `DockerizedJava.command` hard-codes `bin/java`; `OfProcess.of` can carry any command    |
| Use an image that has its own entry point            | No `--entrypoint`                                                                      |
| Choose the target architecture                       | No `--platform`                                                                        |
| Reach a daemon that `DOCKER_*` variables select      | `OfProcess` drops these variables                                                      |
| Pass the step's variables into the container         | Variables are set on the forked process only                                           |
| Mount a target folder outside the project root       | Mount rules exist only inside `Project` and `Execution`; no step can reuse them         |
| Separate cache entries for host and container builds | Step key has no container fields; remote build caches make this more important         |
| GraalVM licence and version from a container         | Read from the host program's folder only                                               |
| Lambda zip with entry `bootstrap`                    | Not in jenesis; belongs in the uplift plugin                                           |

## Proposed changes

### 1. `DockerizedJava`: run any program, choose the platform

File: `docker/DockerizedJava.java`

- Add `program(String)`, a wither naming what runs inside the container. A relative value is resolved
  in the mounted java home (`bin/native-image`). A bare name is looked up on the image's `PATH`
  (`native-image`). The default stays `bin/java`.
- Pass a program set this way with `--entrypoint`, before the image name. The image
  `ghcr.io/graalvm/native-image-community` has the entry point `native-image` (tags `21` and `25`). Without
  `--entrypoint`, the container runs `native-image native-image ...`. A class path build then fails with
  `Main entry point class 'native-image' neither found on classpath`. A modular build passes, because
  `--module` names the main class.
- Add a way to state the daemon's operating system, so that `command` does not run `docker version`. The
  tests in proposal 6 need it.
- Add `platform(String)`, a wither that adds `--platform <value>` to `docker run`, for example
  `linux/amd64`.
- Allow `home(null)` when the image provides the JDK. No java home is mounted then, and `program` must
  be a bare name.
- Keep the same-path working directory mount, `--user`, the hardening flags, `--runtime`, the mounts and the
  environment variables.

Why it is useful:

- One class serves `project.docker`, `execute.docker` and the native step.
- `platform` also helps `project.docker` and `execute.docker`. On Apple Silicon they cannot target
  x86_64 today.
- `project.docker` and `execute.docker` gain a way to use a Linux JDK or the image's own JDK. Today both
  fail on macOS and Windows hosts, because the host JDK is mounted into Linux. This needs two more
  settings, `jenesis.project.home` and `jenesis.execute.home`, read with `Setting.MACHINE`. `project.home`
  also belongs in `Make.CONTAINED`, as it starts the container. `execute.home` belongs in the record
  `Execution.Container`.

### 2. Reusable mount rules

Files: `Project.java:5129-5222`, `Execution.java:150-168`

The native step reads its inputs from the `target` folder and writes its output there. It needs these mounts:

- The project root, which `DockerizedJava` always mounts.
- The target and artifacts folders, read-write, when they are outside the root.

This is the set that `Execution` mounts today, without its `readable`, `writable` and `env` settings. The step
does not resolve dependencies, so it does not need the repositories and caches that `Project` mounts.

Move these rules into one method that `Execution` and the native step call. `NativeImage.ofEnvironment` receives
an `Environment` and no `Project`. The method can read the root from `Environment.root()`, and the folders from
`project.target` and `project.artifacts`. A target folder that a program sets on `Project` in Java code is not
visible there.

Why it is useful: the mount rules decide what a container can read and write. One copy is easier to review.

### 3. A container factory that returns `OfProcess`

File: `step/ProcessHandler.java`

Add `OfProcess.ofContainer(DockerizedJava docker, String program)`, returning
`Function<List<String>, OfProcess>`. It builds the
`docker run ... --entrypoint <program> <image> <arguments>` line from
`docker.program(program).command(arguments)`, and passes it to the existing `OfProcess.of(...)`. `command` throws
`IOException` and `InterruptedException`, so the function must wrap them.

Because `ProcessHandler` is sealed, returning an `OfProcess` is the smallest change. It keeps
`ProcessBuildStep`, its `command` supplement file and its "To reproduce, execute:" message unchanged.

Required details:

- **Docker daemon variables.** Put `DOCKER_HOST`, `DOCKER_CONTEXT`, `DOCKER_CONFIG`, `DOCKER_CERT_PATH`
  and `DOCKER_TLS_VERIFY` in the environment of this process when the host has them. Without them, a
  build that selects its daemon with these variables uses the wrong daemon, or none, in the step.
  `project.docker` works, because `DockerizedJava.execute` starts `docker` with the full environment. A
  project can work around this today with empty values in `environment-native-image.properties`.
- **Step variables into the container.** `EnvironmentalProcessBuildStep.environment` sets variables on
  the `docker` process. They must also reach the container. The simplest way: for each variable that
  the environment file names, put `-e NAME` (no value) in the `docker run` line. Docker then copies the
  value from its own environment. The names are only known in `environment(...)`, after `handler(...)` built the command,
  so `OfProcess` needs a way to add them. Options: a `commands(List<String>)` wither on `OfProcess`, or a
  container flag on `OfProcess` that makes `environment(...)` add the `-e` arguments.
- **Do not forward the host's own variables.** `PATH`, `HOME`, `TMPDIR` and `LANG` from the host must not
  become `-e` arguments. A host `PATH` breaks the container. The step's `inherits` list must not either:
  `SDKROOT`, `CPATH` and `LIBRARY_PATH` name folders of the host's C toolchain.
- **Not shared, not daemon, not aot.** The process must stay a plain fork. With `main`, `daemon`,
  `scoped` and `shared` false, `OfProcess.execute` forks it and `ProcessBuildStep.execute` leaves it
  alone. A test should hold this under `jenesis.process.shared=true`, the default, and under the process
  modes `aot` and `native`.

Why it is useful: any `EnvironmentalProcessBuildStep` can then run in a container. Later candidates are
`jpackage` building deb or rpm packages from macOS, and tests that must run on Linux.

### 4. Settings for the native step

Files: `step/NativeImage.java`, the catalogue in `Project.java`, the reference table in the user
documentation.

| Setting                   | Default | Meaning                                                                         |
|---------------------------|---------|---------------------------------------------------------------------------------|
| `jenesis.native.docker`   | `false` | Run `native-image` in a container                                               |
| `jenesis.native.image`    | (none)  | Image holding gcc, zlib and libc headers, and optionally GraalVM                |
| `jenesis.native.home`     | (none)  | Host folder holding a Linux GraalVM, mounted as the java home in the container  |
| `jenesis.native.platform` | (none)  | `--platform` for `docker run`, for example `linux/arm64`                        |

The keys join the existing group `native` (`native.observe`), as jenesis names every setting of a tool after
the tool. No name clashes.

Rules:

- With `native.docker=true`, `native.image` is required. Without it the build fails with an
  `IllegalStateException` naming the setting. There is no default image, because jenesis installs
  nothing itself and must not choose a third-party image.
- With `native.home`, the program is `bin/native-image` in the mounted home. Without it, the program is
  `native-image` on the image's `PATH`, as in `ghcr.io/graalvm/native-image-community`. Both are passed with
  `--entrypoint`.
- `NativeImage.ofEnvironment` reads the settings and uses `ofContainer(...)` instead of
  `ofCommand("native-image")`. The assembler line (`InferredMultiProjectAssembler.java:646`) does not change.
- The image, home and platform are non-transient fields of the step. The step's serialized form is its
  cache key, so a host build and a container build never share a cache entry. This matters most with a
  shared or remote build cache. A tag such as `:25` can move to a new image without a change of the key. Name
  the image by digest to prevent this.
- The four keys name a program and a container boundary, so `NativeImage.ofEnvironment` reads them with
  `Setting.MACHINE`. Only the command line and `~/.jenesis/jenesis.properties` may set them. No separate
  list of refused keys is needed.
- Decide what a `project.docker` build does with these keys. It passes every key that is not in
  `Make.CONTAINED` into its container, so the build inside would start a second container. Options: add the
  four keys to `Make.CONTAINED`, so that the build inside runs the host program of its image; or refuse
  `native.docker` inside a container build. The first is simpler.
- They do not replace the build process, so `JenesisTool` does not need to refuse them.

Why it is useful:

- The stock `native` packaging stays on. The module keeps `reachability`, the test-phase folders, legal
  notices, the SBOM and caching.
- One project builds a host binary for local tests and a Linux binary for deployment, switched by one
  setting on the command line or in a profile.

### 5. GraalVM licence and version from a container

File: `step/NativeImage.java`, `handler()`

`handler()` walks from the host program to the GraalVM home and copies `release` and the licence files.
With a container:

- With `native.home`: use that host folder directly. The code that copies the files can stay, but the search
  for the folder must change. It reads the command up to the first option, and finds only `docker` and `run`.
- Without `native.home`: the GraalVM is inside the image. Two choices:
  - Read `release` and the licence files with `docker create` and `docker cp`, once per image digest.
    The GraalVM image names its home in the variable `JAVA_HOME`.
  - Require `native.home` when an SBOM is produced, and fail with a message naming it otherwise.

The first is better for users; the second is simpler. Inconclusive which the jenesis maintainers prefer.

Why it is useful: the SBOM and the notices beside the image stay correct, and `jenesis.graalvm.license`
keeps its meaning.

### 6. Tests and a demo

The jenesis AGENTS.md requires these.

- A test that builds `NativeImage` with `native.docker=true` and checks the `docker run` line:
  same-path mounts, `--user`, `--platform`, `--entrypoint`, `-e` names for the variables of the environment
  file, and no `-e PATH` or `-e SDKROOT`. The factory returns an `OfProcess`, so the test reads `commands()`.
  It needs no Docker daemon only if proposal 1 lets the test state the daemon's operating system. The
  current tests of `command` run only where Docker is available.
- A test that the container `OfProcess` forks under `jenesis.process.shared` and under the process modes
  `aot` and `native`.
- A test that the `DOCKER_*` variables reach the forked process.
- A test that each `jenesis.native.*` key set in a project file is refused when it is read.
- A test that the step's cache key differs between host and container settings.
- A demo `demo/demo-NN-native-docker`, with a README and a verification command in
  `.github/workflows/demos.yml`. It can build on `demo-58-native-image` and `demo-60-docker-isolation`. The
  workflow runs every demo on Linux, macOS and Windows, and an entry cannot choose its runner. The
  verification command can test `$RUNNER_OS`, as `java-modular-docker-jpackage` does. `demo-58` itself is
  not in `demos.yml`. It runs in the `native-image` job of `build.yml`, which installs GraalVM.

## Trial of the container command

I ran the unchanged native step of jenesis `d1e15dc4` on macOS (Apple Silicon, Docker Desktop). `GRAALVM_HOME`
named a folder with a small script called `native-image`. The script passed the step's arguments to this command:

    docker run --rm -i --user <uid>:<gid> -w <root> -v <root>:<root> --platform linux/arm64 \
        --entrypoint native-image ghcr.io/graalvm/native-image-community:25 <arguments>

The project was a copy of `demo-58-native-image` without its test module. A metadata file replaced the
metadata that the test records.

| Case                                                     | Result                                                        |
|----------------------------------------------------------|---------------------------------------------------------------|
| Modular project                                          | Passes. The Linux arm64 binary runs in `debian:stable-slim`.  |
| Dependency (`slf4j`), with no mount of `~/.m2`           | Passes, and the binary runs                                   |
| Target folder outside the root, not mounted              | Fails: `Writing image to non-existent directory`              |
| Target folder outside the root, mounted                  | Passes, and the binary runs                                   |
| `DOCKER_HOST` set on the host                            | Does not reach the step                                       |
| The same, with an empty value in the environment file    | Reaches the step                                              |
| SBOM and GraalVM licence                                 | Both miss GraalVM, as proposal 5 describes                    |

The script is a workaround that needs no change in jenesis. It has two faults: the SBOM and the licence files miss
GraalVM, and the cache key does not show that a container was used.

## Uplift after the change

`uplift-jenesis-plugin` (`UpliftFactory`, today a stub) becomes a `+package` plugin with one step:

- Input: the `native` folder (or `native-image` when no SBOM is built). It reaches the plugin through
  `images` in `handed` (`InferredMultiProjectAssembler.java:662`).
- Output: `packages/<identifier>.zip` holding the binary as the entry `bootstrap`. The `Packaged` step
  merges it into `stage/packages/`.
- The step returns `new BuildStepResult()`, so that a build cache can store the zip.

The plugin builds against jenesis `0.17.0` today (`jenesis.version` in `uplift/pom.xml`). Its stub returns
`new BuildStepResult(false)`, which does not compile against 0.19. Move it to the jenesis release that holds
the changes above.

The jenesis build does not need the GraalVM download, the Dockerfile templates or the class path code in
`uplift-plugin-core`. The Maven plugin keeps them.

Example:

    java -Djenesis.native.docker=true \
         -Djenesis.native.image=ghcr.io/graalvm/native-image-community:25 \
         -Djenesis.native.platform=linux/arm64 \
         build/jenesis/Make.java

## Open points

- **Windows hosts.** Same-path mounts work on macOS and Linux. `DockerizedJava` now detects a Windows Docker
  daemon, but a Windows host with a Linux daemon still gets `C:\...` paths, which are not valid in a Linux
  container. Either the factory rewrites paths, or the feature is refused on Windows hosts with a message
  naming WSL. Not checked further.
- **Docker Desktop file sharing.** On macOS the project and `~/.m2` must be in Docker Desktop's shared
  folders. `/Users` is shared by default.
- **Speed.** Bind mounts on macOS are slower than local disk. `native-image` reads its class path once,
  so the cost should be small next to compile time. Not measured.
- **Scope.** A generic `jenesis.<tool>.docker` setting for every `EnvironmentalProcessBuildStep` is more
  general, but adds more settings to catalogue. With `Setting.MACHINE` each setting no longer needs a refusal
  list, so the cost per tool is low. Start with native-image, and generalize when a second
  tool needs it.
- **Submodule.** The taninim-comp repository records jenesis at `1e0f8aa3`, but the checkout is at
  `d1e15dc4`. Record the commit that the work is based on.
- **Not run.** The failure of `project.docker` on macOS comes from the source. `native.home`, `linux/amd64` on
  Apple Silicon, and Linux and Windows hosts were not tested.

## Changes since version 3

Jenesis did not change in the files that this document describes. Between `7b1ca567` and `d1e15dc4`, only
`Inventory.java`, one demo README and `demos.yml` changed. The gap is the same, and no proposal is implemented.

Corrections to version 3, which were already wrong at `7b1ca567`:

- **Entry point.** The example image has its own entry point, so proposals 1, 3 and 4 now use `--entrypoint`.
- **Mounts.** Version 3 said that step folders can hold links that break without a mount of `~/.m2`. Jenesis
  makes hard links or copies, which do not break. Proposal 2 is now much smaller.
- **Docker daemon.** A context selected with `docker context use` works in a step. Only a daemon that
  `DOCKER_*` variables select is lost.
- **Step variables.** Only the variables of the environment file go into the container. The `inherits` list
  names folders of the host.
- **Tests.** `DockerizedJava.command` needs a Docker daemon today, so proposal 1 now removes that need.
- **GraalVM licence.** The current code does not find `native.home` behind a `docker` command.
- **Demo.** An entry in `demos.yml` cannot choose its runner.
