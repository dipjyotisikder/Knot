<div align="center">

# Knot

**A fast, zero-dependency object mapper for .NET. Map entities to DTOs by convention, customize only what differs, and pay the reflection cost once.**

[![NuGet](https://img.shields.io/nuget/v/Knot?label=NuGet&color=004880)](https://www.nuget.org/packages/Knot)
[![Downloads](https://img.shields.io/nuget/dt/Knot?label=downloads&color=0f766e)](https://www.nuget.org/packages/Knot)
[![Build](https://github.com/dipjyotisikder/Knot/actions/workflows/dotnet.yml/badge.svg)](https://github.com/dipjyotisikder/Knot/actions/workflows/dotnet.yml)
[![.NET Standard 2.0](https://img.shields.io/badge/.NET%20Standard-2.0-512BD4)](https://learn.microsoft.com/dotnet/standard/net-standard)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e)](LICENSE)

[Install](#install) · [Quick start](#quick-start) · [Features](#features) · [Samples](#samples) · [Full guide](docs/guide.md) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

</div>

---

## Why Knot

Hand-written mapping code is repetitive and easy to get wrong; big mapping libraries bring dependencies and a lot of API to learn. Knot sits in between: an AutoMapper-style API you already know, in a small library with **no dependencies**, that compiles each map to an expression the first time and reuses it after.

## Install

```bash
dotnet add package Knot
```

Targets .NET Standard 2.0, so it runs on .NET Framework 4.6.1+, .NET Core 2.0+ and every modern .NET.

## Quick start

```csharp
using Knot;
using Knot.Configuration;

var config = new MapperConfiguration(cfg =>
{
    cfg.CreateMap<Employee, EmployeeDto>();   // matching names map automatically
});

IMapper mapper = config.CreateMapper();       // create once, reuse everywhere

EmployeeDto dto = mapper.Map<EmployeeDto>(employee);
```

### Customize what differs

```csharp
cfg.CreateMap<User, UserDto>(map =>
{
    map.ForMember(d => d.FullName, s => $"{s.FirstName} {s.LastName}");
    map.MapFrom(d => d.Contact, s => s.EmailAddress);
    map.Ignore(d => d.PasswordHash);
});
```

### Keep mappings in profiles

```csharp
public class UserProfile : Profile
{
    protected override void Configure()
    {
        CreateMap<User, UserDto>();
        CreateMap<Order, OrderDto>();
    }
}

var config = new MapperConfiguration(cfg => cfg.AddProfiles(typeof(UserProfile).Assembly));
```

### Use it with dependency injection

```csharp
builder.Services.AddSingleton(config.CreateMapper());

public class UsersController(IMapper mapper) : ControllerBase { ... }
```

## Features

| | |
|---|---|
| **Convention mapping** | Properties with the same name and a compatible type map with no setup. |
| **Custom members** | `ForMember` with a resolver, `MapFrom` from another property, `Ignore`. |
| **Collections** | `List<T>`, arrays and `IEnumerable<T>`. |
| **Nested objects** | Child objects map through their own type maps. |
| **Profiles** | Group maps in `Profile` classes, add one by one or scan an assembly. |
| **Type converters** | Plug in a `TypeConverter` for special conversions. |
| **Extension methods** | `source.MapTo<TDestination>(mapper)` for fluent code (`using Knot.Extensions;`). |
| **Map into an existing object** | Update an instance instead of creating a new one. |
| **Fast after the first call** | Maps are compiled to expressions and cached; metadata is looked up once. |

## Samples

Five runnable console apps in [`samples/`](samples), all part of `Knot.sln`:

| Sample | Shows |
|---|---|
| [BasicMapping](samples/BasicMapping) | Convention mapping in a few lines |
| [CustomPropertyMapping](samples/CustomPropertyMapping) | `ForMember`, `MapFrom`, `Ignore` |
| [CollectionMapping](samples/CollectionMapping) | Lists, arrays, enumerables |
| [MappingProfiles](samples/MappingProfiles) | Profiles and assembly scanning |
| [NestedObjects](samples/NestedObjects) | Object graphs with child maps |

```bash
dotnet run --project samples/BasicMapping
```

## Performance

Run the BenchmarkDotNet suite in [`tests/Knot.Benchmarks`](tests/Knot.Benchmarks) on your own machine. It measures single, collection and nested mappings against hand-written code as the baseline, plus configuration cost and allocations.

```bash
dotnet run -c Release --project tests/Knot.Benchmarks
```

## Documentation

The [full guide](docs/guide.md) covers every API, advanced scenarios such as nested graphs and assembly scanning, error handling, best practices, troubleshooting and an FAQ.

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md) and the [security policy](SECURITY.md).

## License

[MIT](LICENSE) © Dipjyoti Sikder
