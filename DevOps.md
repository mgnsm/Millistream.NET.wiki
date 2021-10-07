# DevOps
Millistream.NET is continuously integrated using GitHub Actions. Each pull-request (PR) against any of the protected `main` and `development` branches is automatically validated (the source code is built and tested) on cloud-hosted runners for macOS, Linux and Windows using the .NET Core CLI.

## Continuous Integration and Delivery (CI/CD)
There is a YAML-based CD pipeline (or action) for each package ([Millistream.Streaming](https://www.nuget.org/packages/Millistream.Streaming) and [Millistream.Streaming.DataTypes](https://www.nuget.org/packages/Millistream.Streaming.DataTypes) that builds and validates the `main` branch, versions the assemblies and produces a NuGet package:

- [Millistream.Streaming](../tree/main/.github/workflows/millistream.streaming.cd.yml)
- [Millistream.Streaming.DataTypes](../tree/main/.github/workflows/millistream.streaming.datatypes.cd.yml)

They are triggered when the repository is [tagged](https://git-scm.com/book/en/v2/Git-Basics-Tagging) with a release version.

Separate CI pipelines/actions are used to validate the PRs:

- [Millistream.Streaming (development)](../tree/main/.github/workflows/millistream.streaming.ci.yml)
- [Millistream.Streaming.DataTypes (development)](../tree/main/.github/workflows/millistream.streaming.datatypes.ci.yml)

The main reason for having separate CI actions is for the `GITHUB_RUN_NUMBER` default environment variable, which is used to version the assemblies, to only be increased when the `main` branch is built.

## Deployment
The packages that are produced by the CD actions are currently being manually validated and uploaded to NuGet.