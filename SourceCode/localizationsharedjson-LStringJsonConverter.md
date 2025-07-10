# LStringJsonConverter `Public class`

## Description
JSON converter for [LString](./localizationsharedmodels-LString) instances

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.JSON
  Localization.Shared.JSON.LStringJsonConverter[[LStringJsonConverter]]
  end
  subgraph System.Text.Json.Serialization
System.Text.Json.Serialization.JsonConverter_1[[JsonConverter]]
  end
System.Text.Json.Serialization.JsonConverter_1 --> Localization.Shared.JSON.LStringJsonConverter
```

## Members
### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| [`LString`](./localizationsharedmodels-LString) | [`Read`](#read)(ref `Utf8JsonReader` reader, `Type` typeToConvert, `JsonSerializerOptions` options) |
| `void` | [`Write`](#write)(`Utf8JsonWriter` writer, [`LString`](./localizationsharedmodels-LString) value, `JsonSerializerOptions` options) |

## Details
### Summary
JSON converter for [LString](./localizationsharedmodels-LString) instances

### Inheritance
 - `JsonConverter`&lt;[`LString`](./localizationsharedmodels-LString)&gt;

### Constructors
#### LStringJsonConverter
```csharp
public LStringJsonConverter()
```

### Methods
#### Read
```csharp
public override LString Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ref` `Utf8JsonReader` | reader |   |
| `Type` | typeToConvert |   |
| `JsonSerializerOptions` | options |   |

#### Write
```csharp
public override void Write(Utf8JsonWriter writer, LString value, JsonSerializerOptions options)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Utf8JsonWriter` | writer |   |
| [`LString`](./localizationsharedmodels-LString) | value |   |
| `JsonSerializerOptions` | options |   |

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
