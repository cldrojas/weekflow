# PRD-001: WeekFlow MVP — Setup Inicial

> **Estado**: Borrador  
> **Versión**: 0.1  
> **Fecha**: 2026-06-17  
> **Autor**: SDD Orchestrator  
> **Tags**: `mvp`, `expo`, `mobile`, `weekly-planner`, `ai`

---

## 1. Executive Summary

| Aspecto | Detalle |
|---------|---------|
| **Producto** | WeekFlow — organizador semanal simple con asistencia de IA |
| **Propósito** | Ayudar al usuario a capturar tareas rápido, planificarlas con IA, y ver solo lo que toca hoy |
| **Frase única** | "Un organizador semanal donde anotas todo de forma rápida, una IA te ayuda a planificarlo, y cada día ves solo tu lista de hoy" |
| **Público objetivo** | Profesionales ocupados, estudiantes, cualquier persona que quiera organizar su semana sin la complejidad de herramientas como Notion o Todoist |
| **Modelo de negocio** | Pago único de **$2.99 USD** (paid app o IAP) |
| **Plataforma inicial** | iOS + Android vía Expo (React Native) |
| **Stack técnico** | Expo · NativeWind · Zustand · AsyncStorage · Anthropic API |
| **Sin backend propio** | Todo almacenado localmente en el dispositivo |

### 1.1 Objetivos del MVP

1. **Scaffolding base**: Proyecto Expo con NativeWind y navegación de 3 tabs funcional.
2. **Inbox funcional**: Captura rápida, lista plana, edición y eliminación de tareas.
3. **Planificación con IA**: Integración con Anthropic API para generar horarios semanales.
4. **Vista Today**: Filtrado por día actual con check de completado.
5. **Persistencia local**: Todo guardado en AsyncStorage, sin backend.

### 1.2 No-objetivos (fuera de alcance del MVP)

- Sincronización entre dispositivos o cloud
- Autenticación o cuentas de usuario
- Versión web o desktop
- Notificaciones push
- Integraciones con calendarios externos (Google Calendar, etc.)
- Drag & drop avanzado
- Modo offline (la app ya es offline-first, pero la IA requiere conexión)

---

## 2. Product Overview

### 2.1 Problem Statement

Las herramientas de organización personal existentes sufren de tres problemas principales:

1. **Complejidad excesiva**: Notion, Todoist, ClickUp ofrecen cientos de features que abruman al usuario casual.
2. **Fricción en la captura**: La mayoría requiere categorizar/etiquetar desde el momento de crear una tarea.
3. **Ruido diario**: Las vistas tradicionales muestran todo el backlog, no solo lo que importa hoy.

### 2.2 Solution

WeekFlow resuelve esto con tres vistas inspiradas en la metodología GTD (Getting Things Done) pero simplificadas al máximo:

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   INBOX     │ ──> │  PLANNING   │ ──> │    TODAY    │
│             │     │             │     │             │
│ Captura     │     │ IA organiza │     │ Solo lo de  │
│ rápida, sin │     │ en horario  │     │ hoy, sin    │
│ organizar   │     │ semanal     │     │ ruido       │
└─────────────┘     └─────────────┘     └─────────────┘
```

### 2.3 User Flow Principal

```
1. Usuario abre la app → ve TODAY (lo que toca hoy)
2. Si tiene una idea → va a INBOX y la escribe (2 segundos)
3. Al final de la semana → va a PLANNING y la IA organiza todo
4. Cada día → TODAY muestra solo lo planificado para hoy
5. Marca tareas como completadas → se desvanecen
```

### 2.4 Archetypes de Usuario

| Archetype | Comportamiento | Dolor principal |
|-----------|---------------|-----------------|
| **El Ocupado** | Profesional con mil cosas en la cabeza | No tiene tiempo para organizar tareas |
| **El Creativo** | Ideas constantes en momentos random | Necesita captura ultra-rápida |
| **El Simplificador** | Quiere organización pero odia la complejidad | Las apps existentes son demasiado complejas |
| **El Planificador Casual** | Planea su semana los domingos | Quiere que la IA haga el trabajo pesado |

---

> **Próxima sección → [3. Technical Architecture](docs/requirements/PRD-001-weekflow-mvp.md#3-technical-architecture)**

---

## 3. Technical Architecture

### 3.1 Stack Tecnológico

| Capa | Tecnología | Versión (target) | Propósito |
|------|-----------|-------------------|-----------|
| Framework | Expo (SDK 52+) | ^52 | Entorno de desarrollo React Native |
| Lenguaje | TypeScript | ^5.3 | Tipado estático |
| UI / Styling | NativeWind | ^4 | Utility-first CSS para React Native (Tailwind) |
| Navegación | Expo Router | ^4 | File-based routing con bottom tabs |
| Estado global | Zustand | ^5 | Store liviano sin boilerplate |
| Persistencia | AsyncStorage | ^2 | Almacenamiento local persistente |
| IA | Anthropic API (Claude) | — | Generación de horarios semanales |
| Testing | Jest + RNTL | Jest ^29 / RNTL ^12 | Pruebas unitarias y de componentes |
| Linting | ESLint + Prettier | ESLint ^9 / Prettier ^3 | Calidad de código consistente |

### 3.2 Diagrama de Arquitectura (Contexto)

```
┌─────────────────────────────────────────────────────┐
│                    WeekFlow App                      │
│                                                     │
│  ┌──────────────────────────────────────────────┐   │
│  │              Expo Router (3 Tabs)             │   │
│  │  ┌─────────┐  ┌──────────┐  ┌────────────┐   │   │
│  │  │  Inbox   │  │ Planning │  │   Today    │   │   │
│  │  │  Tab     │  │  Tab     │  │   Tab      │   │   │
│  │  └────┬────┘  └────┬─────┘  └─────┬──────┘   │   │
│  └───────┼─────────────┼──────────────┼──────────┘   │
│          │             │              │               │
│  ┌───────┴─────────────┴──────────────┴──────────┐   │
│  │            Zustand Store (global)              │   │
│  │  ┌─────────┐  ┌──────────┐  ┌──────────────┐  │   │
│  │  │  inbox  │  │   plan   │  │  todayState   │  │   │
│  │  │ {tasks} │  │ {weekly} │  │ {completed}   │  │   │
│  │  └────┬────┘  └────┬─────┘  └──────┬───────┘  │   │
│  └───────┼─────────────┼───────────────┼──────────┘   │
│          │             │               │               │
│  ┌───────┴─────────────┴───────────────┴──────────┐   │
│  │         Zustand Persist Middleware               │   │
│  │         → AsyncStorage (local device)            │   │
│  └─────────────────────────────────────────────────┘   │
│                                                     │
│  ┌─────────────────────────────────────────────────┐   │
│  │          Anthropic API Client                    │   │
│  │  ┌─────────────┐  ┌────────────────────────┐    │   │
│  │  │  Prompt      │  │  Response Parser       │    │   │
│  │  │  Builder     │  │  (structured output)   │    │   │
│  │  └─────────────┘  └────────────────────────┘    │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### 3.3 Estructura de Directorios (Propuesta)

