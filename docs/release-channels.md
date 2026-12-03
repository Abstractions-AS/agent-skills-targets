---
order: 30
summary: The channels the packages are published in, what each is for, and how to follow one.
---
# Release channels

The build packages are published as a stable version and as prereleases. A prerelease lets you try a change before it is released, and the channel says how
far the change has come. The packages are published together, with the same version.

## The channels

| Channel | Example | For | On nuget.org |
| --- | --- | --- | --- |
| Alpha | `1.0.0-alpha.30` | Abstractions only, for testing in its own repositories. | No |
| Beta | `1.0.0-beta.12` | Anyone who wants to test what is coming. A setting can change, or be removed again. | No |
| Preview | `1.0.0-preview.3` | Anyone who wants to test what is coming, close to done. | Yes |
| Release candidate | `1.0.0-rc.2` | Anyone who wants to test the coming release. Only fixes are added. | Yes |
| Stable | `1.0.0` | Every project. | Yes |

A change goes through the channels in that order. On nuget.org, the prereleases start with preview: alpha and beta are only on the Abstractions feed.

Within a major version, a stable version keeps its properties, items and rules: a project that builds with one builds with the next. A new rule of the
analyzer is a warning, and comes in a minor version, with an entry in the changelog.

## The version numbers

A stable version is `major.minor.patch`. A prerelease is the stable version that it leads to, with the channel and a number: `1.0.0-preview.3` is a
preview of `1.0.0`. Prereleases sort before the stable version, and the channels in their order: `1.0.0-preview.3` < `1.0.0-rc.2` < `1.0.0`. Once a
release candidate of a version is published, the earlier channels continue with the next version.

## Choosing a version

Use the stable version unless you are testing something that is not released yet. Prereleases are only found when you ask for them:

```
dotnet add package Abstractions.AgentSkills.Targets --prerelease
```

A floating version takes new versions as they are published:

| Version | Takes |
| --- | --- |
| `1.*` | The newest stable version of 1 |
| `1.*-preview*` | The newest preview or stable version of 1 |
| `1.*-rc*` | The newest release candidate or stable version of 1 |

With central package management, a floating version in `Directory.Packages.props` needs
`<CentralPackageFloatingVersionsEnabled>true</CentralPackageFloatingVersionsEnabled>`.
