# TotovBuilder.Model

Data model shared by the .NET projects of [Totov Builder](https://www.totovbuilder.com): items, builds and configuration objects, with their JSON converters.

## Tech stack

- .NET 10 class library, no external dependency
- System.Text.Json converters
- Tests: xUnit, FluentAssertions, Moq

## Content

```
src
├── TotovBuilder.Model
│   ├── Abstractions/Items    # Item interfaces (IItem, IAmmunition, IArmor, IRangedWeapon, IMod...)
│   ├── Builds                # Inventory items and their mod slots
│   ├── Configuration         # Configuration of the Azure Functions, deployer and website, Tarkov values, changelog...
│   ├── Items                 # Item implementations, prices, barters, mod slots, item categories
│   └── Utils                 # Game modes, localized items and prices, presets
│       └── JsonConverters    # Reduced JSON converters
└── TotovBuilder.Model.Test
    ├── TestData              # Test data shared with the test projects of the other repositories
    └── Utils/JsonConverters  # Serialization tests
```

### Reduced JSON

To reduce the size of the data files downloaded by the website, items, prices and inventory items are serialized with converters inheriting from `ReducedJsonConverter`:

- properties are written with short names (`[JsonPropertyName]`);
- properties having their default value and empty arrays are not written.

These converters are only used for serialization.

> [!IMPORTANT]
> The TotovBuilder.Website TypeScript models (`src/models`) mirror these types. Any change to the model must also be applied to the website.

## Usage

This library is not published as a NuGet package. It is referenced as a project by TotovBuilder.AzureFunctions and TotovBuilder.Deployer, which expect this repository to be cloned next to them:

```
TotovBuilder
├── TotovBuilder.AzureFunctions
├── TotovBuilder.Deployer
├── TotovBuilder.Model        # This repository
└── TotovBuilder.Shared
```

The test project is also referenced by their test projects to reuse its test data.

## Build and tests

```sh
dotnet build src/TotovBuilder.Model/TotovBuilder.Model.csproj
dotnet test src/TotovBuilder.Model.Test/TotovBuilder.Model.Test.csproj
```

This repository has no solution file. The projects are also included in the TotovBuilder.AzureFunctions and TotovBuilder.Deployer solutions.

## License

[CC BY-NC-SA 4.0](LICENSE)
