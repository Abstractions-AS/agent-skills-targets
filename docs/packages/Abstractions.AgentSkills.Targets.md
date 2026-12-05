# Abstractions.AgentSkills.Targets

The build targets that copy the agent skills of the packages a project uses into its repository, where agents such as Claude Code and GitHub Copilot find them. It has no skills of its own: packages with skills depend on it, and their consumers get it with them.

## Installation

```
dotnet add package Abstractions.AgentSkills.Targets
```

## Use

Nothing is copied until a project asks for it, in its project file or a `Directory.Build.props` (not with `-p:` on the command line, which makes it a
global property that the step can not clear after it has copied, so that the older copies of the step and packages' own targets still see it):

```xml
<PropertyGroup>
  <AbstractionsAgentSkills>claude</AbstractionsAgentSkills>
  <AbstractionsAgentSkillsRoot>$(MSBuildThisFileDirectory)</AbstractionsAgentSkillsRoot>
</PropertyGroup>
```

- `AbstractionsAgentSkills`: `claude` (`.claude/skills`, which Claude Code reads), `agents` (`.agents/skills`, which GitHub Copilot and other agents read), both (`claude;agents`), or `all`.
- `AbstractionsAgentSkillsRoot`: the folder that gets `.claude` and `.agents`, the project's own by default; the root of the repository, from a `Directory.Build.props` there, so that an agent finds the skills wherever it starts.
- `AbstractionsAgentSkillsExclude`: skills not to copy, by their names, separated by `;`, as the application skills of a set in a repository of packages. A skill that was copied before is removed.
- `AbstractionsAgentSkillsOnBuildServer`: `true` to copy on a build server and in a container build too (`TF_BUILD`, `CI`, or `DOTNET_RUNNING_IN_CONTAINER` set), where nothing is copied by default, as no one commits the copies there; as for a test of the step that runs in a pipeline.

A build copies the skills of every package the project uses, also of those it gets through another package, and only the files that changed, once for a
project (in the first of its target frameworks). It keeps a list of what it wrote for each project, in `.abstractions-agent-skills/<project>` in the
skills folder: a skill that a new version of a package removes or renames goes from the repository too, unless another project still has it, whatever the
order in which the projects build; and a skill's folder goes when it has no files left. It never deletes what it did not write, as a skill put there by
hand. A file it writes gets the line endings that git wants for it in the repository (`eol` in `.gitattributes`, as
`.claude/skills/** text=auto eol=crlf`), so that git does not show a fresh copy as changed; without git, or for a file that is not text, it writes the
file as the package has it, and it leaves alone a copy that differs only in its line endings. Commit the skills, and leave the lists out of git, every
build writes them again, with the paths of its machine:

```gitignore
.claude/skills/.abstractions-agent-skills/
.agents/skills/.abstractions-agent-skills/
```

A clone without them treats the skills it has as put there by hand until a build copies them again. The same folder holds the step's temporary files
(`.tmp/`), which a stopped build may leave and a later build deletes, and where each project copies each skill from (`.sources/`).

- **Projects on different versions**: NuGet resolves a floating version for each project, so after a new version of a package, projects that were not
  restored again copy its older skills, and the copies change with whichever project builds last. The project with the older version warns
  (ABSSKILL001), once for each set of versions, naming each package with its two versions, the other projects it found with them, and the skills; the project
  with the newer version says it in the detailed log, and where the folders are not versions of one package, both warn. Restore every project at once (`dotnet restore <solution> --force-evaluate`, or the solution in Visual Studio where `dotnet` can not load a
  project), or reference the same version in both, then build. Where the versions differ on purpose, `NoWarn` ABSSKILL001. It sees only projects that
  run this step from 1.0.0-preview.22 on, as an older step records nothing, and not a project restored since it last copied, which copies again. On a
  fresh tree, it comes from the build after both have copied: the project that is behind compares with what the others have recorded.

- **Moving to it**: skills copied before (by an older version of the step) are on no list, and so are never removed. Delete `.claude/skills` once and
  build, so that every skill is on a list.
- **A project that is removed** leaves its list behind, and its skills with it: delete its list. Its record in `.sources/` goes with its list; until
  then, the other projects' builds say that its project file is gone, and which list to delete (not for a project whose restore's file alone is gone,
  as after a clean).
- **A project that drops its last package with skills** keeps them too, without a word: the step came with that package, and leaves with it, so
  nothing updates the project's list. Delete its list, and build.

Packages released before this one carry a copy of an older version of the step. They work together: this step copies their skills too, and their own
step does nothing.

## Several versions in one repository

