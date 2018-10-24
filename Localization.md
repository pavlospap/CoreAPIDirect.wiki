* [Supported cultures](https://github.com/pavlospap/CoreAPIDirect/wiki/Localization#supported-cultures)
* [Entity name localization](https://github.com/pavlospap/CoreAPIDirect/wiki/Localization#entity-name-localization)
## Supported cultures
Currently, the cultures that are supported for the library messages, are:
* *English (en)*
* *Greek (el)*
## Entity name localization
To have localized entity names in the library's messages, you need to create a service that implements the ```CoreApiDirect.Entities.IEntityLocalizer``` interface:
```csharp
internal class EntityLocalizer : IEntityLocalizer
{
    private readonly IStringLocalizer<SharedResource> _localizer;

    public EntityLocalizer(IStringLocalizer<SharedResource> localizer)
    {
        _localizer = localizer;
    }

    public string GetLocalizedEntityName(string entityName)
    {
        return _localizer[entityName];
    }
}
```
Then, you need to add this service in the ```ConfigureServices``` method:
```csharp
services.AddSingleton<IEntityLocalizer, EntityLocalizer>();
```
>*You can, always, choose a different lifetime for your service.*