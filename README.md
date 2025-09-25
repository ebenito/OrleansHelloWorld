Proyecto realizado siguiendo los pasos de Tutorial de [MS Learning](https://learn.microsoft.com/es-es/dotnet/orleans/tutorials-and-samples/tutorial-1)

# 🧪 Tutorial: Aplicación mínima con Orleans (.NET)

Este repositorio acompaña el tutorial oficial de Microsoft Learn para crear una aplicación mínima con [Orleans](https://learn.microsoft.com/dotnet/orleans/). El objetivo es entender los componentes básicos de una solución Orleans, sin incluir lógica de producción como manejo de errores.

## 📋 Prerrequisitos

- Visual Studio 2022 o posterior
- SDK de .NET 7.0 o superior
    - Esta implementación usa .NET 9, pero los ultimos paquetes del SDK de Orleans son de .NET 8, no obstante la ejecución es correcta.

## 🏗️ Estructura del proyecto

La solución se compone de **cuatro proyectos**:

1. `GrainInterfaces`: Biblioteca con interfaces de grano.
2. `Grains`: Biblioteca con clases de grano.
3. `Silo`: Aplicación de consola que hospeda el silo.
4. `Client`: Aplicación de consola que actúa como cliente.


```markdown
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
