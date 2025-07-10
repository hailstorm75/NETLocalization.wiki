# TranslationProviderAttribute `Public class`

## Description
Attribute for marking a class as a target for translation generation

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.Attributes
  Localization.Shared.Attributes.TranslationProviderAttribute[[TranslationProviderAttribute]]
  end
  subgraph System
System.Attribute[[Attribute]]
  end
System.Attribute --> Localization.Shared.Attributes.TranslationProviderAttribute
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Source`](#source)<br>Translation file name | `get` |

## Details
### Summary
Attribute for marking a class as a target for translation generation

### Inheritance
 - `Attribute`

### Constructors
#### TranslationProviderAttribute
```csharp
public TranslationProviderAttribute(string source)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | source | Translation file source |

##### Summary
Default constructor

### Properties
#### Source
```csharp
public string Source { get; }
```
##### Summary
Translation file name

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
