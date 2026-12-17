# Pure.Template

Project template for new **Pure** ecosystem NuGet libraries.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

`Pure.Template` is the canonical starting point for new Pure ecosystem packages. It ships with a shared `.editorconfig`, a `dotnet-tools.json` tool manifest (CSharpier, Stryker), GitHub Actions workflows for build/test and NuGet publish, and standard `CODEOWNERS` and `CODE_OF_CONDUCT.md` files — so a new library can be bootstrapped consistently without manually copying configuration from another repo. It does not include a solution or `.csproj` files; add your projects under `src/`.

## What's included

| Item | Description |
|------|-------------|
| `src/.editorconfig` | Shared code style rules for the Pure ecosystem |
| `CODEOWNERS` | Default ownership configuration |
| `CODE_OF_CONDUCT.md` | Contributor code of conduct |
| `src/.config/dotnet-tools.json` | Tool manifest (CSharpier, Stryker) |
| `.github/workflows/build-and-test.yml` | CI workflow: restore, build, check formatting, test, and run mutation tests on every pull request targeting `main` (pushes are not built) |
| `.github/workflows/publish-nuget.yml` | Publish workflow: triggered on git tag push |
