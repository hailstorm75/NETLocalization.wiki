# LStringJsonGenerationContext `Internal class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.JSON
  Localization.Shared.JSON.LStringJsonGenerationContext[[LStringJsonGenerationContext]]
  end
  subgraph System.Text.Json.Serialization.Metadata
System.Text.Json.Serialization.Metadata.IJsonTypeInfoResolver[[IJsonTypeInfoResolver]]
  end
  subgraph System.Text.Json.Serialization
System.Text.Json.Serialization.JsonSerializerContext[[JsonSerializerContext]]
  end
System.Text.Json.Serialization.Metadata.IJsonTypeInfoResolver --> Localization.Shared.JSON.LStringJsonGenerationContext
System.Text.Json.Serialization.JsonSerializerContext --> Localization.Shared.JSON.LStringJsonGenerationContext
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `JsonTypeInfo`&lt;[`LString`](./localizationsharedmodels-LString)&gt; | [`LString`](#lstring)<br>Defines the source generated JSON serialization contract metadata for a given type. | `get` |

#### Protected  properties
| Type | Name | Methods |
| --- | --- | --- |
| `JsonSerializerOptions` | [`GeneratedSerializerOptions`](#generatedserializeroptions)<br>The source-generated options associated with this context. | `get` |

#### Public Static properties
| Type | Name | Methods |
| --- | --- | --- |
| [`LStringJsonGenerationContext`](localizationsharedjson-LStringJsonGenerationContext) | [`Default`](#default)<br>The default JsonSerializerContext associated with a default JsonSerializerOptions instance. | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `JsonTypeInfo` | [`GetTypeInfo`](#gettypeinfo)(`Type` type) |

## Details
### Inheritance
 - `IJsonTypeInfoResolver`
 - `JsonSerializerContext`

### Constructors
#### LStringJsonGenerationContext [1/2]
```csharp
public LStringJsonGenerationContext()
```

#### LStringJsonGenerationContext [2/2]
```csharp
public LStringJsonGenerationContext(JsonSerializerOptions options)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `JsonSerializerOptions` | options |   |

### Methods
#### GetTypeInfo
```csharp
public override JsonTypeInfo GetTypeInfo(Type type)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `Type` | type |   |

### Properties
#### LString
```csharp
public JsonTypeInfo<LString> LString { get; }
```
##### Summary
Defines the source generated JSON serialization contract metadata for a given type.

#### Default
```csharp
public static LStringJsonGenerationContext Default { get; }
```
##### Summary
The default JsonSerializerContext associated with a default JsonSerializerOptions instance.

#### GeneratedSerializerOptions
```csharp
protected override JsonSerializerOptions GeneratedSerializerOptions { get; }
```
##### Summary
The source-generated options associated with this context.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
