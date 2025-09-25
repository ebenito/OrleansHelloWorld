Proyecto realizado siguiendo los pasos del **Tutorial de [MS Learning](https://learn.microsoft.com/es-es/dotnet/orleans/tutorials-and-samples/tutorial-1)**

---

# 🧪 Tutorial: Aplicación mínima con Orleans (.NET)

Este repositorio acompaña el tutorial oficial de Microsoft Learn para crear una aplicación mínima con Orleans. El **objetivo** es entender los componentes básicos de una solución Orleans, sin incluir lógica de producción como manejo de errores.

## 📋 Prerrequisitos

- Visual Studio 2022 o superior
- SDK de .NET 7.0 o superior
    - Esta implementación usa .NET 9, pero los ultimos paquetes del SDK de Orleans son de .NET 8, no obstante la ejecución es correcta.

## 🏗️ Estructura del proyecto

La solución se compone de **cuatro proyectos**:

1. `GrainInterfaces`: Biblioteca con interfaces de grano.
2. `Grains`: Biblioteca con clases de grano.
3. `Silo`: Aplicación de consola que hospeda el silo.
4. `Client`: Aplicación de consola que actúa como cliente.

## 📦 Paquetes NuGet necesarios

| Proyecto         | Paquetes NuGet                                                                 |
|------------------|---------------------------------------------------------------------------------|
| Silo             | `Microsoft.Orleans.Server`, `Microsoft.Extensions.Logging.Console`, `Microsoft.Extensions.Hosting` |
| Client           | `Microsoft.Orleans.Client`, `Microsoft.Extensions.Logging.Console`, `Microsoft.Extensions.Hosting` |
| GrainInterfaces  | `Microsoft.Orleans.Sdk`                                                        |
| Grains           | `Microsoft.Orleans.Sdk`, `Microsoft.Extensions.Logging.Abstractions`          |

## 🧩 Implementación

### 1. Interfaz de grano (`GrainInterfaces/IHello.cs`)

```csharp
namespace GrainInterfaces;

public interface IHello : IGrainWithIntegerKey
{
    ValueTask<string> SayHello(string greeting);
}
```

### 2. Clase de grano (`Grains/HelloGrain.cs`)

```csharp
using GrainInterfaces;
using Microsoft.Extensions.Logging;

namespace Grains;

public class HelloGrain : Grain, IHello
{
    private readonly ILogger _logger;

    public HelloGrain(ILogger<HelloGrain> logger) => _logger = logger;

    public ValueTask<string> SayHello(string greeting)
    {
        _logger.LogInformation("SayHello message received: greeting = {Greeting}", greeting);
        return ValueTask.FromResult($"Client said: \"{greeting}\", so HelloGrain says: Hello!");
    }
}
```

### 3. Silo (`Silo/Program.cs`)

```csharp
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

IHostBuilder builder = Host.CreateDefaultBuilder(args)
    .UseOrleans(silo => {
        silo.UseLocalhostClustering()
            .ConfigureLogging(logging => logging.AddConsole());
    })
    .UseConsoleLifetime();

using IHost host = builder.Build();
await host.RunAsync();
```

### 4. Cliente (`Client/Program.cs`)

```csharp
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.DependencyInjection;
using GrainInterfaces;

IHostBuilder builder = Host.CreateDefaultBuilder(args)
    .UseOrleansClient(client => {
        client.UseLocalhostClustering();
    })
    .ConfigureLogging(logging => logging.AddConsole())
    .UseConsoleLifetime();

using IHost host = builder.Build();
await host.StartAsync();

IClusterClient client = host.Services.GetRequiredService<IClusterClient>();
IHello friend = client.GetGrain<IHello>(0);
string response = await friend.SayHello("Hi friend!");
Console.WriteLine($"{response} Press any key to exit...");
Console.ReadKey();

await host.StopAsync();
```

## ▶️ Ejecución

1. Compila la solución.
2. Ejecuta el proyecto `Silo`:
   ```bash
   dotnet run
   ```
   Espera el mensaje: `Application started. Press Ctrl+C to shut down.`

3. Ejecuta el proyecto `Client` en otra terminal:
   ```bash
   dotnet run
   ```

4. Verás la respuesta del grano en consola:
   ```
   Client said: "Hi friend!", so HelloGrain says: Hello!
   ```

5. Presiona cualquier tecla para salir.
