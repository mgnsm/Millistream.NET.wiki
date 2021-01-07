# DevOps
Millistream.NET is continuously integrated using GitHub Actions. Each pull-request (PR) against any of the protected `main` and `development` branches is automatically validated (the source code is built and tested) on cloud-hosted runners for macOS, Linux and Windows using the .NET Core CLI.

## Continuous Integration (CI)
There is a "main" YAML-based CI pipeline (or action) for each package ([Millistream.Streaming](https://www.nuget.org/packages/Millistream.Streaming) and [Millistream.Streaming.DataTypes](https://www.nuget.org/packages/Millistream.Streaming.DataTypes) that builds and validates the `main` branch, versions the assemblies and produces a NuGet package:

- [Millistream.Streaming](../tree/main/.github/workflows/millistream.streaming.yml)
- [Millistream.Streaming.DataTypes](../tree/main/.github/workflows/millistream.streaming.datatypes.yml)

Millistream.Streaming only triggers on changes to files in [Source/Millistream.Streaming](../tree/main/Source/Millistream.Streaming) and Millistream.Streaming.DataTypes to changes in [Source/Millistream.Streaming.DataTypes](../tree/main/Source/Millistream.Streaming.DataTypes).

Separate pipelines/actions are used to validate the PRs:

- [Millistream.Streaming (development)](../tree/main/.github/workflows/millistream.streaming.development.yml)
- [Millistream.Streaming.DataTypes (development)](../tree/main/.github/workflows/millistream.streaming.datatypes.development.yml)

The main reason for having separate development/PR actions is for the `GITHUB_RUN_NUMBER` default environment variable, which is used to version the assemblies, to only be increased when the `main` branch is built.

## Deployment
The packages that are produced by the "main" actions are currently being manually validated and uploaded to NuGet.