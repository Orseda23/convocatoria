# Base de datos · Infantil Lada Langreo (Supabase)

## Archivos
- `schema.sql`: tablas (jugadores, asistencia, partidos, convocados, ajustes) y permisos.
- `seed.sql`: los 22 jugadores de la plantilla actual. Se puede ejecutar varias veces sin duplicar.
- `../index.html`: la app, conectada a Supabase.

## Puesta en marcha
1. Crear un proyecto en supabase.com (plan gratuito).
2. **SQL Editor**: pegar y ejecutar `schema.sql`, y después `seed.sql`.
3. **Authentication > Users > Add user**: crear un usuario (correo y contraseña) para cada persona del equipo.
   Desactiva el registro público en Authentication > Providers > Email si no quieres que se registre cualquiera.
4. **Project Settings > API**: copiar la URL del proyecto y la clave `anon` / `public`.
5. En `index.html`, sustituir al inicio del script:
   - `TU-PROYECTO` por el identificador de tu proyecto (la URL completa, `https://xxxx.supabase.co`).
   - `TU_CLAVE_ANON_PUBLICA` por la clave `anon`.
   La clave `anon` puede estar en la web porque las políticas de `schema.sql` solo permiten acceso a usuarios con sesión iniciada.
   Nunca pongas la clave `service_role` en la app.
6. Subir `index.html` y la carpeta `db/` a GitHub. Para publicar la app, activa GitHub Pages en el repositorio.

## Cómo funciona
- Todos los datos están en Supabase, así que cualquier persona con cuenta ve lo mismo al recargar.
- Asistencia: al guardar un día se reemplaza su registro completo (presentes y ausentes).
- Partidos: al cambiar la convocatoria se guardan el partido y sus convocados. Los "Otros jugadores" solo pasan
  a la base de datos cuando pulsas "Guardar" o los añades desde Asistencia.
- Borrador de la convocatoria: se guarda en `ajustes` y es compartido. Si dos personas la editan a la vez,
  gana el último cambio, así que conviene que una sola persona edite la convocatoria.
- Cada persona debe recargar la página para ver los cambios que hayan hecho otras.
- `jugadores.categoria` marca a los jugadores que vienen de otra categoría.
