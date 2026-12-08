# Pichón: datos públicos

Datos que usa la app Pichón y que se publican para que les lleguen a todas las
familias sin publicar una versión nueva de la app.

- `calendario-vacunas.json`: Calendario Nacional de Vacunación de Argentina (de 0 a
  11 años) y campañas vigentes. Fuente: Ministerio de Salud de la Nación,
  https://www.argentina.gob.ar/salud/vacunas

La app lo lee de
`https://raw.githubusercontent.com/curyAilen/pichon-datos/main/calendario-vacunas.json`
una vez por día.

## Cómo se actualiza

Cada cambio llega como PR (lo prepara una revisión semanal de la web oficial) y se
publica sólo cuando Federico lo aprueba. Las reglas del formato están en el repo de
la app, en `docs/calendario-vacunas.md`. Las más importantes:

- Subir `version` en 1 y explicar el cambio en `changes`, en palabras simples.
- Nunca cambiar ni borrar el `id` de una dosis que ya salió.
- Este repo no tiene nada privado: no subas datos de personas ni código.
