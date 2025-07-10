# LocalizedEnumFieldAttribute `Public class`

## Description
Attribute to localize an enum

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.Attributes
  Localization.Shared.Attributes.LocalizedEnumFieldAttribute[[LocalizedEnumFieldAttribute]]
  end
  subgraph System
System.Attribute[[Attribute]]
  end
System.Attribute --> Localization.Shared.Attributes.LocalizedEnumFieldAttribute
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Key`](#key)<br>Key of the translation | `get, set` |
| `string` | [`Namespace`](#namespace)<br>Namespace of the translation | `get` |

## Details
### Summary
Attribute to localize an enum

### Inheritance
 - `Attribute`

### Constructors
#### LocalizedEnumFieldAttribute
```csharp
public LocalizedEnumFieldAttribute(string namespace, string key)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | namespace |   |
| `string` | key |   |

##### Summary
Default constructor

### Properties
#### Namespace
```csharp
public string Namespace { get; }
```
##### Summary
Namespace of the translation

#### Key
```csharp
public string Key { get; set; }
```
##### Summary
Key of the translation

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