```
weekflow/
├── app/                        # Expo Router (file-based)
│   ├── _layout.tsx             # Root layout (tabs)
│   ├── (tabs)/
│   │   ├── _layout.tsx         # Tab bar configuration
│   │   ├── inbox.tsx           # Inbox screen
│   │   ├── planning.tsx        # Planning screen
│   │   └── today.tsx           # Today screen
│   └── onboarding.tsx          # Onboarding screen (modal)
├── components/                 # Componentes reutilizables
│   ├── inbox/
│   │   ├── TaskInput.tsx
│   │   └── TaskList.tsx
│   ├── planning/
│   │   ├── DayPlan.tsx
│   │   ├── WeekView.tsx
│   │   └── GenerateButton.tsx
│   ├── today/
│   │   ├── TodayTasks.tsx
│   │   └── TaskCard.tsx
│   └── shared/
│       ├── EmptyState.tsx
│       └── LoadingSpinner.tsx
├── stores/                     # Zustand stores
│   ├── inboxStore.ts
│   ├── planningStore.ts
│   └── todayStore.ts
├── lib/                        # Lógica de negocio
│   ├── storage.ts              # AsyncStorage helpers
│   ├── anthropic.ts            # API client
│   ├── promptBuilder.ts        # Prompt construction
│   └── planParser.ts           # Parse AI response
├── types/                      # TypeScript types
│   └── index.ts
├── constants/                  # Constantes
│   └── index.ts
├── docs/                       # Documentación
│   └── requirements/
│       └── PRD-001-weekflow-mvp.md
└── __tests__/                  # Tests
    ├── stores/
    ├── components/
    └── lib/
```

### 3.4 Modelo de Datos

```typescript
// === Tipos principales ===

interface Task {
  id: string;                    // uuid
  text: string;                  // Descripción
  createdAt: string;             // ISO date
  estimatedDuration?: number;    // Minutos estimados
  priority?: 'low' | 'medium' | 'high';
  status: 'inbox' | 'scheduled' | 'completed' | 'carried-over';
}

interface ScheduledTask extends Task {
  status: 'scheduled';
  scheduledDay: string;          // '2026-06-17'
  scheduledStart?: string;       // '14:00'
  scheduledEnd?: string;         // '15:00'
}

interface WeeklyPlan {
  weekStart: string;             // ISO date del lunes
  days: DayPlan[];
  generatedAt: string;           // Timestamp
  promptUsed: string;            // Para debug
}

interface DayPlan {
  date: string;                  // '2026-06-17'
  tasks: ScheduledTask[];
}

// === Stores ===

interface InboxStore {
  tasks: Task[];
  addTask: (text: string, opts?: { duration?: number; priority?: string }) => void;
  updateTask: (id: string, updates: Partial<Task>) => void;
  removeTask: (id: string) => void;
}

interface PlanningStore {
  weeklyPlan: WeeklyPlan | null;
  isLoading: boolean;
  error: string | null;
  generatePlan: (tasks: Task[], constraints: Constraints) => Promise<void>;
  moveTask: (taskId: string, fromDay: string, toDay: string) => void;
  updateTaskInPlan: (taskId: string, updates: Partial<ScheduledTask>) => void;
}

interface Constraints {
  fixedSchedule: { day: string; start: string; end: string; label: string }[];
  maxTasksPerDay?: number;
}
```

