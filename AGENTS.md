# dotnet-caching

Multi-target .NET library repository for shared caching abstractions, composition, Azure Table Storage integration, and consumer testing helpers.

Follow the shared [delivery workflow](https://github.com/frasermolyneux/.github/blob/main/docs/delivery-workflow.md).

## Locations

- Solution: `src/MX.Caching.slnx`
- Packages: `src/MX.Caching.Abstractions`, `src/MX.Caching`, `src/MX.Caching.TableStorage`, `src/MX.Caching.Testing`
- Unit tests: `src/MX.Caching.Tests`
- Azurite integration tests: `src/MX.Caching.IntegrationTests`
- Repository guide: `docs/README.md`

## Commands

```pwsh
dotnet build src/MX.Caching.slnx
dotnet test src/MX.Caching.slnx --filter "FullyQualifiedName!~IntegrationTests"
dotnet test src/MX.Caching.slnx --filter "FullyQualifiedName~MyTestClass.MyTestMethod"
dotnet format src/MX.Caching.slnx --verify-no-changes
```

## Constraints

- Preserve public caching contracts and the boundaries between abstractions, composition, storage integration, and testing helpers.
- `MX.Caching.Testing` is a published consumer surface, not an internal test-only project.
- Keep package versions centralized in `Directory.Packages.props`; project `PackageReference` entries remain versionless.
- Keep package identities, target frameworks, package READMEs, and `version.json` behavior unchanged unless explicitly requested.
- Build generates packages; do not publish them during validation.
- Run Azurite-backed integration tests only when Table Storage behavior requires them.
- Sonar uses the released source-bound workflow and catalog-projected analysis inputs; keep its protected check and unit selection intact. Full-profile migration is not yet complete (see the repository guide).
- The released `native-codeql` component replaces the original producer after independently verified current-head/default acceptance. Preserve its catalog inputs, immutable release, Actions/C# coverage and completed processing without a Sonar token; component evidence is not full-profile acceptance.

## Documentation

- [Repository guide](docs/README.md)
- [Package overview](README.md)
