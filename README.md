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

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

This project is licensed under the Apache-2.0 License.
