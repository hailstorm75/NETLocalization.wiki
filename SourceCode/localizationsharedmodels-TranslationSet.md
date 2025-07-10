# TranslationSet `Public class`

## Description
Set of translations for a specific [TranslationSet](localizationsharedmodels-TranslationSet).[Namespace](#namespace) and [TranslationSet](localizationsharedmodels-TranslationSet).[Key](#key)

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.Models
  Localization.Shared.Models.TranslationSet[[TranslationSet]]
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `string` | [`Key`](#key)<br>Key identifying the translation | `get` |
| `string` | [`Namespace`](#namespace)<br>Namespace for separating translations into logical groups | `get` |
| [`LString`](./localizationsharedmodels-LString) | [`Source`](#source)<br>Localized string utilizing this translation set | `get, init` |
| `IReadOnlyDictionary`&lt;`string`, `string`&gt; | [`Translations`](#translations)<br>Culture-keyed translations | `get, init` |

## Details
### Summary
Set of translations for a specific [TranslationSet](localizationsharedmodels-TranslationSet).[Namespace](#namespace) and [TranslationSet](localizationsharedmodels-TranslationSet).[Key](#key)

### Remarks
Translation sets are provided by classes marked with [TranslationProviderAttribute](./localizationsharedattributes-TranslationProviderAttribute) and are consumed by the [ITranslator](./localizationsharedinterfaces-ITranslator) implementation

### Constructors
#### TranslationSet
```csharp
public TranslationSet()
```

### Properties
#### Namespace
```csharp
public string Namespace { get; }
```
##### Summary
Namespace for separating translations into logical groups

##### Example
`Dialogs` would be a namespace for dialog-related translations

#### Key
```csharp
public string Key { get; }
```
##### Summary
Key identifying the translation

##### Example
`DialogTitle` would be a key for a dialog title translation

#### Translations
```csharp
public IReadOnlyDictionary<string, string> Translations { get; init; }
```
##### Summary
Culture-keyed translations

##### Remarks
The keys in this dictionary are lowercase RFC 4646 language tags (e.g., "en-US", "fr-FR") mapped to their respective localized strings

#### Source
```csharp
public LString Source { get; init; }
```
##### Summary
Localized string utilizing this translation set

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
