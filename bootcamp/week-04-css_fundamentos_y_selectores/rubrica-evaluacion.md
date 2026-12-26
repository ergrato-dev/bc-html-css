# Rúbrica de Evaluación — Semana 04: CSS Fundamentos y Selectores

<!-- uso-ia:inicio -->
> [!IMPORTANT]
> **Condición para evaluar:** la entrega incluye `USO-IA.md` completo, según la
> [política de uso de IA](../../docs/uso-de-ia.md). Si falta, se devuelve sin nota y se puede corregir una vez. Ocultar
> el uso de IA se trata como plagio. Declararlo no baja la nota.
<!-- uso-ia:fin -->

## 📊 Distribución de puntos

| Tipo | % | Pts |
|------|---|-----|
| 🧠 Conocimiento | 30% | 30 |
| 💪 Desempeño | 40% | 40 |
| 📦 Producto | 30% | 30 |

---

## 🧠 Conocimiento (30 pts)

### Cuestionario (20 pts)

| # | Pregunta | Pts |
|---|----------|-----|
| 1 | ¿Cuál selector tiene mayor especificidad: `.card` o `div.card`? ¿Por qué? | 4 |
| 2 | ¿Qué diferencia hay entre el combinador espacio (` `) y el `>` en CSS? | 3 |
| 3 | ¿Por qué se recomienda evitar `!important` y cuándo sería justificado? | 4 |
| 4 | Dado: `p { color: red }` y `p { color: blue }` en la misma hoja, ¿qué color se aplica? | 3 |
| 5 | ¿Qué propiedades CSS se heredan por defecto y cuáles no? Da 2 ejemplos de cada tipo. | 3 |
| 6 | ¿Cuál es la diferencia entre `initial`, `inherit` y `unset`? | 3 |

### Identificación visual (10 pts)

El instructor mostrará código CSS con problemas de especificidad o cascada. El estudiante debe identificar qué estilo se aplica finalmente y explicar por qué.

---

## 💪 Desempeño (40 pts)

### Ejercicio 01 — Selectores básicos (14 pts)

| Criterio | Pts |
|----------|-----|
| Usa al menos 5 tipos de selectores distintos | 6 |
| Selectores de atributo presentes | 4 |
| Combinadores (descendiente, hijo, hermano) | 4 |

### Ejercicio 02 — Especificidad (12 pts)

| Criterio | Pts |
|----------|-----|
| Calcula correctamente los valores de especificidad dados | 6 |
| Resuelve conflictos de estilo usando especificidad, no !important | 6 |

### Ejercicio 03 — Herencia y reset (14 pts)

| Criterio | Pts |
|----------|-----|
| Aplica reset CSS básico | 4 |
| Usa `inherit` y `initial` correctamente | 4 |
| Propiedades heredadas vs no heredadas identificadas | 6 |

---

## 📦 Producto (30 pts) — Página Estilizada con Selectores

| Criterio | Nivel 4 | Nivel 3 | Nivel 2 | Nivel 1 | Pts máx |
|----------|---------|---------|---------|---------|---------|
| Variedad de selectores | 6+ tipos | 4-5 tipos | 2-3 tipos | Solo clases | 10 |
| Sin !important | Cero usos | Máx 1 justificado | 2-3 usos | 4+ usos | 8 |
| Especificidad controlada | Todos los estilos claros y predecibles | La mayoría sin conflictos | Algunos conflictos resueltos | Muchos conflictos | 7 |
| CSS externo + organización | CSS en archivo separado, comentado por secciones | CSS externo sin comentarios | CSS parcialmente inline | Todo inline | 5 |
