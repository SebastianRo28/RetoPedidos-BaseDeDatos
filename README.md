# Scripts de Base de Datos — PedidosDB (SQL Server)

Scripts para crear en **cualquier máquina** la base de datos `PedidosDB`, sus tablas, restricciones, índices y datos de prueba que usa la API de Pedidos.

## Contenido

| Archivo | Descripción |
|---|---|
| `01_crear_base_datos.sql` | Crea la base `PedidosDB` (collation `Modern_Spanish_CI_AI`: búsquedas sin distinguir mayúsculas ni tildes). |
| `02_crear_tablas.sql` | Crea `Pedidos`, `Usuarios` y `__EFMigrationsHistory` con restricciones e índices, y registra la migración de EF Core. |
| `03_datos_iniciales.sql` | Inserta los usuarios de prueba y 8 pedidos de ejemplo. |
| `04_verificacion.sql` | Consultas de solo lectura para comprobar el resultado. |
| `99_eliminar_base_datos.sql` | **Opcional.** Elimina la base para empezar de cero (borra todos los datos). |
| `ejecutar_scripts.ps1` / `ejecutar_scripts.bat` | Ejecutan los scripts 01 → 04 en orden con `sqlcmd`. |
| `alternativo/migracion_ef_idempotente.sql` | Script generado por `dotnet ef migrations script --idempotent` (alternativa equivalente a 02 + 03). |

Todos los scripts son **re-ejecutables**: si un objeto o registro ya existe, se omite.

## Requisitos

- SQL Server 2019 o superior (Express, Developer, Standard…).
- `sqlcmd` en el PATH (viene con SQL Server / SSMS; también `winget install Microsoft.Sqlcmd`).

## Ejecución

### Opción 1 — PowerShell (recomendada)

```powershell
cd RetoPedidos-BaseDeDatos
.\ejecutar_scripts.ps1                                    # .\SQLEXPRESS con autenticación de Windows
```

Otras instancias:

```powershell
.\ejecutar_scripts.ps1 -Servidor "localhost"                                  # instancia por defecto
.\ejecutar_scripts.ps1 -Servidor "(localdb)\MSSQLLocalDB"                     # LocalDB
.\ejecutar_scripts.ps1 -Servidor "localhost,1433" -Usuario sa -Clave "<clave>" # autenticación SQL
```

> Si PowerShell bloquea el script por la política de ejecución: `powershell -ExecutionPolicy Bypass -File .\ejecutar_scripts.ps1`

### Opción 2 — CMD

```bat
ejecutar_scripts.bat              REM usa .\SQLEXPRESS
ejecutar_scripts.bat localhost    REM otra instancia
```

### Opción 3 — SSMS / Azure Data Studio

Abrir y ejecutar en orden `01`, `02`, `03` (y `04` para verificar).

### Opción 4 — Sin scripts

La API aplica las migraciones automáticamente al iniciar (`Database:AutoMigrate = true`) y crea la base con el mismo esquema y datos.

> Si la instancia no es `.\SQLEXPRESS`, actualice `ConnectionStrings:PedidosDb` en `RetoPedidos-Backend/src/Pedidos.Api/appsettings.json`.

## Modelo de datos

### `Pedidos`

Basada en el modelo referencial del reto, con columnas adicionales para **eliminación lógica** y **auditoría**.

| Columna | Tipo | Notas |
|---|---|---|
| `Id` | `INT IDENTITY` | PK |
| `NumeroPedido` | `VARCHAR(50)` | `NOT NULL`, **único** (`UX_Pedidos_NumeroPedido`) |
| `Cliente` | `VARCHAR(150)` | `NOT NULL` |
| `Fecha` | `DATETIME` | `NOT NULL` |
| `Total` | `DECIMAL(10,2)` | `NOT NULL`, `CHECK (Total > 0)` |
| `Estado` | `VARCHAR(50)` | `NOT NULL`, `CHECK` en (`Registrado`, `EnProceso`, `Enviado`, `Entregado`, `Cancelado`) |
| `Eliminado` | `BIT` | Eliminación lógica, por defecto `0` |
| `FechaEliminacion`, `EliminadoPor` | `DATETIME2`, `VARCHAR(150)` | Quién y cuándo eliminó |
| `FechaCreacion`, `CreadoPor` | `DATETIME2`, `VARCHAR(150)` | Auditoría (UTC) |
| `FechaModificacion`, `ModificadoPor` | `DATETIME2`, `VARCHAR(150)` | Auditoría (UTC) |

Índices: `UX_Pedidos_NumeroPedido` (único), `IX_Pedidos_Eliminado_Fecha`, `IX_Pedidos_Estado`.

### `Usuarios`

| Columna | Tipo | Notas |
|---|---|---|
| `Id` | `INT IDENTITY` | PK |
| `Email` | `VARCHAR(150)` | Único (`UX_Usuarios_Email`) |
| `NombreCompleto` | `VARCHAR(150)` | |
| `PasswordHash` | `VARCHAR(255)` | Hash **BCrypt** (nunca texto plano) |
| `Rol` | `VARCHAR(20)` | `Admin` o `User` |
| `Activo` | `BIT` | Por defecto `1` |
| `FechaCreacion` | `DATETIME2` | UTC |

## Usuarios de prueba

| Email | Contraseña | Rol |
|---|---|---|
| `admin@pedidos.com` | `Admin123*` | Admin |
| `user@email.com` | `123456` | User |

## Compatibilidad con EF Core

`02_crear_tablas.sql` registra la migración `20261218124808_InitialCreate` en `__EFMigrationsHistory`. Así, al iniciar la API, EF Core detecta que la base ya está al día y no intenta recrear las tablas. El esquema que crean los scripts se comparó contra el generado por la migración (columnas, tipos, collation, valores por defecto, índices y restricciones) y es idéntico.
