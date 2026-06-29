# Análisis de US-05 — Create Task

---

## 1. Edge Cases no cubiertos

| # | Edge case | Por qué importa |
|---|-----------|-----------------|
| EC-01 | **Título con solo espacios/whitespace** | ¿Es un título válido? Un string `"   "` no es técnicamente vacío pero no aporta valor. La validación de "non-empty" es ambigua. |
| EC-02 | **Longitud máxima del título** | No hay límite definido. Un título de 10.000 caracteres puede romper la UI o exceder la columna de BD. |
| EC-03 | **Longitud máxima de la descripción** | Mismo problema. ¿Hay un campo `TEXT` sin límite o un `VARCHAR(N)`? |
| EC-04 | **Fecha límite en el pasado** | ¿Se permite? ¿Se muestra advertencia? Tiene impacto directo en el evento de Google Calendar (se crearía un evento ya vencido). |
| EC-05 | **Doble submit** (doble clic o doble Enter) | Puede crear dos tareas idénticas si el botón no se deshabilita tras el primer envío. |
| EC-06 | **Timeout de red durante el submit** | ¿El usuario ve error? ¿La tarea se creó o no? ¿Puede quedar en un estado inconsistente? |
| EC-07 | **Caracteres especiales en el título** | HTML, emojis, comillas, `<script>` — ¿se sanean? ¿Cómo se renderizan en la lista y en el evento de Google Calendar? |
| EC-08 | **Fecha límite exactamente a medianoche** | Relacionado con zonas horarias: según el timezone del servidor vs. el del cliente, puede moverse al día anterior o siguiente. |

---

## 2. Supuestos implícitos no declarados

| # | Supuesto | Impacto si es incorrecto |
|---|----------|--------------------------|
| AS-01 | Tras crear la tarea, el usuario **navega a la lista** | Si se queda en el formulario vacío (para crear otra), el comportamiento esperado post-creación cambia completamente. |
| AS-02 | El formulario **se resetea** tras un envío exitoso | Si no se resetea y el usuario pulsa crear de nuevo, se duplica la tarea anterior. |
| AS-03 | La descripción es **texto plano** (no markdown, no rich text) | Si hay soporte de markdown, hay que validar el renderizado y el almacenamiento. |
| AS-04 | Se permite **crear tareas duplicadas** (mismo título, misma fecha) | No hay lógica de deduplicación definida en el PRD. |
| AS-05 | La fecha límite se almacena en **UTC** y se muestra en el timezone local del usuario | Si no se define explícitamente, el mismo "2026-07-01" puede ser el 30 de junio para el servidor. |
| AS-06 | El campo de fecha es un **date-picker nativo del navegador** | Afecta la accesibilidad, el formato aceptado y la experiencia en móvil. |
| AS-07 | El nuevo task **aparece al top de la lista** o en su posición según el orden por defecto | Depende de US-11, cuyo criterio de ordenación está pendiente de definir. |

---

## 3. Escenarios faltantes

| # | Escenario | Descripción |
|---|-----------|-------------|
| SC-01 | **Crear tarea sin conexión / servidor caído** | No hay escenario de error de red. ¿Qué ve el usuario? ¿Se guarda en local? |
| SC-02 | **Crear tarea con Google Calendar conectado** | US-05 no menciona el side-effect de sync. El criterio de aceptación 4 ("aparece en la lista") ignora que también debería dispararse US-15. |
| SC-03 | **Sesión expirada mientras se rellena el formulario** | El usuario escribe una tarea larga, la sesión caduca, pulsa crear. ¿Pierde los datos? ¿Se redirige al login? |
| SC-04 | **Crear tarea desde el empty state (US-12)** | El CTA del estado vacío lleva a creación, pero no se verifica que el flujo funcione igual que acceder desde otro punto. |
| SC-05 | **Comportamiento del formulario tras error de servidor** | Si la API devuelve un 500, ¿el formulario conserva los datos introducidos o se limpia? |

---

## 4. Dependencias no mencionadas

```
US-05 → US-15   Crear tarea con fecha limite dispara sincronización Google Calendar
US-05 → US-11   La posición del nuevo task en la lista depende del criterio de ordenación (aún no definido)
US-05 → US-12   Crear la primera tarea debe hacer desaparecer el empty state
US-05 → US-06   El "aparece inmediatamente en la lista" asume un mecanismo de refresco específico
US-05 → US-04   El onboarding lleva al formulario de creación; el flujo debe ser consistente
```

---

## 5. Riesgos no mencionados

| # | Riesgo | Severidad |
|---|--------|-----------|
| R-01 | **Timezone en el due date** — ya identificado en el PRD §7 pero no trasladado a los criterios de aceptación de esta US. Si no se resuelve antes, la historia no se puede cerrar. | 🔴 Alta |
| R-02 | **Sincronización síncrona vs. asíncrona** — si la creación del evento en Google Calendar es síncrona, un timeout de la API de Google bloquea la creación de la tarea (contradice US-19). Debe quedar explícito en el criterio de aceptación. | 🔴 Alta |
| R-03 | **Sin límites de caracteres definidos** — riesgo de truncado silencioso en BD o de overflow en la UI. | 🟡 Media |
| R-04 | **Sin límite de tareas por usuario** — no hay tope definido. Con carga de la lista en <1s hasta 200 tareas (NFR §4), ¿qué ocurre con 201? ¿O con 10.000? | 🟡 Media |
| R-05 | **Accesibilidad del formulario** — no se menciona comportamiento con teclado, lectores de pantalla ni mensajes de error accesibles (`aria-*`). | 🟢 Baja (MVP) |

---

## Conclusión

El **bloqueo más crítico** antes de implementar US-05 es **R-01 + EC-08**: definir si `due_date` almacena solo fecha (`DATE`) o fecha+hora (`DATETIME`/`TIMESTAMPTZ`) y en qué timezone. Esta decisión afecta el esquema de BD, la UI, y toda la lógica de sync de US-15 a US-17. Sin eso resuelto, US-05 no puede darse por completa aunque el CRUD funcione.
