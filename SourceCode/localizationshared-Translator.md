# Translator `Public class`

## Description
Translation service

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared
  Localization.Shared.Translator[[Translator]]
  end
  subgraph Localization.Shared.Interfaces
  Localization.Shared.Interfaces.ITranslator[[ITranslator]]
  class Localization.Shared.Interfaces.ITranslator interfaceStyle;
  end
  subgraph System
System.IDisposable[[IDisposable]]
  end
Localization.Shared.Interfaces.ITranslator --> Localization.Shared.Translator
System.IDisposable --> Localization.Shared.Translator
```

## Members
### Properties
#### Public  properties
| Type | Name | Methods |
| --- | --- | --- |
| `ISet`&lt;`string`&gt; | [`AllowedLanguages`](#allowedlanguages)<br>Language keys that are allowed to be provided for selection | `get, init` |
| `string` | [`CurrentCulture`](#currentculture)<br>Currently active culture | `get, private set` |
| `string` | [`FallbackCulture`](#fallbackculture)<br>Default fallback culture key | `get, init` |
| `IReadOnlyCollection`&lt;[`Language`](./localizationsharedmodels-Language)&gt; | [`LoadedLanguages`](#loadedlanguages)<br>Languages that have been loaded | `get` |

### Methods
#### Public  methods
| Returns | Name |
| --- | --- |
| `void` | [`ChangeCulture`](#changeculture)([`Language`](./localizationsharedmodels-Language) language)<br>Changes the current culture to the specified `language` |
| `void` | [`Dispose`](#dispose)() |
| `IEnumerable`&lt;[`LString`](./localizationsharedmodels-LString)&gt; | [`GetAllTranslations`](#getalltranslations)()<br>Retrieves all translations available in the translator |
| [`LEnum`](./localizationsharedmodels-LEnum) | [`GetEnum`](#getenum)(`object` enumField)<br>Retrieves a caches or provides a new [LEnum](./localizationsharedmodels-LEnum) for the given `enumField` |
| `bool` | [`IsLocalizationKnown`](#islocalizationknown)(`string` key, `string` namespace)<br>Determines whether the given `key` is known in the given `namespace` . |
| `void` | [`RegisterTranslations`](#registertranslations-12)(`...`)<br>Registers a `translations` |
| `string` | [`Translate`](#translate-12)(`...`)<br>Translates a string with the given `key` , `namespace` to the specified culture `culture` . |
| `string` | [`TranslateArgs`](#translateargs-14)(`...`)<br>Translates a parametrized string with the given `key` and `namespace` |
| `bool` | [`TryGetString`](#trygetstring)(`string` key, `string` namespace, out [`LString`](./localizationsharedmodels-LString) result) |

## Details
### Summary
Translation service

### Inheritance
 - [
`ITranslator`
](./localizationsharedinterfaces-ITranslator)
 - `IDisposable`

### Constructors
#### Translator
```csharp
public Translator(ILogger<Translator> logger)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `ILogger`&lt;[`Translator`](localizationshared-Translator)&gt; | logger |   |

### Methods
#### GetEnum
```csharp
public virtual LEnum GetEnum(object enumField)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `object` | enumField | Enum field |

##### Summary
Retrieves a caches or provides a new [LEnum](./localizationsharedmodels-LEnum) for the given `enumField`

##### Returns
Localized enum field

#### RegisterTranslations [1/2]
```csharp
public virtual void RegisterTranslations(TranslationSet translations)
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
public virtual void RegisterTranslations(IEnumerable<TranslationSet> translationSets)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IEnumerable`&lt;[`TranslationSet`](./localizationsharedmodels-TranslationSet)&gt; | translationSets |   |

#### IsLocalizationKnown
```csharp
public virtual bool IsLocalizationKnown(string key, string namespace)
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
public virtual string Translate(string key, string namespace, string culture)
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
public virtual bool TryGetString(string key, string namespace, out LString result)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | key |   |
| `string` | namespace |   |
| `out` [`LString`](./localizationsharedmodels-LString) | result |   |

#### Translate [2/2]
```csharp
public virtual string Translate(string key, string namespace)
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

#### TranslateArgs [1/4]
```csharp
public virtual string TranslateArgs(string key, string namespace, object arg)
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
public virtual string TranslateArgs(string key, string namespace, object[] args)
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
public virtual string TranslateArgs(string key, string namespace, string culture, object arg)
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
public virtual string TranslateArgs(string key, string namespace, string culture, object[] args)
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
public virtual IEnumerable<LString> GetAllTranslations()
```
##### Summary
Retrieves all translations available in the translator

##### Returns
Enumeration of translations

#### ChangeCulture
```csharp
public virtual void ChangeCulture(Language language)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](./localizationsharedmodels-Language) | language | Target culture |

##### Summary
Changes the current culture to the specified `language`

#### Dispose
```csharp
public virtual void Dispose()
```

### Properties
#### CurrentCulture
```csharp
public virtual string CurrentCulture { get; private set; }
```
##### Summary
Currently active culture

#### FallbackCulture
```csharp
public virtual string FallbackCulture { get; init; }
```
##### Summary
Default fallback culture key

#### LoadedLanguages
```csharp
public virtual IReadOnlyCollection<Language> LoadedLanguages { get; }
```
##### Summary
Languages that have been loaded

#### AllowedLanguages
```csharp
public virtual ISet<string> AllowedLanguages { get; init; }
```
##### Summary
Language keys that are allowed to be provided for selection

##### Remarks
Leaving this empty means that all loaded languages are allowed

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
