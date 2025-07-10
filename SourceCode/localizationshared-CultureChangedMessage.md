# CultureChangedMessage `Public record`

## Description
Message for notifying about a culture change

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared
  Localization.Shared.CultureChangedMessage[[CultureChangedMessage]]
  end
  subgraph System
System.IEquatable_1[[IEquatable]]
  end
System.IEquatable_1 --> Localization.Shared.CultureChangedMessage
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Value`](#value)<br>Value of the new culture | `get, init` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `bool` | [`Equals`](#equals-12)(`...`) |
| `int` | [`GetHashCode`](#gethashcode)() |
| `string` | [`ToString`](#tostring)() |

#### Public Static methods
| Returns | Name |
| --- | --- |
| `bool` | `operator` [`!=`](#operator-)([`CultureChangedMessage`](localizationshared-CultureChangedMessage) left, [`CultureChangedMessage`](localizationshared-CultureChangedMessage) right) |
| `bool` | `operator` [`==`](#operator-)([`CultureChangedMessage`](localizationshared-CultureChangedMessage) left, [`CultureChangedMessage`](localizationshared-CultureChangedMessage) right) |

## Details
### Summary
Message for notifying about a culture change

### Inheritance
 - `IEquatable`&lt;[`CultureChangedMessage`](localizationshared-CultureChangedMessage)&gt;

### Constructors
#### CultureChangedMessage
```csharp
public CultureChangedMessage(string Value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | Value | Value of the new culture |

##### Summary
Message for notifying about a culture change

### Methods
#### ToString
```csharp
public override string ToString()
```

#### Operator !=
```csharp
public static bool operator !=(CultureChangedMessage left, CultureChangedMessage right)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CultureChangedMessage`](localizationshared-CultureChangedMessage) | left |   |
| [`CultureChangedMessage`](localizationshared-CultureChangedMessage) | right |   |

#### Operator ==
```csharp
public static bool operator ==(CultureChangedMessage left, CultureChangedMessage right)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CultureChangedMessage`](localizationshared-CultureChangedMessage) | left |   |
| [`CultureChangedMessage`](localizationshared-CultureChangedMessage) | right |   |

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
public virtual bool Equals(CultureChangedMessage other)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`CultureChangedMessage`](localizationshared-CultureChangedMessage) | other |   |

### Properties
#### Value
```csharp
public string Value { get; init; }
```
##### Summary
Value of the new culture

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
