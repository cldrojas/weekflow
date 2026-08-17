# WeekFlow — Product Requirements Document
**Versión:** 2.0
**Fecha:** Agosto 2026
**Autor:** Daniel Rojas
**Estado:** En desarrollo activo

> **Nota de versionado:** Este PRD reemplaza la v0.1 (Expo/React Native + Claude API).
> El proyecto pivotó dos veces: **Flutter** fue descartado por specs de desarrollo
> insuficientes; **Expo** fue descartado en favor de **web vanilla (HTML/CSS/JS,
> sin build step)** para maximizar velocidad de iteración y prueba inmediata en
> browser. El proveedor de IA pasó de **Claude** a **Gemini** (`gemini-2.5-flash`),
> vía arquitectura `PlanGenerator` pluggable — agnóstica de proveedor por diseño.

---

## 1. Visión del Producto

**WeekFlow** es una micro-app móvil de planificación semanal orientada a solopreneurs y creadores independientes. Su propuesta central: convertir el caos del inbox mental de la semana en un plan diario accionable, generado por IA, estructurado bajo el marco SMART.

### Objetivo de negocio (SMART)

> **Específico:** Publicar WeekFlow en App Store y Google Play como app de pago único (precio ≤ $4.99 USD).  
> **Medible:** Alcanzar $5 USD recurrentes mensuales (mínimo 1 venta/mes) o recuperar la inversión de tiempo en ≤ 3 semanas de ventas.  
> **Alcanzable:** Stack conocido (Expo + React Native), superficie mínima de features, sin backend propio.  
> **Relevante:** Validar el modelo de publicación de micro-apps como generador de ingresos pasivos diversificados.  
> **Temporal:** App en producción antes del **7 de julio de 2026**.

---

## 2. Problema

Los creadores de apps y freelancers digitales tienen tareas e ideas que acumulan durante la semana (pagos pendientes, bugs, posts, llamadas), pero sin un sistema que las organice en acciones diarias concretas. Los gestores de tareas existentes son o demasiado complejos (Notion, Linear) o demasiado genéricos (reminders del sistema). Ninguno usa IA para distribuir objetivos semanales como un horario universitario.

---

## 3. Usuario Target

**Perfil primario:** Solopreneur o desarrollador indie, 25–38 años, que lanza micro-productos digitales y necesita avanzar en paralelo en múltiples proyectos cada semana.

**Jobs to be done:**
1. Capturar rápidamente ideas/tareas sin perder el contexto actual.
2. Tomar decisiones de priorización una vez por semana, no todos los días.
3. Saber exactamente qué hacer hoy, sin pensar.

---

## 4. Diagramas de Referencia

Los siguientes diagramas están disponibles como artefactos en el chat:

| Diagrama | Descripción |
|----------|-------------|
| **User Flow** | Flujo completo de los 3 modos de la app: Inbox, Planning, Today |
| **Modelo de Datos** | Entidades y relaciones en AsyncStorage |
| **Arquitectura** | Stack cliente + Anthropic API, sin servidor propio |
| **Roadmap** | Timeline de 4 semanas hasta lanzamiento en stores |

---

## 5. Features del MVP (v1.0)

### 5.1 Inbox Mode — "Anotador de semana"

**Propósito:** Captura rápida de cualquier cosa pendiente durante la semana.

| Campo | Detalle |
|-------|---------|
| Texto libre | Título corto del ítem |
| Tipo | `tarea` o `pago` |
| Timestamp | Automático |

**Reglas:**
- El inbox no tiene prioridades ni fechas. Es un dump puro.
- Los ítems persisten hasta que el usuario los use en Planning o los descarte.
- Sin categorías adicionales en v1.0.

**SMART aplicado:** Cada ítem del inbox NO necesita ser SMART. La transformación SMART ocurre en el paso de Planning.

---

### 5.2 Planning Mode — "Sesión semanal"

