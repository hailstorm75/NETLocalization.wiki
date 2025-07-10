# LEnum `Public class`

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.Models
  Localization.Shared.Models.LEnum[[LEnum]]
  end
  subgraph System.ComponentModel
System.ComponentModel.INotifyPropertyChanged[[INotifyPropertyChanged]]
  end
System.ComponentModel.INotifyPropertyChanged --> Localization.Shared.Models.LEnum
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `object` | [`EnumField`](#enumfield)<br>Wrapped enum field | `get` |
| `string` | [`String`](#string)<br>Localized string representation of the enum field | `get, set` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `string` | [`ToString`](#tostring)() |

## Details
### Inheritance
 - `INotifyPropertyChanged`

### Constructors
#### LEnum
```csharp
public LEnum(object enumField)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | enumField |   |

##### Summary
Default constructor

### Methods
#### ToString
```csharp
public override string ToString()
```

### Properties
#### String
```csharp
public string String { get; set; }
```
##### Summary
Localized string representation of the enum field

#### EnumField
```csharp
public object EnumField { get; }
```
##### Summary
Wrapped enum field

### Events
#### PropertyChanged
```csharp
public event PropertyChangedEventHandler PropertyChanged
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
