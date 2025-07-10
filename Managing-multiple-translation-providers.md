## Introduction

More complex projects will contain multiple translation providers, all of which must be loaded into the `ITranslator` for them to be accessible.

This can become cumbersome quite quickly. Fortunately, you can make your life easier with the provider aggregate generator.

## Steps

In your UI app project, create a class that will collect all providers from the given project and all its dependencies.
Let's call this class `TranslationsAggregate`. Decorate the class with the `TranslationProviderAggregate` attribute:

```csharp
[TranslationProviderAggregate]
public static partial class TranslationsAggregate;
```

Assuming that you have at least one shared translation project referenced and at least one translation provider within the UI project, the generator shall produce the following code:

```csharp
static partial class TranslationsAggregate
{
    public static global::System.Collections.Generic.IEnumerable<global::Localization.Shared.Models.TranslationSet> GetTranslations()
    {
        foreach (var translation in global::MyUIAppTranslationsProvider.GetTranslations())
            yield return translation;
        foreach (var translation in global::MySharedProjectTranslationsProvider.GetTranslations())
            yield return translation;
    }

    public static void LoadTranslations(this global::Localization.Shared.Interfaces.ITranslator translator)
        => translator.RegisterTranslations(GetTranslations());
}
```

> The `MyUIAppTranslationsProvider` and `MySharedProjectTranslationsProvider` are illustrative names

## Profit

With the code generated, all that remains is to load the translations. And that is as simple as using the generated extension method `LoadTranslations` on your `ITranslator` instance.

```csharp
var serviceCollection = new ServiceCollection();
serviceCollection
    // ... Your other DI service registrations
    .AddSingleton<ITranslator, Translator>();
Ioc.Default.ConfigureServices(serviceCollection.BuildServiceProvider());

CultureManager.Initialize(Ioc.Default);

var translator = Ioc.Default.GetRequiredService<ITranslator>();
translator.LoadTranslations();

// Or: TranslationsAggregate.LoadTranslations(translator);
```