**Propósito:** Una vez a la semana (recomendado: domingo), el usuario elige sus 3 objetivos y la IA genera el plan diario.

#### Flujo:

1. El usuario ve su inbox acumulado.
2. Selecciona o escribe 3 objetivos para la semana siguiente.
3. La app valida que cada objetivo tenga estructura SMART mínima:
   - **Específico:** ¿Qué exactamente?
   - **Medible:** ¿Cómo sabrás que está hecho?
   - **Alcanzable:** ¿Cabe en una semana?
   - **Relevante:** ¿Por qué esta semana?
   - **Temporal:** Deadline implícito = viernes de la semana.
4. Si un objetivo es vago, la app sugiere una reescritura SMART antes de continuar.
5. El usuario confirma y la IA genera el plan.

#### Prompt de generación (Claude):

```
Eres un planificador experto. El usuario tiene 3 objetivos SMART para esta semana.
Genera una lista de tareas distribuidas de lunes a viernes, como un horario universitario:
- Máximo 3 tareas por día
- Cada tarea: título (≤10 palabras), descripción accionable (1 oración), tiempo estimado en minutos
- Distribuye la carga de forma balanceada
- Agrupa tareas relacionadas al mismo objetivo en días consecutivos para mantener el foco
- Responde SOLO en JSON con esta estructura:
{
  "week": [
    { "day": "Lunes", "tasks": [{ "title": "", "description": "", "minutes": 0, "objectiveId": "" }] },
    ...
  ]
}

Objetivos: {objectives}
Contexto del inbox: {inboxItems}
```

---

### 5.3 Today Mode — "Qué hago hoy"

**Propósito:** Vista diaria de las tareas asignadas para hoy.

**Features:**
- Lista de 1–3 tareas del día actual.
- Check para marcar como completada.
- Botón "Posponer" → mueve al siguiente día hábil disponible.
- Barra de progreso por objetivo (X/5 días completados).

**Streak widget:**
- Contador de días consecutivos con al menos 1 tarea completada.
- Visual simple (número + emoji de fuego).
- Objetivo: crear hábito de uso diario.

---

### 5.4 Pantalla de Progreso (tab)

- Vista resumen de la semana activa.
- % de completado por objetivo.
- Historial de las últimas 4 semanas (solo conteo, sin detalle).

---

## 6. Modelo de Datos (AsyncStorage)

Toda la persistencia es **local**, sin backend. AsyncStorage con claves JSON.

```
weekflow:inbox          → InboxItem[]
weekflow:plan:{weekId}  → WeeklyPlan
weekflow:streak         → StreakRecord[]
```

Ver **diagrama Modelo de Datos** en los artefactos del chat para el detalle de entidades.

---

## 7. Arquitectura Técnica

### Stack (actualizado v2.0)

| Capa | Tecnología | Razón |
|------|-----------|-------|
| Runtime | **HTML/CSS/JS vanilla** — un solo archivo, sin build step | Corre abriendo el archivo en cualquier browser. Iteración instantánea, cero setup. |
| Estado | Variables JS en memoria + `localStorage` | Sin dependencias externas. Suficiente para el volumen de datos de la app. |
| Persistencia | `localStorage` | Sin backend. Gratis. Sin latencia de red. |
| IA | **Arquitectura `PlanGenerator` pluggable** — proveedor activo: **Gemini** (`gemini-2.5-flash`, REST directo) | Agnóstica de proveedor por diseño. Cambiar a otro LLM = una clase nueva con el mismo contrato, sin tocar UI. |
| UI | CSS puro, tokens de diseño en `:root` | Sin framework de estilos. Paleta oscura + IBM Plex Mono / DM Sans. |

### Historial de stack (deprecado)

