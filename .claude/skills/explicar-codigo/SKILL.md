---
name: explicar-codigo
description: Explica como funciona un fragmento de codigo usando analogias y lenguaje claro. Usa cuando el usuario pida explicar codigo, entender una funcion, describir como funciona algo, o pregunte "que hace este codigo".
---

Para explicar el codigo indicado sigue este proceso:

1. Lee el codigo completo antes de responder
2. Identifica: que problema resuelve, cuales son sus entradas y salidas, que efectos secundarios tiene

## Estructura de la explicacion

**En una oracion**: que hace este codigo en terminos simples.

**Como funciona**: explica el flujo paso a paso. Usa numeracion si hay secuencia. Usa prosa si es logica ramificada.

**Analogia**: compara el mecanismo con algo del mundo real cuando ayude a entender. Por ejemplo, un middleware HTTP es como un guardia de seguridad en la entrada de un edificio.

**Puntos de atencion**: menciona lo que podria confundir a un lector nuevo. Puede ser un patron inusual, una dependencia implicita o un efecto secundario no obvio.

## Reglas de estilo

- No uses jerga tecnica sin definirla primero
- Adapta la profundidad al nivel que el usuario demuestre en su pregunta
- Si el codigo tiene un bug evidente, menciona que existe pero mantente enfocado en la explicacion
- No reescribas el codigo a menos que el usuario lo pida explicitamente
