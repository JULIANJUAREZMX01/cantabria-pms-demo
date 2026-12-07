# ADR-016 — El vocabulario del admin se reconoce en la capa legacy

**Fecha:** 2026-12-07 · **Estado:** Aceptado · **Turno:** semanal (mantenimiento)

## Contexto

El panel de recepción escribe los estados en español: `Cerrada` al hacer check-out y `Pagado` al cobrar. La capa anticorrupción (`src/domain/legacy.ts`) traduce lo que publica Base44 a los valores internos del dominio, pero sus mapas solo conocían `finalizada`, `checked_out`, `pagada`, `paid` y `charged_to_room`.

Consecuencia medida sobre los datos vivos del 7 de diciembre:

- La estancia de Laura Vega (hab. 105, cerrada el 26 de octubre) entraba al dominio como **reservada**, no como finalizada. Una habitación ya liberada seguía contando como llegada pendiente.
- El pago de esa misma estancia (`Pagado`) entraba como **pendiente**, así que el selector `revenue` no lo contaba.
- El auditor semanal emitía dos avisos `unknown-enum` en cada corrida (reporte del 30 de noviembre), que se leían como ruido de datos y no como el bug de traducción que eran.

El vocabulario del admin y el del dominio se habían separado sin que nadie lo notara, porque los valores heredados en inglés (`checked_in`, `paid`) sí estaban mapeados.

## Decisión

Ampliar los mapas de la capa legacy para aceptar el vocabulario que escribe el admin:

- `STAY_STATUS_MAP`: `cerrada`, `cerrado`, `finalizado` → `finalizada`.
- `PAYMENT_MAP`: `pagado` → `pagada`.

El vocabulario canónico del dominio no cambia (`finalizada`, `pagada`). No se migran datos ni se reescriben registros: la traducción ocurre al leer, que es exactamente el trabajo de esta capa. Se añade una prueba de regresión que verifica que una estancia `Cerrada` + `Pagado` se lee como finalizada y pagada, y que no genera avisos.

## Consecuencias

- Ocupación, ingresos y cola de limpieza reflejan la realidad de recepción sin tocar la base.
- El auditor deja de emitir dos avisos falsos por turno.
- 43/43 pruebas en verde (42 previas + la nueva).
- Reversible: `git revert` de un solo commit. Si mañana el admin adopta otro vocabulario, se agrega al mapa y la prueba lo cubre.
- Límite conocido: el mapa es explícito, no heurístico. Un valor nuevo que nadie mapee seguirá cayendo al valor por defecto con su aviso, que es el comportamiento correcto (visible, no silencioso).
