# SpecularProviderServiceCollectionExtensions

- Kind: `class`
- Package: [Specular](/Specular/v0.5.0/api/specular.md)
- Version: `0.5.0`
- Namespace: `Specular`
- Target framework: `net10.0`
- Source: [GitHub](https://github.com/RocketSurgeonsGuild/Specular/blob/Branch.main.Sha.8e9c8a13eb9ee9e6d631c0b0dbef5e14bdf4089d/src/Specular/SpecularProviderServiceCollectionExtensions.cs)

Extension methods for the service collection using the compiled type provider

## Definition

```csharp
namespace Specular;

public static class SpecularProviderServiceCollectionExtensions
{
    // ...
}
```

## Methods

- [AddSpecularServiceRegistrations(IServiceCollection, ISpecularProvider)](/Specular/v0.5.0/api/specular/specularproviderservicecollectionextensions/methods.md#addspecularserviceregistrations-iservicecollection-ispecularprovider) : `IServiceCollection` `extension` -- Adds all the services with the [ServiceRegistrationAttribute](/Specular/v0.5.0/api/specular/serviceregistrationattribute.md) or [KeyedServiceRegistrationAttribute](/Specular/v0.5.0/api/specular/keyedserviceregistrationattribute.md) to the service collection