NuGet gives each project the lowest version of this package that the project's packages allow, so the projects of one repository can run different
versions of the step on the same skills folder. They work together: a later version reads what an earlier one wrote (see What it keeps through 1.x). A
version that changes the step is built next to published ones in this package's tests before it is released.

The minimum that a package with skills requires is `1.0.0`: every version of 1.x has what 1.0.0 has. Require a later one only for a fix that its users
need, which the changelog names; a fix reaches every repository anyway, as the repositories reference the step themselves, floating (below).

A repository's own version of this package, in its `Directory.Packages.props`, is at least the minimum that the packages it uses require: a project gets
both, and a lower one fails the restore with NU1605. `Abstractions.Conventions` requires `1.0.2` (from 1.0.0-rc.6 on), for its fixes.

A repository that publishes skills references it directly too, floating (`1.*`), private, from the root
`Directory.Build.props`, so that its own build has the newest step; the project that packs the skills keeps its dependency at the minimum (below) with
`<PackageReference Update="Abstractions.AgentSkills.Targets" VersionOverride="1.0.0" PrivateAssets="none" />` in its project file.

### What it keeps through 1.x

For the versions of itself and the copies of `AgentSkills.targets` that run beside it in one repository:

- the layout of the lists, `.abstractions-agent-skills/<project>`, a path on each line, and of the records in `.sources/`, which the versions from
  1.0.0-preview.24 on read (the versions before 1.0.0-preview.8 kept one list file in place of the folder, and can not run beside later ones);
- its place in the build, first (in front of `BuildDependsOn`), the items `HerreruudAgentSkillFile` and `AbstractionsAgentSkillFile`, the settings it
  clears when it has copied (`AbstractionsAgentSkills`, `HerreruudAgentSkills`), and `AbstractionsAgentSkillsRequested`, which keeps what was asked for;
- the target `AbstractionsBeforeListAgentSkills` (below). Its other targets, which start with an underscore, may change.

A repository that used a version before 1.0.0-preview.8 may still have that list file, `.claude/skills/.abstractions-agent-skills` (or under
`.agents`), where the step now keeps a folder. The build then fails with `MSB4018: The "AbstractionsUpdateAgentSkillsList" task failed unexpectedly`,
`IOException: Cannot create '….claude\skills\.abstractions-agent-skills' because a file or directory with the same name already exists`. Delete it if it
is a file, commit the deletion, and build.

## For a package with skills

A package that carries skills for its users adds them to the step in a build file of its own, `build/<PackageId>.targets` (and `buildTransitive/`), with
the path of its skills folder:

```xml
<Project>
  <ItemGroup>
    <AbstractionsAgentSkillFile Include="$(MSBuildThisFileDirectory)..\skills\**\*" />
  </ItemGroup>
</Project>
```

and depends on this package, with every asset, at a minimum version rather than a floating one, so that a consumer's restore that has not seen the
newest version yet does not fail (NU1107):

```xml
<PackageReference Include="Abstractions.AgentSkills.Targets" Version="1.0.0" PrivateAssets="none" />
```

- **The minimum is for the package's users.** A project of the package's own repository that references this package directly, as tests of the
  step, takes the highest version that any package in that project requires (`VersionOverride` under central package management): another package
  there may require a newer one than the minimum, and a lower direct reference fails with NU1605.
- **The item is `AbstractionsAgentSkillFile`**, which the step reads from 1.0.0-preview.13 on, below every minimum a package may require now. Its first
  name, `HerreruudAgentSkillFile`, is still read, by every version of the step and the copies released before this package, for the packages that use it.
- **A build tool** (a development dependency, which marks its references private) lets this one through, also when it packs without dependencies
  (`SuppressDependenciesWhenPacking`): without it, its consumers get no step. It goes no further than the consumer, which adds a development dependency
  with `PrivateAssets="all"`.
- **Its own targets that decide which skills are copied** run before `AbstractionsBeforeListAgentSkills`, the step's public place for them
  (`<Target Name="…" BeforeTargets="AbstractionsBeforeListAgentSkills">`), and may set `AbstractionsAgentSkillsExclude` there, as the toolchain of
  the conventions does with the kind of repository.
- **Its own targets check `AbstractionsAgentSkillsRequested`**, not `AbstractionsAgentSkills` or `HerreruudAgentSkills`: the step clears those two once it
  has copied, so that the older copies of the step do nothing, and keeps what was asked for in `AbstractionsAgentSkillsRequested`. A package that copies
  its skill by default without being asked skips that when `AbstractionsAgentSkillsRequested` is set.