### 3.5 Flujo de Datos — Planificación con IA

```
INBOX (tasks)                     ANTHROPIC API
     │                                │
     │ tasks + constraints            │
     ▼                                │
┌──────────┐                          │
│  Prompt  │── prompt estructurado ──>│
│  Builder │                          │
└──────────┘                          │
                                      │
     ┌────────────────────────────────┘
     │ structured JSON response
     ▼
┌──────────┐    ┌──────────────┐    ┌────────────┐
│  Plan    │<──│  Response    │<──│  Plan       │
│  Parser  │    │  Validator   │    │  Store     │
└──────────┘    └──────────────┘    └────────────┘
     │
     │ weeklyPlan
     ▼
┌──────────┐
│  Weekly  │──> TODAY filtra por día actual
│  Plan    │──> Planning UI muestra semana
└──────────┘
```

### 3.6 Decisiones Técnicas (ADR)

| ID | Decisión | Alternativas | Razón |
|----|---------|-------------|-------|
| ADR-001 | Expo Router en vez de React Navigation standalone | React Navigation CLI | Expo Router es file-based, tiene mejor DX con tabs, y es el estándar actual de Expo |
| ADR-002 | Zustand en vez de Redux Toolkit | Redux Toolkit, Jotai, Context | Zustand es mucho más liviano (~1KB), cero boilerplate, y con `persist` middleware es trivial con AsyncStorage |
| ADR-003 | AsyncStorage en vez de SQLite | SQLite (expo-sqlite), WatermelonDB | AsyncStorage es key-value simple, suficiente para el MVP; SQLite añade complejidad innecesaria |
| ADR-004 | NativeWind en vez de StyleSheet | StyleSheet, Restyle, Tamagui | NativeWind permite escribir Tailwind directo en RN, consistente con diseño web, y acelera el desarrollo |
| ADR-005 | IA desde el dispositivo (no backend propio) | Backend proxy con API key | Sin backend propio = sin servidor que mantener, sin costos operativos, privacidad total |

---

