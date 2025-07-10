# LString `Public class`

## Description
Localized string

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.Models
  Localization.Shared.Models.LString[[LString]]
  end
  subgraph System.ComponentModel
System.ComponentModel.INotifyPropertyChanged[[INotifyPropertyChanged]]
  end
  subgraph System
System.IEquatable_1[[IEquatable]]
System.IComparable_1[[IComparable]]
System.IDisposable[[IDisposable]]
  end
System.ComponentModel.INotifyPropertyChanged --> Localization.Shared.Models.LString
System.IEquatable_1 --> Localization.Shared.Models.LString
System.IComparable_1 --> Localization.Shared.Models.LString
System.IDisposable --> Localization.Shared.Models.LString
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Identifier`](#identifier)<br>Localization unique identifier | `get` |
| `bool` | [`IsEmpty`](#isempty)<br>Determines whether the string is empty | `get` |
| `string` | [`Key`](#key)<br>Localization key | `get, init` |
| `string` | [`Namespace`](#namespace)<br>Localization namespace | `get, init` |
| `string` | [`String`](#string)<br>Localized string | `get, private set` |

### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| [`LString`](localizationsharedmodels-LString) | [`CreateConstant`](#createconstant)(`string` value)<br>Create a constant localized string |
| [`LString`](localizationsharedmodels-LString) | [`CreateFormatted`](#createformatted)([`LString`](localizationsharedmodels-LString) format, [`LString`](localizationsharedmodels-LString)`[]` args)<br>Creates a formatted localized string |
| (`string` namespace, `string` key) | [`SplitIdentifier`](#splitidentifier)(`string` identifier)<br>Splits a localized string identifier into its namespace and key components |
| `string` | `implicit` `operator` [`string`](#operator-string)([`LString`](localizationsharedmodels-LString) localized) |

#### Public  methods
| Returns | Name |
| --- | --- |
| `int` | [`CompareTo`](#compareto)([`LString`](localizationsharedmodels-LString) other) |
| `void` | [`Dispose`](#dispose)() |
| `bool` | [`Equals`](#equals-12)(`...`) |
| `string` | [`Format`](#format-12)(`...`)<br>Formats the localized string with supplied `args` |
| `int` | [`GetHashCode`](#gethashcode)() |
| `string` | [`ToString`](#tostring)() |

## Details
### Summary
Localized string

### Remarks
The provided string is localized based on the current culture, which is managed by the [CultureManager](./localizationshared-CultureManager) . 

 Constant [LString](localizationsharedmodels-LString) instances are not affected by culture changes and will always return the same value (see [LString](localizationsharedmodels-LString).CreateConstant(System.String) )

### Inheritance
 - `INotifyPropertyChanged`
 - `IEquatable`&lt;[`LString`](localizationsharedmodels-LString)&gt;
 - `IComparable`&lt;[`LString`](localizationsharedmodels-LString)&gt;
 - `IDisposable`

### Constructors
#### LString
```csharp
public LString()
```
##### Summary
Default constructor

### Methods
#### SplitIdentifier
```csharp
public static (string namespace, string key) SplitIdentifier(string identifier)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | identifier | Identifier in the format "Namespace:Key" |

##### Summary
Splits a localized string identifier into its namespace and key components

##### Returns
Tuple containing the namespace and key

#### CreateConstant
```csharp
public static LString CreateConstant(string value)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | value | Constant value |

##### Summary
Create a constant localized string

##### Returns
Created string

#### CreateFormatted
```csharp
public static LString CreateFormatted(LString format, LString[] args)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`LString`](localizationsharedmodels-LString) | format | Format source |
| [`LString`](localizationsharedmodels-LString)`[]` | args | Formatting arguments |

##### Summary
Creates a formatted localized string

##### Returns


#### Format [1/2]
```csharp
public string Format(object[] args)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object``[]` | args | Formatting arguments |

##### Summary
Formats the localized string with supplied `args`

##### Returns
Formatted string

#### Format [2/2]
```csharp
public string Format(object arg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | arg | Formatting argument |

##### Summary
Formats the localized string with supplied `arg`

##### Returns
Formatted string

#### Equals [1/2]
```csharp
public virtual bool Equals(LString other)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`LString`](localizationsharedmodels-LString) | other |   |

#### Equals [2/2]
```csharp
public override bool Equals(object obj)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | obj |   |

#### GetHashCode
```csharp
public override int GetHashCode()
```

#### CompareTo
```csharp
public virtual int CompareTo(LString other)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`LString`](localizationsharedmodels-LString) | other |   |

#### ToString
```csharp
public override string ToString()
```

#### Operator string
```csharp
public static implicit operator string(LString localized)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`LString`](localizationsharedmodels-LString) | localized |   |

#### Dispose
```csharp
public virtual void Dispose()
```

### Properties
#### Namespace
```csharp
public string Namespace { get; init; }
```
##### Summary
Localization namespace

#### Key
```csharp
public string Key { get; init; }
```
##### Summary
Localization key

#### Identifier
```csharp
public string Identifier { get; }
```
##### Summary
Localization unique identifier

#### IsEmpty
```csharp
public bool IsEmpty { get; }
```
##### Summary
Determines whether the string is empty

#### String
```csharp
public string String { get; private set; }
```
##### Summary
Localized string

### Events
#### PropertyChanged
```csharp
public event PropertyChangedEventHandler PropertyChanged
```

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