| Intento | Stack | Por qué se descartó |
|---------|-------|---------------------|
| v0.1 | Flutter + Dart | Specs de desarrollo insuficientes para arrancar con velocidad |
| v0.2 | Expo (React Native) + Claude API | Se priorizó velocidad de prueba en browser sobre multiplataforma nativa; validar el ciclo completo importaba más que publicar en stores de entrada |

### Arquitectura `PlanGenerator` (LLM-agnóstico)

```js
class PlanGenerator {
  async generate(objectives) { /* contrato */ }
}

class MockPlanGenerator extends PlanGenerator { ... }   // fallback sin API key
class GeminiPlanGenerator extends PlanGenerator { ... }  // activo

function getActiveGenerator() {
  const key = getGeminiApiKey();
  return key ? new GeminiPlanGenerator({ apiKey: key }) : new MockPlanGenerator();
}
```

Today y Planning consumen el generador activo sin saber qué proveedor hay detrás. Agregar OpenAI, Claude, o cualquier otro LLM es una clase nueva + una rama en `getActiveGenerator()`.

### Consideración de seguridad — API Key

La API key de Gemini se guarda en `localStorage` del navegador vía un sheet de configuración (⚙ en el header). Para v2.0 esto es aceptable dado que:
- Uso personal, no distribución pública.
- El costo por llamada es bajo (1 llamada/semana).
- Si el proyecto se distribuye a terceros, se evalúa un proxy serverless (Vercel Edge Function) para no exponer la key en cliente.

Ver **diagrama Arquitectura** en los artefactos del chat (nota: el diagrama original referencia Expo + Claude; refleja la v0.2, no el stack actual).

---

## 8. Diseño de UX

### Principios
- **Una acción visible por pantalla.** Nunca más de 3 tareas visibles a la vez.
- **Decisión semanal, no diaria.** El usuario solo piensa en prioridades una vez.
- **Friction zero en inbox.** Abrir app → escribir → cerrar. Sin categorías, sin etiquetas.

### Vistas (3 implementadas, sin tab bar formal — switch por header)
1. **Inbox** — captura rápida, tipo tarea/pago, swipe-to-delete.
2. **Planning** — selección de 3 objetivos, validador SMART heurístico, generación de plan.
3. **Today** — tareas del día activo, streak, progreso por objetivo, navegación Lun–Vie.
4. **Settings** (sheet, no vista propia) — configuración de API key de Gemini, indicador visual de estado (⚙ rojo = modo demo sin key).

---

## 9. Criterios de Aceptación del MVP

| Feature | Criterio |
|---------|----------|
| Inbox | Puedo agregar un ítem en < 5 segundos sin conectividad |
| Planning | La IA genera un plan completo (5 días × ≤3 tareas) en < 10 segundos |
| Planning SMART | Si escribo un objetivo vago, la app me ofrece mejorarlo antes de continuar |
| Today | Puedo marcar todas mis tareas del día y ver el streak actualizado |
| Persistencia | Al cerrar y reabrir la app, todos los datos siguen ahí |
| Offline | Inbox y Today funcionan sin internet. Solo Planning requiere conexión. |

---

## 10. Monetización

### v1.0 — Pago único
- Precio: **$2.99 USD** (App Store / Google Play).
- Sin suscripción. Sin in-app purchases en v1.0.
- Costo variable por usuario: ~$0.002 USD/semana en API (≈ 2000 tokens/llamada × $0.001/1K tokens Sonnet 4).
- Break-even operativo: cualquier venta es ganancia neta.

### v1.1 (opcional)
- In-App Purchase para "WeekFlow Pro": backup en iCloud/Google Drive + temas visuales. Precio: $1.99 USD.

### Proyección conservadora
- 1–3 ventas/mes = $3–9 USD recurrentes. Dentro del objetivo de ≤$5 USD recurrentes mensuales.
- ASO (App Store Optimization): keywords "weekly planner", "productivity", "AI scheduler".

---

## 11. Roadmap

Ver **diagrama Roadmap** en los artefactos del chat.

### Resumen de hitos

