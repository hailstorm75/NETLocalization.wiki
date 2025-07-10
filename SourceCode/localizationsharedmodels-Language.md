# Language `Public class`

## Description
Model representing an available language

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.Models
  Localization.Shared.Models.Language[[Language]]
  end
  subgraph System
System.IEquatable_1[[IEquatable]]
  end
System.IEquatable_1 --> Localization.Shared.Models.Language
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`DisplayName`](#displayname)<br>Native language name | `get, init` |
| `string` | [`Key`](#key)<br>RFC 4646 key for the given language | `get, init` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| `bool` | `operator` [`!=`](#operator-)([`Language`](localizationsharedmodels-Language) left, [`Language`](localizationsharedmodels-Language) right) |
| `bool` | `operator` [`==`](#operator-)([`Language`](localizationsharedmodels-Language) left, [`Language`](localizationsharedmodels-Language) right) |
| [`Language`](localizationsharedmodels-Language) | `implicit` `operator` [`Language`](#operator-language-12)(`...`) |
| `string` | `implicit` `operator` [`string`](#operator-string)([`Language`](localizationsharedmodels-Language) language) |

#### Public  methods
| Returns | Name |
| --- | --- |
| [`Language`](localizationsharedmodels-Language) | [`<Clone>$`](#clone)() |
| `bool` | [`Equals`](#equals-12)(`...`) |
| `int` | [`GetHashCode`](#gethashcode)() |
| `string` | [`ToString`](#tostring)() |

## Details
### Summary
Model representing an available language

### Inheritance
 - `IEquatable`&lt;[`Language`](localizationsharedmodels-Language)&gt;

### Constructors
#### Language
```csharp
public Language()
```

### Methods
#### Operator Language [1/2]
```csharp
public static implicit operator Language(string key)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key |   |

#### Operator Language [2/2]
```csharp
public static implicit operator Language(CultureInfo culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `CultureInfo` | culture |   |

#### Operator string
```csharp
public static implicit operator string(Language language)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](localizationsharedmodels-Language) | language |   |

#### ToString
```csharp
public override string ToString()
```

#### Operator !=
```csharp
public static bool operator !=(Language left, Language right)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](localizationsharedmodels-Language) | left |   |
| [`Language`](localizationsharedmodels-Language) | right |   |

#### Operator ==
```csharp
public static bool operator ==(Language left, Language right)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](localizationsharedmodels-Language) | left |   |
| [`Language`](localizationsharedmodels-Language) | right |   |

#### GetHashCode
```csharp
public override int GetHashCode()
```

#### Equals [1/2]
```csharp
public override bool Equals(object obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### Equals [2/2]
```csharp
public virtual bool Equals(Language other)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](localizationsharedmodels-Language) | other |   |

#### <Clone>$
```csharp
public Language <Clone>$()
```

### Properties
#### Key
```csharp
public string Key { get; init; }
```
##### Summary
RFC 4646 key for the given language

#### DisplayName
```csharp
public string DisplayName { get; init; }
```
##### Summary
Native language name

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
