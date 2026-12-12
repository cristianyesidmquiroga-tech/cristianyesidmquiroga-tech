# Reglas del repositorio

## Bases de datos (regla número uno, por encima de todas)

- Jamás se borra una base de datos: ni producción, ni staging, ni local, ni la de pruebas. Nada de `DROP DATABASE`, `DROP TABLE`, `TRUNCATE`, `DELETE` sin `WHERE`, `docker compose down -v`, `docker volume rm`, `supabase db reset`, `flyway clean`, borrar un archivo `.sqlite` ni migraciones que eliminen tablas o columnas con datos. Si una tarea parece necesitarlo, se para y se le pregunta al dueño del repo; nada más lo autoriza.
- Migraciones, datos nuevos y CRUD completo se prueban solo en una base de pruebas aparte: mismo esquema (aplicando las migraciones) y llena solo con datos inventados. Nada de datos reales, ni copias de ellos, ni datos parecidos. Si algo falla ahí, a la base original no le pasa nada.
- Las pruebas nunca se conectan a la base real: usan una base en memoria o su propia variable de conexión de pruebas, y fallan si esa variable falta.
- Antes de cualquier cambio de esquema en una base real, respaldo verificado.

## Comandos

- Probar todo: `node --test "pruebas/*.test.js"` (obligatorio antes de cada commit)
- Entregar: `node "D:/NITRO 5/Skills/git/entregar.js" "tipo: descripcion" --probar "node --test pruebas/*.test.js"`

## Reglas

- Leer `docs/learnings.md` antes de empezar y anotar ahí cada error que se repita.
- Una funcionalidad por rama y por PR; commits `tipo: descripción` en español.
- Nada de force, reset --hard, amend ni rebase sobre lo publicado; se corrige con `git revert`.
- Sin atribución a herramientas de IA en commits, PRs ni archivos.
- Archivos de código de máximo 700 líneas.
- El `.env` real no se sube; cada variable nueva va documentada en `.env.example`.
- Los SVG van sin dependencias externas y respetan `prefers-reduced-motion`.
- Una tarea solo se cierra con las pruebas en verde y su salida pegada en el PR.

## Estructura

- `img/`: animaciones SVG propias del perfil (hero, tarjetas, íconos)
- `pruebas/`: pruebas con `node --test`
- `scripts/`: generador de la tarjeta de racha; el workflow Graficos lo publica en la rama `salida`