| Semana | Hito |
|--------|------|
| S1 (8–14 jun) | Setup + Inbox + Planning base |
| S2 (15–21 jun) | Claude integration + Today + Streak |
| S3 (22–28 jun) | Beta interna + bug fixes |
| S4 (29 jun–7 jul) | Assets ASO + submit stores |
| **7 jul** | **🚀 Lanzamiento público** |

---

## 12. Out of Scope (v1.0)

- Colaboración / compartir planes.
- Integración con calendarios externos.
- Notificaciones push (se puede agregar en v1.1 con Expo Notifications).
- Backend propio o autenticación de usuarios.
- Modo web.
- Múltiples idiomas (solo español en v1.0).

---

## 13. Riesgos

| Riesgo | Probabilidad | Mitigación |
|--------|-------------|------------|
| API key expuesta en cliente | Media | Proxy serverless en v1.1; monitoreo de uso en dashboard Anthropic |
| Rechazo en App Store (política IA) | Baja | App Review Guidelines §5.2 no aplica a planificadores personales |
| 0 ventas en el primer mes | Media | Pricing bajo ($2.99) + distribución en comunidades indie hackers / Product Hunt |
| Scope creep | Alta | Este PRD es el contrato. Cualquier feature nueva → v1.1 |

---

## Apéndice A — Validador SMART (implementación real: heurística local, no IA)

A diferencia del diseño original (llamada a LLM por cada objetivo), la implementación v2.0 usa **reglas locales en JS**, sin costo ni latencia de red — el LLM se reserva para la generación del plan, que es donde aporta valor real.

Checks aplicados: longitud mínima, presencia de verbo de acción inicial (lista cerrada de verbos como "lanzar", "publicar", "terminar"...), longitud máxima (objetivo no debe ser un párrafo), y el criterio temporal es implícito (deadline = viernes de la semana, regla de negocio fija).

```js
function evaluateSmart(text) {
  // specific: longitud >= 12 chars y más de 1-2 palabras
  // actionVerb: empieza con verbo de acción reconocido
  // achievableLength: <= 80 chars
  // → isSmartEnough = specific && actionVerb && achievableLength
}
```

El prompt original diseñado (LLM-based) queda documentado por si se retoma en una versión futura donde valga la pena el costo adicional:

```
Evalúa si este objetivo semanal cumple el marco SMART:
"{objetivo}"

Responde en JSON:
{
  "isSmartEnough": boolean,
  "missing": ["específico" | "medible" | "alcanzable" | "relevante" | "temporal"],
  "suggestion": "versión mejorada del objetivo si isSmartEnough es false, sino null"
}
```

---

## Apéndice B — Prompt de generación de plan (Gemini, implementación real)

```
Eres un planificador experto en productividad semanal. El usuario definió 3
objetivos SMART para esta semana (lunes a viernes).

Objetivos:
{objectivesList}

Genera una lista de tareas distribuidas de lunes a viernes, como un horario
universitario:
- Máximo 3 tareas por día, mínimo 1
- Cada tarea debe pertenecer a exactamente uno de los 3 objetivos (índice 0, 1 o 2)
- Agrupa tareas del mismo objetivo en días consecutivos para mantener el foco
- Título: máximo 10 palabras, español, orientado a acción
- Descripción: una oración clara de qué hacer específicamente
- Tiempo estimado en minutos: realista (15-120)
- Todos los objetivos deben tener al menos 1 tarea en la semana
```

Enviado con `responseMimeType: application/json` + `responseSchema` (JSON Schema estricto) — sin parseo frágil de texto libre. Modelo: `gemini-2.5-flash`, endpoint REST directo (`generativelanguage.googleapis.com/v1beta`), sin SDK.

---

*WeekFlow es la primera app de la línea de micro-productos. El objetivo no es viral growth — es aprender el ciclo completo de publicación y monetización en ≤ 4 semanas.*
