# Plan de Mejora de UI y Refactorización de Program.cs

## Objetivo
Mejorar la presentación de la aplicación de consola y limpiar `Program.cs` separando la lógica de presentación de la configuración de inicio.

## Cambios Propuestos

### 1. Mejoras en `ConsoleHelper` (Presentation Layer)
Actualizar `SuperProguetto.Presentation.Helpers.ConsoleHelper` para incluir métodos visuales estandarizados:
- `MostrarEncabezado(string titulo)`: Para mostrar títulos con formato de caja/color.
- `MostrarMenu(string[] opciones)`: Para renderizar menús de forma consistente.

### 2. Crear `MainMenu` (Presentation Layer)
Crear una nueva clase `SuperProguetto.Presentation.UI.MainMenu` que encapsule la lógica del bucle principal de la aplicación.
- Recibirá `IServiceProvider` para resolver los menús específicos (ClienteMenu, etc.) bajo demanda.
- Usará `ConsoleHelper` para la visualización.

### 3. Refactorizar `Program.cs`
- Eliminar la lógica del bucle `while(true)` y el `switch` gigante.
- Registrar `MainMenu` en el contenedor de inyección de dependencias.
- El `Main` solo se encargará de:
    1. Configuración (ConfigurationBuilder).
    2. Inyección de Dependencias (ServiceCollection).
    3. Verificación de conexión a BD.
    4. Ejecutar `MainMenu`.

## Beneficios
- **Código más limpio**: `Program.cs` se reduce significativamente.
- **Consistencia Visual**: Todos los menús y encabezados tendrán el mismo estilo.
- **Mantenibilidad**: Fácil de agregar nuevas opciones al menú principal sin tocar el punto de entrada de la app.

## Archivos Afectados
#### [MODIFY] [ConsoleHelper.cs](file:///e:/Desktop/3er%20Parcial/SuperProguett/SuperProguetto/Presentation/Helpers/ConsoleHelper.cs)
#### [NEW] [MainMenu.cs](file:///e:/Desktop/3er%20Parcial/SuperProguett/SuperProguetto/Presentation/UI/MainMenu.cs)
#### [MODIFY] [Program.cs](file:///e:/Desktop/3er%20Parcial/SuperProguett/SuperProguetto/Program.cs)
