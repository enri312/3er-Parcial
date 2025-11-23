# Configuración de Docker para SuperProguetto

## Prerrequisitos
- Docker Desktop instalado (Windows).
- Docker Compose v4.51.0 (incluido con Docker Desktop).

## Pasos para levantar la base de datos
1. Abre una terminal en la carpeta del proyecto:
   ```
   cd "e:\Desktop\3er Parcial\SuperProguett"
   ```
2. Ejecuta:
   ```
   docker-compose up -d
   ```
   Esto descargará la imagen `postgres:18.1-alpine`, creará el contenedor `superproguetto_db` y ejecutará el script `init.sql` para crear el esquema y (opcional) los datos de ejemplo.
3. Verifica que el contenedor esté saludable:
   ```
   docker ps
   ```
   Deberías ver `superproguetto_db` con el estado `healthy`.

## Conexión desde la aplicación
Actualiza el archivo `appsettings.json` con la siguiente cadena de conexión:
```json
"ConnectionStrings": {
  "DefaultConnection": "Host=localhost;Port=5432;Database=superproguetto_db;Username=postgres;Password=admin123"
}
```
Esta cadena permite que la aplicación se conecte al contenedor Docker que ejecuta PostgreSQL 18.1.

## Detener y eliminar
- Detener: `docker-compose down`
- Eliminar datos persistentes: `docker-compose down -v`

## Notas
- El script `init.sql` está montado en `/docker-entrypoint-initdb.d/` y se ejecuta solo la primera vez que el volumen está vacío.
- Puedes volver a cargar datos modificando `init.sql` y recreando el contenedor con `docker-compose down -v && docker-compose up -d`.
