# Changelog

What changes for the people who use the package: what you can do now, what behaves differently, and what to change.

## 1.0.4 (unreleased)

### Fixed

- **The documentation of the package depends on the stable documentation system** (`Abstractions.Documentation.Packaging` 1.0.0), where 1.0.3
  depended on its release candidate. The package itself is unchanged.

## 1.0.3 (2026-12-05)

### Changed

- **The README says what is true from 1.0 on**: a repository floats the step at `1.*`, and `Abstractions.Conventions` requires 1.0.2.

## 1.0.2 (2026-12-05)

### Fixed

- **No ABSSKILL001 for the same version of a package from another NuGet cache**: two projects that copied a skill from the same package and version,
  restored into different caches (a script or a container with a cache of its own, `NUGET_PACKAGES`, `RestorePackagesPath`), were taken for different
  versions ("1.0.0-rc.4 here and 1.0.0-rc.4 there"), and restoring at once did not help. A package's folders are now compared by its id and version.

## 1.0.1 (2026-12-03)

### Fixed

- **A fresh copy in a dev container gets the line endings that git wants again**, where the workspace is owned by another user, as when it is mounted
  from the machine: git refused the repository ("detected dubious ownership"), and the files were written as their packages have them. The step asks
  git with `-c safe.directory=*`, as it only reads the attributes; git before 2.39 still refuses, and the files are written as before.
- **The message says why git gave no line endings**, git's own error, where it said "Without git" for a git that refused the repository; "Without git"
  is for no git at all. It is a message of low importance, as before.
- **A git that does not answer within ten seconds is stopped**, not left running after the build.

## 1.0.0 (2026-12-03)

The build step that copies the agent skills of a project's packages into its repository, in a repository of its own. Until 1.0.0-preview.33 it was
released from `Abstractions.Conventions`, whose changelog has its changes until then; its versions continue here, from 1.0.0-preview.34.

### 1.0 for a repository that starts with it

The sections below are the changes between the previews. What 1.0 is, for a repository that has not used them:

- **What it does**: a build copies the agent skills of every package a project uses (also of those it gets through another package) into the
  repository, `.claude/skills` or `.agents/skills`, where agents find them. Nothing is copied until a project sets `AbstractionsAgentSkills` (`claude`,
  `agents`, both, or `all`), with `AbstractionsAgentSkillsRoot` for the folder that gets them, the root of the repository from its
  `Directory.Build.props`. `AbstractionsAgentSkillsExclude` leaves skills out.
- **What you commit**: the skills, which it writes with the line endings that the repository's `.gitattributes` wants; not the step's lists in
  `.abstractions-agent-skills/`, which every build writes again. A skill that a package drops goes from the repository with its next build, and a file
  put there by hand is never deleted.
- **Where it copies nothing**: on a build server and in a container (`TF_BUILD`, `CI`, `DOTNET_RUNNING_IN_CONTAINER`), which it says;
  `AbstractionsAgentSkillsOnBuildServer=true` copies there too.
- **Projects on different versions** of a package warn (ABSSKILL001), naming the packages and the other projects; restore them all at once.
- **A package with skills** adds them to `AbstractionsAgentSkillFile` in its own build file, and depends on this package at the minimum `1.0.0`.
- **What it keeps through 1.x**, for the versions of itself and the older copies of `AgentSkills.targets` that run beside it in one repository: the
  layout of its lists and records, its place in the build, its items and settings, and the target `AbstractionsBeforeListAgentSkills` (the README's
  "What it keeps through 1.x").
