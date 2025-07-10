# CultureManager `Public class`

## Description
Singleton manager for handling culture and language changes in the application

## Diagram
```mermaid
  flowchart LR
  classDef interfaceStyle stroke-dasharray: 5 5;
  classDef abstractStyle stroke-width:4px
  subgraph Localization.Shared
  Localization.Shared.CultureManager[[CultureManager]]
  end
```

## Members
### Methods
#### Public Static methods
| Returns | Name |
| --- | --- |
| [`ITranslator`](./localizationsharedinterfaces-ITranslator) | [`GetTranslator`](#gettranslator)()<br>Get the current translator instance |
| `void` | [`Initialize`](#initialize-12)(`...`)<br>Initializes the [CultureManager](localizationshared-CultureManager) with the provided service provider |
| `void` | [`SetLanguage`](#setlanguage)([`Language`](./localizationsharedmodels-Language) language)<br>Changes the language of the application |

#### Internal Static methods
| Returns | Name |
| --- | --- |
| `void` | [`InternallyNotifyCultureChanged`](#internallynotifyculturechanged)([`Language`](./localizationsharedmodels-Language) language)<br>Notifies localized elements about a culture change |
| `bool` | [`TryRetrieveString`](#tryretrievestring)(`string` namespace, `string` key, out [`LString`](./localizationsharedmodels-LString) result) |

## Details
### Summary
Singleton manager for handling culture and language changes in the application

### Methods
#### Initialize [1/2]
```csharp
public static void Initialize(IServiceProvider serviceProvider)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `IServiceProvider` | serviceProvider | Instance of the service provider |

##### Summary
Initializes the [CultureManager](localizationshared-CultureManager) with the provided service provider

##### Exceptions
| Name | Description |
| --- | --- |
| ArgumentNullException | Thrown if `serviceProvider` is `null` |
| InvalidOperationException | Thrown if `serviceProvider` does not provide the required [ITranslator](./localizationsharedinterfaces-ITranslator) service |

#### Initialize [2/2]
```csharp
public static void Initialize(ITranslator translator)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`ITranslator`](./localizationsharedinterfaces-ITranslator) | translator | Translator instance to initialize with |

##### Summary
Initializes the [CultureManager](localizationshared-CultureManager) with the provided translator instance

#### GetTranslator
```csharp
public static ITranslator GetTranslator()
```
##### Summary
Get the current translator instance

##### Returns
Current translator instance. `null` if the [CultureManager](localizationshared-CultureManager) is not initialized

#### SetLanguage
```csharp
public static void SetLanguage(Language language)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](./localizationsharedmodels-Language) | language | Language to set |

##### Summary
Changes the language of the application

##### Exceptions
| Name | Description |
| --- | --- |
| InvalidOperationException | Thrown when the [CultureManager](localizationshared-CultureManager) is not initialized |
| ArgumentNullException | Thrown when the `language` is `null` |
| ArgumentException | Throw when the `language` parameter is invalid |

#### InternallyNotifyCultureChanged
```csharp
internal static void InternallyNotifyCultureChanged(Language language)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| [`Language`](./localizationsharedmodels-Language) | language |   |

##### Summary
Notifies localized elements about a culture change

#### TryRetrieveString
```csharp
internal static bool TryRetrieveString(string namespace, string key, out LString result)
```
##### Arguments
| Type | Name | Description |
| --- | --- | --- |
| `string` | namespace |   |
| `string` | key |   |
| `out` [`LString`](./localizationsharedmodels-LString) | result |   |

### Events
#### InternalCultureChanged
```csharp
internal static event EventHandler<CultureChangedMessage> InternalCultureChanged
```

#### LanguageChanged
```csharp
public static event EventHandler<Language> LanguageChanged
```
##### Summary
Invoked by the [CultureManager](localizationshared-CultureManager) when the language is changed

##### Remarks
For internal use only or for custom implementations of [ITranslator](./localizationsharedinterfaces-ITranslator) . 

 Use [CultureManager](localizationshared-CultureManager).SetLanguage(Localization.Shared.Models.Language) to change the language.

*Generated with* [*ModularDoc*](https://github.com/hailstorm75/ModularDoc)
