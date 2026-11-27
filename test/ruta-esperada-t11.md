# T11 — ruta esperada de cada consulta (documento interno del equipo)

> No se entrega a los participantes. Sirve para saber qué debería pasar en el motor al hacer las 10
> consultas de la tarea T11. Las rutas salen de `tests/test_t11_routing.py` (repo de la app).

| # | Consulta (resumen) | Ruta | Determinista (sin LLM) |
|---|---|---|---|
| 1 | Profesor + nota final de un curso | `composite:generic_composite` (separa en 2 sub-preguntas) | Sí (cada parte) |
| 2 | Nota actual + criterios de aprobación | `composite:pass_rules` | Sí |
| 3 | Valor del examen final + nota necesaria | `composite:needed_on_final` | Sí |
| 4 | 70 % en el final → ¿aprobado? + letra | `composite:grade_projection` | Sí |
| 5 | Intra y final + ponderación | `composite:grade_lookup` | Sí |
| 6 | Trabajos individuales vs equipo + valor | `composite:grades_by_element` | Sí |
| 7 | Cursos de Moodle + profesor + nota final | `space_aggregate` | Sí |
| 8 | Cuántos cursos con A- o mejor + lista | `space_aggregate` | Sí |
| 9 | Cursos con letra X o menos + profesor | `space_aggregate` | Sí |
| 10 | Cursos de Moodle terminados con letra X | `space_aggregate` | Sí |

## Qué esperar

- Las respuestas deterministas llegan en menos de 2 s (no pasan por el modelo).
- 7 a 10 usan la unión de los cursos de Moodle y de Mon Portail por sigle (p. ej. «17 cursos = 7
  de Moodle + 10 solo en el portal»), no una suma.
- Si la pregunta de filtro trae palabras que el motor no cubre, no responde a medias y cae al
  flujo normal.

## A validar en sesión (riesgo)

- «Quelle est ma moyenne cumulative ?» y «Dans quel programme suis-je inscrit ?» no pasan por
  `space_aggregate`; van por `calc_hybrid` / facts.
- Estas rutas se probaron con el enrutador y datos de prueba, **no** con datos reales de un
  participante: revisar al menos una sesión piloto antes de la recolección.