- **The SDKs**: the .NET 8 SDK (Visual Studio 2022 17.10) and later; it is tested on the .NET 8, 10 and 11 SDKs.
- **A repository that used a version before 1.0.0-preview.8** may still have its list file, `.claude/skills/.abstractions-agent-skills`, and fails with
  `MSB4018 … AbstractionsUpdateAgentSkillsList … IOException: Cannot create '….claude\skills\.abstractions-agent-skills'`: delete the file, commit the
  deletion, and build (the README's "What it keeps through 1.x").

### Changed since 1.0.0-rc.1

- **A fresh copy has the line endings that git wants for it**: the step asks git for the attributes `eol` and `text` of the files it writes (once a
  build, and not when it writes none), and writes CRLF or LF as the repository's `.gitattributes` says, as `.claude/skills/** text=auto eol=crlf` in
  the conventions' template. rc.1 wrote a fresh copy as the package had it, mostly LF, which git then showed as changed with no difference, as after
  deleting `.claude/skills` and building. Without git, outside a repository, or for a file that is not text, it writes the file as the package has it.
- **The README says which minimum to require**: `1.0.0`, and a later one only for a fix that the users need; in place of what each preview brought,
  which is in this changelog. And it names the case of a project that drops its last package with skills, which keeps them until its list is
  deleted.

### Changed since 1.0.0-preview.36

- **A build in a container no longer fails under a culture that writes decimals with a comma, nor in a parallel build**: the step compared the minutes
  since the mark of its dev-container message with 5, and MSBuild writes a number as text before it compares it. On the .NET 8 SDK on Windows, with a
  culture such as Norwegian, it wrote `0,038`, and a second build within five minutes failed (MSB4086); in a parallel build, where another project had
  written the mark a moment before, it wrote `6.1E-05`, which failed on every SDK. It compares the times in whole ticks now, and its tests check that
  every comparison in it is of whole numbers.
- **Tested on the .NET 8, 10 and 11 SDKs**, the .NET 8 SDK on Windows: the last two fixes were each of a failure that only some SDKs had.

### Removed since 1.0.0-preview.36

- **The cleanup of 1.0.0-preview.7's single list**: preview.7 kept its list in one file, `.abstractions-agent-skills`, where the folder of the lists
  is now, and later versions deleted it. A working tree whose last build used `Abstractions.Conventions` 1.0.0-preview.7, and none since, deletes
  `.claude/skills/.abstractions-agent-skills` (and `.agents/skills/.abstractions-agent-skills`) once if it is a file; the build fails otherwise, as it
  can not make the folder of that name.

### Changed since 1.0.0-preview.35

- **A second build in a container no longer fails** on the .NET 8 and 10 SDKs: the mark that says the dev-container message once was read with
  `File.GetLastWriteTimeUtc`, which their MSBuild does not allow in a property function, so a project after the first, or a build within five minutes,
  failed in any container that is not a build server (a dev container, or a Dockerfile in a repository that sets `AbstractionsAgentSkills`). A test now
  checks that the step uses only the property functions that the .NET 8 SDK allows.
- **The package's repository has no commit**: preview.35 had the commit of the private repository against the mirror's address, which GitHub does not
  know. As the toolchain does for a mirror, the address alone.
- **A skill dropped whose folder keeps a file put there by hand is said in a default build**: its own files go, and the hand's stay (preview.35 said it
  only in the detailed log).

### Changed since 1.0.0-preview.33

- **A public place for another package's targets**: `AbstractionsBeforeListAgentSkills`, a target that runs before the step lists the skills, where a
  target with `BeforeTargets` (or `AfterTargets`) of it may set `AbstractionsAgentSkillsExclude`, as the toolchain of the conventions does with the kind
  of repository. It is kept through 1.x, as the targets that start with an underscore are not.
- **In a dev container, the step says why it copies nothing**: in a container that is not a build server, at the default verbosity, and once for the
  repository, not by every project. On a build server it is said at normal verbosity, as before.
- **A skill's removal is said once also under load**: only the project that removes the skill's folder says it. A project that deleted some of its
  files, and found the folder still there (as another project was still deleting its own), said it too, and the message came twice; it says so in the
  detailed log now.
- **The package has a page of its own on the documentation sites**, from the documentation library of its repository, where its address
  (`/packages/Abstractions.AgentSkills.Targets`) leads, as it did to the conventions' copy of the page.
- **The package's repository address is its public mirror on GitHub**, [Abstractions-AS/agent-skills-targets](https://github.com/Abstractions-AS/agent-skills-targets),
  which the pipeline writes each stable release to.
- **The repository of the package** is `Abstractions.AgentSkills.Targets` (Abstractions Packages); its README says what the step keeps for the versions
  of itself and the copies of `AgentSkills.targets` that run beside it.
