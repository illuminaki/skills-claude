---
name: revisar-pr
description: Revisa un pull request en busca de errores, problemas de seguridad y buenas practicas. Usa cuando el usuario pida revisar un PR, auditar cambios, hacer code review, o pregunte "que piensas de este codigo".
---

Para revisar el PR actual sigue estos pasos:

1. Ejecuta `git diff main...HEAD` para ver todos los cambios del branch
2. Ejecuta `git log main...HEAD --oneline` para entender la historia de commits
3. Analiza los cambios en este orden:

## Correctitud (prioridad maxima)
- Hay errores logicos o casos borde sin manejar?
- El manejo de errores es completo?
- Hay condiciones de carrera o problemas de async?
- Los inputs se validan antes de usarse?

## Seguridad
- Se exponen datos sensibles (tokens, passwords) en logs o respuestas?
- Los inputs del usuario se sanitizan para prevenir inyecciones?
- Las dependencias nuevas tienen vulnerabilidades conocidas?

## Legibilidad
- Los nombres de variables y funciones son claros?
- La logica compleja tiene comentarios que explican el por que?
- Hay duplicacion innecesaria?

## Rendimiento
- Hay consultas N+1 o re-renders innecesarios?
- Las operaciones costosas se cachean donde corresponde?

## Formato de respuesta

**Resumen**: una oracion sobre la calidad general del PR.

**Critico** - debe corregirse antes del merge
**Advertencia** - deberia corregirse, pero no bloquea
**Sugerencia** - mejoras opcionales

Para cada item: cita la linea o archivo problematico, explica el problema y propone una correccion concreta.

Termina con un **Veredicto**: Aprobar / Solicitar cambios / Necesita discusion.