> **Próxima sección → [4. Feature Specifications](#4-feature-specifications)**

---

## 4. Feature Specifications

### 4.1 Inbox — Captura Rápida

#### Descripción
Pantalla principal de captura. El usuario escribe una tarea/idea y aparece en una lista plana. Sin categorizar, sin organizar, sin fricción.

#### UI / UX
```
┌─────────────────────────────┐
│  Inbox             (3) tareas│
├─────────────────────────────┤
│ ┌─────────────────────────┐ │
│ │ ✏️ Escribe una tarea... │ │
│ │ [➕ duración] [🏷️ prio] │ │
│ └─────────────────────────┘ │
│                             │
│ 🔘 Tarea de ejemplo           │
│    📅 30min • 🔴 alta        │
│                             │
│ 🔘 Otra idea                 │
│    📅 15min                  │
│                             │
│ 🔘 Pendiente                 │
│    Sin estimar • ⚪ sin prio │
│                             │
│ [📋 Enviar a Planning →]    │
└─────────────────────────────┘
```

#### Especificaciones

| ID | Requisito | Prioridad | Esfuerzo |
|----|----------|-----------|----------|
| INBOX-01 | Input de texto donde escribir la tarea y agregar con Enter o botón | P0 | S |
| INBOX-02 | Campo opcional de duración estimada (picker: 5/15/30/45/60/90/120 min) | P1 | S |
| INBOX-03 | Campo opcional de prioridad (baja/media/alta) | P1 | S |
| INBOX-04 | La lista muestra: checkbox, texto de la tarea, duración badge, prioridad badge | P0 | M |
| INBOX-05 | Tap en tarea → editar texto (modal inline) | P1 | M |
| INBOX-06 | Swipe o tap prolongado → eliminar (con confirmación) | P1 | S |
| INBOX-07 | Orden: más recientes primero (por createdAt) | P0 | XS |
| INBOX-08 | Estado vacío: "Tu bandeja está vacía. Escribe tu primera tarea arriba." | P1 | XS |
| INBOX-09 | Botón "Enviar a Planning" que navega al tab Planning | P0 | XS |
| INBOX-10 | Las tareas se guardan automáticamente al escribir (AsyncStorage) | P0 | S |

#### Criterios de Aceptación (BDD)

```gherkin
Feature: Inbox - Captura Rápida
  As a: usuario ocupado
  Want: anotar una tarea en segundos sin organizarla
  So that: no pierdo la idea

  Scenario: Agregar tarea básica
    Given que la app está abierta en la vista Inbox
    When escribo "Comprar leche" en el input
    And presiono Enter
    Then la tarea "Comprar leche" aparece en la lista
    And el input queda vacío y con foco

  Scenario: Agregar tarea con duración y prioridad
    Given que la app está abierta en la vista Inbox
    When escribo "Preparar presentación"
    And selecciono duración "60 min"
    And selecciono prioridad "alta"
    And presiono Enter
    Then la tarea aparece con badge "60min" y badge "🔴 alta"

  Scenario: Editar tarea existente
    Given que hay una tarea "Comprar leche" en la lista
    When toco la tarea
    And cambio el texto a "Comprar leche y huevos"
    Then la tarea se actualiza a "Comprar leche y huevos"

  Scenario: Eliminar tarea
    Given que hay una tarea "Comprar leche" en la lista
    When deslizo la tarea a la izquierda
    Then aparece confirmación "¿Eliminar tarea?"
    When confirmo
    Then la tarea "Comprar leche" desaparece de la lista
```

---

### 4.2 Planning — Planificación con IA

#### Descripción
Vista donde el usuario ve su semana organizada por la IA. Las tareas del inbox se distribuyen en los días de la semana según restricciones y duración estimada.

#### UI / UX
```
┌─────────────────────────────┐
│ Planning      Semana del 16 │
├─────────────────────────────┤
│                             │
│ [✨ Generar plan semanal]    │
│                             │
│ ─── Lunes 16 ───             │
│   ☐ Preparar presentación    │
│     10:00 - 11:00           │
│   ☐ Comprar leche            │
│     15:00 - 15:30           │
│                             │
│ ─── Martes 17 ───            │
│   ☐ Llamar al cliente        │
│     09:00 - 10:00           │
│                             │
│ ─── Miércoles 18 ───         │
│   (sin tareas)              │
│                             │
│ ⚙️ Restricciones             │
│   🍽️ Restaurante: sáb 20:00  │
│   🥁 Banda de guerra: dom    │
└─────────────────────────────┘
```

#### Especificaciones

| ID | Requisito | Prioridad | Esfuerzo |
|----|----------|-----------|----------|
| PLAN-01 | Botón "Generar plan" que dispara la llamada a Anthropic API | P0 | M |
| PLAN-02 | Estado de carga (spinner + "La IA está organizando tu semana...") | P0 | XS |
| PLAN-03 | Vista del plan generado organizada por días (lunes a domingo) | P0 | M |
| PLAN-04 | Edición manual: mover tareas entre días (botones flecha o picker de día) | P1 | M |
| PLAN-05 | Edición manual: ajustar hora de inicio/fin de una tarea | P1 | M |
| PLAN-06 | Input de restricciones fijas (horarios bloqueados, eventos fijos) | P1 | M |
| PLAN-07 | Manejo de error sin conexión: mensaje claro + botón reintentar | P0 | S |
| PLAN-08 | Manejo de respuesta inválida de la IA: reintento automático (1 vez) | P0 | S |
| PLAN-09 | Si no hay tareas en inbox: "Agrega tareas en Inbox primero" | P1 | XS |
| PLAN-10 | Persistencia del plan generado (AsyncStorage) | P0 | S |

#### Criterios de Aceptación (BDD)

```gherkin
Feature: Planning - Planificación con IA
  As a: usuario con tareas en el inbox
  Want: que la IA organice mi semana automáticamente
  So that: no pierdo tiempo planificando manualmente

  Scenario: Generar plan exitosamente
    Given que hay 5 tareas en el inbox con duraciones estimadas
    When toco "Generar plan semanal"
    Then veo un spinner "La IA está organizando tu semana..."
    When la IA responde exitosamente
    Then veo la semana organizada con tareas distribuidas en días
    And cada tarea muestra su horario asignado

  Scenario: Sin conexión a internet
    Given que no hay conexión a internet
    When toco "Generar plan semanal"
    Then veo un mensaje "Sin conexión - revisa tu internet"
    And veo un botón "Reintentar"

  Scenario: Respuesta inválida de la IA
    Given que la IA responde con un formato no esperado
    When se recibe la respuesta
    Then la app reintenta automáticamente la petición (1 vez)
    And si falla de nuevo, muestra "Error al generar plan. Intenta de nuevo."

  Scenario: Mover tarea entre días manualmente
    Given que hay un plan generado con "Comprar leche" el Lunes
    When toco "Comprar leche" y selecciono "Mover a Martes"
    Then "Comprar leche" aparece en la sección de Martes
    And desaparece de la sección de Lunes
```

---

### 4.3 Today — Vista del Día Actual

#### Descripción
La pantalla más importante del día a día. Muestra solo las tareas del plan que corresponden al día de hoy, ordenadas por hora. Sin ruido del resto de la semana.

#### UI / UX
```
┌─────────────────────────────┐
│ Today           Mié 17 Jun   │
├─────────────────────────────┤
│                             │
│ Progreso: 2/5 tareas ☑️     │
│ ████░░░░░░░░ 40%           │
│                             │
│ ─── Mañana ───               │
│   ☑️ Llamar al cliente       │
│     09:00 - 10:00 ✅         │
│                             │
│ ─── Tarde ───                │
│   ☐ Preparar presentación    │
│     14:00 - 15:00           │
│   ☐ Comprar leche            │
│     17:00 - 17:30           │
│                             │
│ ☀️ Buen trabajo!             │
└─────────────────────────────┘
```

#### Especificaciones

| ID | Requisito | Prioridad | Esfuerzo |
|----|----------|-----------|----------|
| TODAY-01 | Filtra las tareas del plan semanal que corresponden a la fecha actual | P0 | S |
| TODAY-02 | Muestra la fecha actual en el header | P0 | XS |
| TODAY-03 | Checkbox para marcar tarea como completada | P0 | S |
| TODAY-04 | Barra de progreso numérica (ej: "3/5 completadas") | P1 | S |
| TODAY-05 | Tareas completadas se muestran tachadas o atenuadas | P1 | XS |
| TODAY-06 | Agrupar tareas por bloque horario (mañana/tarde/noche) | P1 | S |
| TODAY-07 | Lógica de avance de día: lo no completado → se queda en la vista (no carry-over automático) | P1 | M |
| TODAY-08 | Si no hay plan generado: "Ve a Planning y genera tu semana primero" | P0 | XS |
| TODAY-09 | Si no hay tareas para hoy: "Nada programado para hoy ☀️" | P0 | XS |
| TODAY-10 | Las tareas de hoy se resaltan visualmente (diferente de las de inbox) | P2 | XS |

#### Criterios de Aceptación (BDD)

```gherkin
Feature: Today - Vista del Día Actual
  As a: usuario con un plan semanal generado
  Want: ver solo las tareas de hoy
  So that: me concentro en lo que importa ahora

  Scenario: Mostrar tareas del día
    Given que hay un plan semanal generado
    And hoy es Miércoles 17 de Junio
    When abro la vista Today
    Then veo solo las tareas asignadas al Miércoles 17

  Scenario: Marcar tarea como completada
    Given que hay una tarea "Llamar al cliente" en la vista Today
    When toco el checkbox de "Llamar al cliente"
    Then la tarea aparece tachada
    And el progreso se actualiza a "1/5 completadas"

  Scenario: Sin plan generado
    Given que no hay un plan semanal
    When abro la vista Today
    Then veo el mensaje "Ve a Planning y genera tu semana primero"
    And veo un botón "Ir a Planning"

  Scenario: Día sin tareas
    Given que hay un plan semanal
    And no hay tareas asignadas para hoy
    When abro la vista Today
    Then veo "Nada programado para hoy ☀️"

  Scenario: Avance de día
    Given que ayer tenía 3 tareas y completé 1
    When abre la app hoy
    Then las 2 tareas no completadas aparecen en la vista de hoy
    And NO se marcan automáticamente como carry-over
    And la barra de progreso empieza en 0/3
```

---

> **Próxima sección → [5. Setup & Scaffolding](#5-setup--scaffolding)**

---

## 5. Setup & Scaffolding

### 5.1 Fases del Setup

| Fase | Descripción | Comandos / Pasos clave |
|------|------------|----------------------|
| **5.1.1** Crear proyecto Expo | `npx create-expo-app@latest weekflow --template blank-typescript` | SDK 52+, TypeScript |
| **5.1.2** Configurar NativeWind | `npx nativewind@latest init` + ajustar `metro.config.js` y `babel.config.js` | NativeWind v4 requiere `babel-plugin-nativewind` + `tailwindcss` |
| **5.1.3** Configurar Expo Router | `npx expo install expo-router` + `expo-linking` + `expo-constants` | File-based routing, eliminar `App.tsx` |
| **5.1.4** Estructura de tabs | Crear `app/(tabs)/_layout.tsx` con `Tabs` navigator | 3 tabs: Inbox / Planning / Today |
| **5.1.5** Configurar ESLint + Prettier | `npx expo lint` + `.prettierrc` | Consistencia de código |
| **5.1.6** Configurar Jest + RNTL | `npx expo install jest-expo @testing-library/react-native` | Test runner + testing library |
| **5.1.7** Configurar Zustand + AsyncStorage | `npm install zustand @react-native-async-storage/async-storage` | Store + persistencia |

### 5.2 Checklist Detallado: Setup Inicial

```
[ ] 5.1.1 Crear proyecto Expo con template TypeScript
[ ] 5.1.2 Configurar NativeWind (tailwind.config.js, babel plugin, postcss)
[ ] 5.1.3 Configurar Expo Router (app/ directory, _layout.tsx root)
[ ] 5.1.4 Crear navegación de 3 tabs (Inbox / Planning / Today)
[ ] 5.1.5 Configurar ESLint y Prettier
[ ] 5.1.6 Configurar Jest + React Native Testing Library
[ ] 5.1.7 Instalar Zustand y AsyncStorage
[ ] 5.1.8 Verificar que la app corre en expo go (iOS + Android)
[ ] 5.1.9 Crear stores vacíos (inbox, planning, today)
[ ] 5.1.10 Verificar persistencia (guardar/cargar ciclo)
[ ] 5.1.11 Crear types/index.ts con modelos de datos
[ ] 5.1.12 Configurar carpetas: components/, lib/, stores/, types/, constants/
```

### 5.3 SDD Workflow para el Setup

El setup inicial se manejará como un **cambio SDD** completo:

```
/sdd-new setup-inicial
├── sdd-explore: Investigar versiones compatibles (Expo SDK, NativeWind v4, Expo Router v4)
├── sdd-propose: Proponer plan de scaffolding
├── sdd-spec: Especificar cada paso del setup con criterios de aceptación
├── sdd-design: Diseñar la estructura de directorios y configuración
├── sdd-tasks: Desglosar en tareas atómicas (checklist arriba)
├── sdd-apply: Ejecutar cada tarea (sin código de features, solo infraestructura)
├── sdd-verify: Validar que cada tarea se completó correctamente
└── sdd-archive: Cerrar el cambio
```

---

## 6. Testing Strategy (TDD + BDD)

### 6.1 Enfoque General

Combinamos **TDD** (Test-Driven Development) para la lógica de negocio y stores, con **BDD** (Behavior-Driven Development) para las features desde la perspectiva del usuario.

### 6.2 Pirámide de Testing

```
        ╱╲
       ╱  ╲          E2E / Manual
      ╱    ╲         (dispositivo real)
     ╱──────╲
    ╱        ╲       Integration Tests
   ╱          ╲      (componentes + stores)
  ╱────────────╲
 ╱              ╲    Unit Tests
╱                ╲   (stores, lib, utils, types)
──────────────────
```

### 6.3 Unit Tests (Jest)

| Área | Qué probar | Framework |
|------|-----------|-----------|
| **Stores** | Cada acción del store Zustand: addTask, removeTask, generatePlan, toggleComplete | Jest |
| **lib/promptBuilder** | Construcción correcta del prompt para Anthropic | Jest |
| **lib/planParser** | Parseo de respuesta JSON de la IA, manejo de errores | Jest |
| **lib/storage** | Lectura/escritura de AsyncStorage, migración de datos | Jest |
| **types** | Validación de tipos, guards | Jest |

### 6.4 Integration Tests (Componentes)

| Área | Qué probar | Framework |
|------|-----------|-----------|
| **TaskInput** | Renderizado, submit, validación de campos | RNTL |
| **TaskList** | Renderizado de items, empty state, interacciones | RNTL |
| **DayPlan** | Renderizado con/sin tareas, mover tarea | RNTL |
| **GenerateButton** | Estados: idle, loading, error | RNTL |
| **TodayTasks** | Filtrado por fecha, completado, progreso | RNTL |

### 6.5 BDD Scenarios

Los escenarios Gherkin definidos en la sección 4 sirven como **criterios de aceptación** y se traducen a tests de integración:

```typescript
// Ejemplo de test BDD para Inbox
describe('Inbox - Captura Rápida', () => {
  it('agrega tarea básica y aparece en la lista', async () => {
    render(<InboxScreen />);
    
    const input = screen.getByPlaceholder('Escribe una tarea...');
    fireEvent.changeText(input, 'Comprar leche');
    fireEvent(input, 'submitEditing');
    
    expect(screen.getByText('Comprar leche')).toBeTruthy();
    expect(input.props.value).toBe('');
  });
});
```

### 6.6 E2E Testing (Fase de Pulido)

Para el MVP, el testing E2E se hará **manualmente en dispositivo real**:

| Plataforma | Checklist |
|-----------|-----------|
| **iOS** | iPhone 14/15/16, iPad (si aplica), iOS 17/18 |
| **Android** | Pixel 7/8, Samsung S23/S24, Android 14/15 |

Checklist manual:
1. Abrir app → ver onboarding
2. Completar onboarding → ver Inbox vacío
3. Agregar 5 tareas con diferentes duraciones/prioridades
4. Editar tarea
5. Eliminar tarea
6. Ir a Planning → generar plan (con conexión)
7. Verificar plan generado correctamente
8. Mover tarea manualmente entre días
9. Ir a Today → ver tareas de hoy
10. Marcar tareas como completadas
11. Cerrar y reabrir app → verificar persistencia
12. Modo avión → verificar manejo de error en Planning

### 6.7 Coverage Target (MVP)

| Capa | Coverage mínimo |
|------|----------------|
| Stores (Zustand) | 90%+ |
| lib/ | 90%+ |
| Componentes críticos | 80%+ |
| Screens | 70%+ |
| **Global** | **80%+** |

---

> **Próxima sección → [7. Deployment Strategy](#7-deployment-strategy)**

---

## 7. Deployment Strategy

### 7.1 Canales de Distribución

| Canal | Tipo | Costo | Notas |
|-------|------|-------|-------|
| **Apple App Store** | Paid app ($2.99) | $99/año (cuenta dev) | Publicación manual vía App Store Connect |
| **Google Play Store** | Paid app ($2.99) | $25 única (cuenta dev) | Publicación manual vía Play Console |
| **Expo Go** | Development only | Gratis | Solo para testing en desarrollo |

### 7.2 Estrategia de Precio

| Aspecto | Decisión |
|---------|----------|
| Modelo | **Pago único** de $2.99 USD |
| Tipo | Paid app (no IAP) en ambos stores |
| Justificación | Simple para el usuario, sin suscripciones, sin backend que mantener |
| Comparativa | Más barato que Todoist Premium ($4/mes), comparable a apps utilitarias |
| Trial | Demo gratuita no disponible en MVP (futuro: versión Lite gratuita con anuncios) |

### 7.3 Proceso de Deploy

```
Fase 1: Preparación
├── Generar ícono y splash screen (assets)
├── Configurar app.json con nombre, versión, bundle identifiers
├── Escribir política de privacidad
└── Capturas de pantalla (6.7" + 6.1" iPhone, 6.7" Android)

Fase 2: App Store (iOS)
├── Crear listing en App Store Connect
├── Subir build con EAS Build (npx eas build --platform ios)
├── Completar información de la app (descripción, keywords, category)
├── Responder revisión de Apple (generalmente 24-48h)
└── Publicar

Fase 3: Google Play (Android)
├── Crear listing en Play Console
├── Subir AAB con EAS Build (npx eas build --platform android)
├── Completar ficha de store (descripción, capturas, categoría)
├── Revisión automática (~2h)
└── Publicar

Fase 4: Post-lanzamiento
├── Monitorear reseñas
├── Planificar v1.1 con feedback
└── Iterar
```

### 7.4 Política de Privacidad

Dado que la app utiliza la **API de Anthropic** (los datos del usuario salen del dispositivo hacia Anthropic), se requiere una política de privacidad que explique:

1. **Qué datos se recopilan**: Texto de las tareas, duración estimada, prioridad
2. **Cómo se usan**: Generar horarios semanales vía Anthropic API
3. **Dónde se almacenan**: Localmente en el dispositivo (AsyncStorage). No hay servidor propio
4. **API de terceros**: Anthropic (Claude) — los datos se envían para procesar el plan
5. **Retención**: No almacenamos datos en servidores. Anthropic retiene datos según su política
6. **Derechos del usuario**: Solicitar eliminación contactando al desarrollador

> La política de privacidad se alojará en GitHub Pages (repo público) y se enlazará desde ambos stores.

### 7.5 Assets Necesarios para Publicación

| Asset | Formato | Tamaño | Cantidad |
|-------|---------|--------|----------|
| App Icon | PNG | 1024×1024 | 1 (iOS/Android) |
| Splash / Adaptive Icon | PNG | 1024×1024 | 1 Android |
| Screenshots iPhone 6.7" | PNG | 1290×2796 | 3-5 |
| Screenshots iPhone 6.5" | PNG | 1242×2688 | 3-5 |
| Screenshots Android | PNG | 1080×1920 | 3-5 |
| Feature Graphic (Play) | PNG | 1024×500 | 1 |
| Descripción corta | Texto | 80 chars | 1 |
| Descripción larga | Texto | 4000 chars | 1 |
| Política de privacidad | HTML/MD | — | 1 |

---

## 8. Milestones & Timeline

### 8.1 Roadmap MVP

```
Semana 1: Setup & Fundación
├── Día 1-2: Crear proyecto Expo + NativeWind + Router
├── Día 3: Stores + persistencia + types
├── Día 4: Tests setup + estructura de componentes
└── Día 5: Verificar setup + PRD finalizado

Semana 2: Inbox
├── Día 1-2: TaskInput + TaskList component (TDD)
├── Día 3: Editar/eliminar tareas
├── Día 4: Persistencia + empty states
└── Día 5: Tests + integración

Semana 3: Planning (IA)
├── Día 1-2: Anthropic API client + prompt builder
├── Día 2-3: Plan parser + error handling
├── Día 3-4: Vista del plan día por día
├── Día 4: Edición manual del plan
└── Día 5: Tests + edge cases

Semana 4: Today + Integración
├── Día 1-2: Vista Today con filtrado por fecha
├── Día 2-3: Marcar completadas + barra de progreso
├── Día 3-4: Lógica de avance de día
└── Día 5: Tests + integración entre tabs

Semana 5: Pulido & Lanzamiento
├── Día 1: Onboarding + empty states
├── Día 2: Ícono + splash screen
├── Día 3: Pruebas en dispositivo real
├── Día 4: Política de privacidad + capturas
└── Día 5: Subir a stores + publicación
```

### 8.2 Hitos (Milestones)

| Hito | Fecha estimada | Entregable |
|------|---------------|------------|
| **M0** — PRD aprobado | Día 0 | PRD documentado + repo creado |
| **M1** — Setup completado | Día 5 | App corre con 3 tabs vacíos + stores + persistencia |
| **M2** — Inbox funcional | Día 10 | CRUD de tareas con persistencia |
| **M3** — IA integrada | Día 17 | Plan semanal generado con Anthropic |
| **M4** — Today funcional | Día 22 | Vista del día con completado y avance |
| **M5** — MVP completo | Día 27 | App completa testeada en iOS/Android |
| **M6** — Lanzamiento | Día 30 | App publicada en App Store + Play Store |

### 8.3 Dependencias

```
PRD ──> M1 (Setup) ──> M2 (Inbox) ──> M3 (IA) ──> M4 (Today) ──> M5 (Integración) ──> M6 (Launch)
                                                          │
                                                          └──> M6 puede empezar en paralelo (assets)
```

---

## 9. Riesgos y Mitigaciones

| # | Riesgo | Impacto | Probabilidad | Mitigación |
|---|--------|---------|-------------|------------|
| R1 | **API de Anthropic cambia o falla** | Alto — IA no funciona | Baja | Versionar el prompt, manejar errores gracefulmente, tener modo manual de planificación |
| R2 | **NativeWind incompatible con SDK nueva de Expo** | Alto — UI no funciona | Media | Usar versiones pinned en package.json, probar en Expo Go antes de avanzar |
| R3 | **AsyncStorage reaches limit (iOS ~6MB)** | Medio — app pierde datos | Baja | Mantener tareas <1000, considerar limpieza de completadas antiguas |
| R4 | **Rechazo en App Store por IA sin filtros** | Alto — no se publica | Media | Incluir política de privacidad clara, modo offline sin IA, contenido generado solo para el usuario |
| R5 | **Costo de Anthropic API impredecible** | Medio | Media | Prompts optimizados (máximo 1000 tokens), caché de respuestas, límite de generaciones por día |
| R6 | **Falta de tiempo para polishing** | Medio — MVP incompleto | Alta | Priorizar features core, diferir animaciones y micro-interacciones a v1.1 |
| R7 | **Precio $2.99 no viable en algunos mercados** | Bajo — ingresos bajos | Alta | Empezar con $2.99 global, evaluar precios regionales post-lanzamiento |

### 9.1 Plan de Rollback

| Escenario | Acción |
|-----------|--------|
| Bug crítico en producción | Publicar hotfix vía EAS Update (Expo Updates) o esperar revisión App Store |
| Problema con NativeWind | Reset CSS a StyleSheet tradicional (menos bonito pero funcional) |
| API de Anthropic caída prolongada | Switch a modo manual: usuario arrastra tareas a días |
| Rechazo en App Store | Corregir feedback y reenviar (generalmente 1-2 rounds) |

---

## 10. Apéndices

### A. Glosario

| Término | Definición |
|---------|-----------|
| **Inbox** | Bandeja de entrada donde caen todas las tareas sin organizar |
| **Planning** | Vista de planificación semanal generada por IA |
| **Today** | Vista del día actual filtrada del plan semanal |
| **GTD** | Getting Things Done — metodología de productividad de David Allen |
| **Expo Router** | Framework de navegación file-based para React Native |
| **NativeWind** | Implementación de Tailwind CSS para React Native |
| **Zustand** | Biblioteca de manejo de estado para React/RN |
| **AsyncStorage** | Almacenamiento persistente key-value para React Native |
| **Anthropic API** | API de Claude (modelo de IA) para generación de texto estructurado |

### B. Enlaces Útiles

| Recurso | URL |
|---------|-----|
| Expo Documentation | https://docs.expo.dev |
| NativeWind | https://www.nativewind.dev |
| Expo Router | https://docs.expo.dev/router/introduction/ |
| Zustand | https://github.com/pmndrs/zustand |
| AsyncStorage | https://github.com/react-native-async-storage/async-storage |
| Anthropic API | https://docs.anthropic.com/en/docs |
| Jest | https://jestjs.io |
| RNTL | https://callstack.github.io/react-native-testing-library/ |

### C. Command Reference (Setup)

```bash
# Crear proyecto
npx create-expo-app@latest weekflow --template blank-typescript

# NativeWind (v4)
npm install nativewind tailwindcss
npx tailwindcss init
npx nativewind@latest init

# Expo Router
npx expo install expo-router expo-linking expo-constants expo-status-bar

# Zustand + AsyncStorage
npm install zustand @react-native-async-storage/async-storage

# Testing
npx expo install jest-expo @testing-library/react-native
npm install --save-dev @types/jest jest
```

---

> **Fin del documento — PRD-001 WeekFlow MVP**
> 
> Próximo paso: Crear repositorio en GitHub con `/sdd-new setup-inicial`
