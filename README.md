# AWS Toolkit Common

This repo contains shared components for the AWS Toolkits for

* [JetBrains](https://github.com/aws/aws-toolkit-jetbrains)
* [VS Code](https://github.com/aws/aws-toolkit-vscode/)
* [Visual Studio](https://github.com/aws/aws-toolkit-visual-studio)

Contributors looking to contribute to the above projects should consult the contributing guide (CONTRIBUTING.md)
in the repo they are interested in. This repo contains internal components that most contributors would find boring.

## Components

### Telemetry

Telemetry is the first shared component in this repository. It holds the metric definitions and the code generators
that turn them into typed telemetry code for each toolkit. [Read about telemetry here.](telemetry/README.md)

| Directory | Purpose |
| --- | --- |
| `telemetry/definitions` | Shared JSON definitions of metrics and their metadata |
| `telemetry/telemetrySchema.json` | Schema the definitions must follow |
| `telemetry/validation` | Validation of the definitions |
| `telemetry/vscode` | Generator published as `@aws-toolkits/telemetry` (TypeScript) |
| `telemetry/jetbrains` | Gradle plugin that generates Kotlin/Java code |
| `telemetry/csharp` | Generator for the Visual Studio toolkit (C#) |
| `telemetry/service`, `telemetry/design` | Telemetry service model and design docs |

To add a metric, define it once in `telemetry/definitions`. Each toolkit then regenerates its own code.

## Test Strategy

Each generator has its own tests, and the definitions are validated separately. Tests run in CI on pull requests.

| Area | Tooling | What is tested | Run locally |
| --- | --- | --- | --- |
| Definitions (`telemetry/definitions`) | Jest + `validate` script | Definitions conform to `telemetrySchema.json` and the repo's rules | `cd telemetry/validation && npm ci && npm test && npm run validate` |
| VS Code generator (`telemetry/vscode`) | Jest (`ts-jest`) | Parser and generator output, plus a check of the packaged JSON | `cd telemetry/vscode && npm ci && npm test` |
| JetBrains generator (`telemetry/jetbrains`) | Gradle (Kotlin tests) | Parser and generator output compared against files in `src/test/resources` | `cd telemetry/jetbrains && ./gradlew build` |
| C# generator (`telemetry/csharp`) | `dotnet test` | Definitions builder, generator output compared against sample data, and event extensions | `dotnet test -c Release telemetry/csharp/AwsToolkit.Telemetry.sln` |

Generator tests use input definitions and expected output as fixtures. When you change a generator, update the fixtures with it.

### CI

- `lint-telemetry-definitions.yaml` builds and tests the validation code, then validates the definitions.
- `csharp-ci.yaml` builds and tests the C# solution.
- `buildspec/` runs the Node, Kotlin and C# test suites in AWS CodeBuild.

Run the suite for each area you touched before opening a pull request.

## Best Practices

### Defining telemetry

- Name metrics `{namespace}_{did|will| }{verb}{Noun}` with the part after the namespace in camelCase, for example `toolkit_didLoadModule` or `s3_uploadObject`. Some legacy metrics break this rule, but new definitions must follow it.
- Name types in camelCase.
- Write a detailed description for every metric and type. Descriptions are generated into doc comments and are the source of truth for what a metric means. Mark deprecated metrics in the description.
- Keep entries in alphabetical order. `npm run fix` in `telemetry/validation` reorders them.
- Reuse existing types before adding a new one.
- Do not put sensitive or personally identifiable data in metric fields.
- Prototype in the toolkit repo first, then move the definitions into `telemetry/definitions` once the generated output looks right.
- Overriding a metric or type in a toolkit's extra telemetry files replaces all of its values, so check for existing definitions first.

### Making changes

- Run `npm run validate` in `telemetry/validation` before opening a pull request.
- Run the tests for each generator you changed (see [Test Strategy](#test-strategy)).
- Keep each pull request focused on one change. Do not reformat unrelated code.
- Format code to match `.prettierrc`: 4-space indent, single quotes, no semicolons, 120-character lines.
- Use clear commit messages.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

This project is licensed under the Apache-2.0 License.
