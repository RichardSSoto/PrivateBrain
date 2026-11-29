# T11 — ruta esperada de cada consulta (documento interno del equipo)

> No se entrega a los participantes. Sirve para saber qué debería pasar en el motor al hacer las 10
> consultas de la tarea T11. Las rutas salen de `tests/test_t11_routing.py` y
> `tests/test_compound_coherence.py` (repo de la app).

## Cómo se procesa una pregunta compuesta

1. **Puerta del orquestador.** Si la pregunta cabe en una sola receta determinista (una proyección,
   una lista de cursos…) se responde entera. Si no, se parte en cláusulas.
2. **Contexto compartido.** Cada cláusula se completa con lo que dijo la pregunta entera:
   «cet examen» pasa a ser «l'examen final», «chacun» pasa a ser los ítems nombrados justo antes
   (si no hay, se listan todas las evaluaciones del curso) y una hipótesis («si j'obtiens 70 %…»)
   acompaña a la cláusula que pide su resultado.
3. **Cada cláusula** pasa por la receta determinista; un cálculo que no se puede terminar responde
   con su aclaración, nunca con la nota ya registrada.
4. **Fusión.** Cada parte lleva como título las palabras del participante.

## Rutas

| # | Consulta (resumen) | Ruta | Determinista (sin LLM) |
|---|---|---|---|
| 1 | Profesor + nota final de un curso | orquestador: 2 cláusulas (profesor, nota) | Sí |
| 2 | Nota actual + criterios de aprobación | `composite:pass_rules` / `pass_rules_check` | Sí |
| 3 | Valor del examen final + nota necesaria | orquestador: `eval_weight` + `needed_on_final` (con «cet examen» resuelto) | Sí |
| 4 | 70 % en el final → ¿aprobado? + letra | entera: `composite:grade_projection` (veredicto, % final y letra en una respuesta) | Sí |
| 5 | Intra y final + ponderación | orquestador: `grade_lookup` (los dos ítems) + `eval_weight` (esos dos ítems) | Sí |
| 6 | Trabajos individuales vs equipo + valor | `composite:grades_by_element` | Sí |
| 7 | Cursos de Moodle + profesor + nota final | `space_aggregate` | Sí |
| 8 | Cuántos cursos con A- o mejor + lista | `space_aggregate` | Sí |
| 9 | Cursos con letra X o menos + profesor | `space_aggregate` | Sí |
| 10 | Cursos de Moodle terminados con letra X | `space_aggregate` | Sí |

## Qué esperar

- Las respuestas deterministas llegan en menos de 2 s (no pasan por el modelo).
- **Curso ya terminado (3 y 4).** Son preguntas hipotéticas: la 3 responde cuánto habría hecho falta
  en el examen final (mínimo en puntos y en %, regla que decide) y añade el resultado real al final;
  la 4 recalcula la nota con el 70 % en lugar de la nota real del final, y muestra el resultado real
  aparte. Nunca debe responder solo con la nota final registrada ni con la «situación actual».
- 5: las dos notas (intra y final) y el peso de cada uno, no los pesos de los proyectos.
- 7 a 10 usan la unión de los cursos de Moodle y de Mon Portail por sigle (p. ej. «17 cursos = 7
  de Moodle + 10 solo en el portal»), no una suma.
- Si la pregunta de filtro trae palabras que el motor no cubre, no responde a medias y cae al
  flujo normal.
- Si un cálculo no puede terminarse, la respuesta lo dice y pide precisar la evaluación.

## A validar en sesión (riesgo)

- «Quelle est ma moyenne cumulative ?» y «Dans quel programme suis-je inscrit ?» no pasan por
  `space_aggregate`; van por `calc_hybrid` / facts.
- Si el plan de cursos no trae tabla de letras, la 4 da el porcentaje pero no la letra.
- Estas rutas se probaron con el enrutador y datos de prueba, **no** con datos reales de un
  participante: revisar al menos una sesión piloto antes de la recolección.
