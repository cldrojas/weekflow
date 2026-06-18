# WeekFlow 📅

**Organizador semanal simple con asistencia de IA.**

Captura tareas rápido, una IA las organiza en tu semana, y cada día ves solo lo que toca hacer hoy.

## Las 3 Vistas

| Vista | Propósito |
|-------|-----------|
| **Inbox** 📥 | Tira todas tus ideas/tareas sin organizar. Solo escríbelas y olvídate |
| **Planning** 🤖 | La IA (Claude) toma tus tareas y las distribuye en la semana según tus horarios |
| **Today** ✅ | Ves solo las tareas de hoy. Sin el ruido del resto de la semana |

## Stack Técnico

- **Expo SDK 52** + React Native
- **NativeWind** (Tailwind CSS para React Native)
- **Expo Router** (navegación file-based con 3 tabs)
- **Zustand** (estado global liviano)
- **AsyncStorage** (persistencia local, sin backend)
- **Anthropic API** (Claude — solo para generar el plan semanal)

## Arquitectura

Sin backend propio → Todo queda en el teléfono.
La única llamada externa es a Anthropic API para generar el plan.

## Estado del Proyecto

**MVP en desarrollo** — setup inicial y documentación.

## Licencia

Privado — todos los derechos reservados.
