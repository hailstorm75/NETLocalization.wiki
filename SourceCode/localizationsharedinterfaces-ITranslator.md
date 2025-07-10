# ITranslator `Public interface`

## Description
Interface for translation services

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared.Interfaces
  Localization.Shared.Interfaces.ITranslator[[ITranslator]]
  class Localization.Shared.Interfaces.ITranslator interfaceStyle;
  end
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `ISet`&lt;`string`&gt; | [`AllowedLanguages`](#allowedlanguages)<br>Language keys that are allowed to be provided for selection | `get, init` |
| `string` | [`CurrentCulture`](#currentculture)<br>Currently active culture | `get` |
| `string` | [`FallbackCulture`](#fallbackculture)<br>Default fallback culture key | `get, init` |
| `IReadOnlyCollection`&lt;[`Language`](./localizationsharedmodels-Language)&gt; | [`LoadedLanguages`](#loadedlanguages)<br>Languages that have been loaded | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ChangeCulture`](#changeculture)([`Language`](./localizationsharedmodels-Language) language)<br>Changes the current culture to the specified `language` |
| `IEnumerable`&lt;[`LString`](./localizationsharedmodels-LString)&gt; | [`GetAllTranslations`](#getalltranslations)()<br>Retrieves all translations available in the translator |
| [`LEnum`](./localizationsharedmodels-LEnum) | [`GetEnum`](#getenum)(`object` enumField)<br>Retrieves a caches or provides a new [LEnum](./localizationsharedmodels-LEnum) for the given `enumField` |
| `bool` | [`IsLocalizationKnown`](#islocalizationknown)(`string` key, `string` namespace)<br>Determines whether the given `key` is known in the given `namespace` . |
| `void` | [`RegisterTranslations`](#registertranslations-12)(`...`)<br>Registers a `translations` |
| `string` | [`Translate`](#translate-12)(`...`)<br>Translates a string with the given `key` and `namespace` . |
| `string` | [`TranslateArgs`](#translateargs-14)(`...`)<br>Translates a parametrized string with the given `key` and `namespace` |
| `bool` | [`TryGetString`](#trygetstring)(`string` key, `string` namespace, out [`LString`](./localizationsharedmodels-LString) result) |

## Details
### Summary
Interface for translation services

### Methods
#### RegisterTranslations [1/2]
```csharp
public void RegisterTranslations(TranslationSet translations)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`TranslationSet`](./localizationsharedmodels-TranslationSet) | translations | Translation set to register |

##### Summary
Registers a `translations`

##### Remarks
If the `translations` is already registered, it will be overwritten

#### RegisterTranslations [2/2]
```csharp
public void RegisterTranslations(IEnumerable<TranslationSet> translationSets)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;[`TranslationSet`](./localizationsharedmodels-TranslationSet)&gt; | translationSets |   |

#### IsLocalizationKnown
```csharp
public bool IsLocalizationKnown(string key, string namespace)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key | Translation set key |
| `string` | namespace | Translation set namespace |

##### Summary
Determines whether the given `key` is known in the given `namespace` .

##### Returns
True if the translation set is known

#### Translate [1/2]
```csharp
public string Translate(string key, string namespace)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key | Translation set key |
| `string` | namespace | Translation set namespace |

##### Summary
Translates a string with the given `key` and `namespace` .

##### Returns
Localized string

#### Translate [2/2]
```csharp
public string Translate(string key, string namespace, string culture)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key | Translation set key |
| `string` | namespace | Translation set namespace |
| `string` | culture | Target culture key in the RFC 4646 format |

##### Summary
Translates a string with the given `key` , `namespace` to the specified culture `culture` .

##### Returns
Localized string

#### TryGetString
```csharp
public bool TryGetString(string key, string namespace, out LString result)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key |   |
| `string` | namespace |   |
| `out` [`LString`](./localizationsharedmodels-LString) | result |   |

#### TranslateArgs [1/4]
```csharp
public string TranslateArgs(string key, string namespace, object arg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key | Translation set key |
| `string` | namespace | Translation set namespace |
| `object` | arg | Argument to supply to the parametrized string |

##### Summary
Translates a parametrized string with the given `key` and `namespace`

##### Returns
Localized string

#### TranslateArgs [2/4]
```csharp
public string TranslateArgs(string key, string namespace, object[] args)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key | Translation set key |
| `string` | namespace | Translation set namespace |
| `object``[]` | args | Arguments to supply to the parametrized string |

##### Summary
Translates a parametrized string with the given `key` and `namespace`

##### Returns
Localized string

#### TranslateArgs [3/4]
```csharp
public string TranslateArgs(string key, string namespace, string culture, object arg)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key | Translation set key |
| `string` | namespace | Translation set namespace |
| `string` | culture | Target culture |
| `object` | arg | Argument to supply to the parametrized string |

##### Summary
Translates a parametrized string with the given `key` and `namespace` to the specified `culture` .

##### Returns
Localized string

#### TranslateArgs [4/4]
```csharp
public string TranslateArgs(string key, string namespace, string culture, object[] args)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key | Translation set key |
| `string` | namespace | Translation set namespace |
| `string` | culture | Target culture |
| `object``[]` | args | Arguments to supply to the parametrized string |

##### Summary
Translates a parametrized string with the given `key` and `namespace` to the specified `culture` .

##### Returns
Localized string

#### GetAllTranslations
```csharp
public IEnumerable<LString> GetAllTranslations()
```
##### Summary
Retrieves all translations available in the translator

##### Returns
Enumeration of translations

#### ChangeCulture
```csharp
public void ChangeCulture(Language language)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](./localizationsharedmodels-Language) | language | Target culture |

##### Summary
Changes the current culture to the specified `language`

#### GetEnum
```csharp
public LEnum GetEnum(object enumField)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | enumField | Enum field |

##### Summary
Retrieves a caches or provides a new [LEnum](./localizationsharedmodels-LEnum) for the given `enumField`

##### Returns
Localized enum field

### Properties
#### FallbackCulture
```csharp
public string FallbackCulture { get; init; }
```
##### Summary
Default fallback culture key

#### LoadedLanguages
```csharp
public IReadOnlyCollection<Language> LoadedLanguages { get; }
```
##### Summary
Languages that have been loaded

#### AllowedLanguages
```csharp
public ISet<string> AllowedLanguages { get; init; }
```
##### Summary
Language keys that are allowed to be provided for selection

##### Remarks
Leaving this empty means that all loaded languages are allowed

#### CurrentCulture
```csharp
public string CurrentCulture { get; }
```
##### Summary
Currently active culture

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
