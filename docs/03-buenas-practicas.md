# Buenas practicas para escribir skills

## La descripcion es lo mas importante

La descripcion determina si Claude activa o no tu skill. Es el criterio de matching. Una descripcion vaga produce activaciones incorrectas o ninguna activacion.

Regla: la descripcion debe responder dos preguntas:
1. Que hace este skill?
2. En que situaciones debe activarse?

Incluye frases concretas que el usuario podria escribir:

```markdown
description: Genera tests unitarios para el codigo indicado.
Usa cuando el usuario pida escribir tests, crear pruebas unitarias,
cubrir una funcion con tests, o diga "testea esto".
```

## Nombres claros y especificos

Usa nombres que eviten colisiones y sean autodescriptivos. El nombre aparece en la lista de skills y es lo primero que el usuario ve.

Mal:
- `review`
- `test`
- `fix`

Bien:
- `revision-pull-request`
- `tests-unitarios`
- `corregir-errores-typescript`

## Instrucciones orientadas a resultados

No describas lo que Claude "es" o "puede hacer". Describe lo que debe hacer. Usa imperativos y pasos numerados cuando el orden importa.

Mal:
```markdown
Eres un experto en revisar codigo. Puedes identificar bugs y sugerir mejoras.
```

Bien:
```markdown
Cuando revises codigo, sigue estos pasos:
1. Identifica errores logicos y casos borde no manejados
2. Revisa problemas de seguridad (inputs sin validar, datos sensibles expuestos)
3. Evalua legibilidad: nombres de variables, duplicacion innecesaria
4. Entrega el resultado en formato: Critico / Advertencia / Sugerencia
```

## Define el formato de salida

Si necesitas consistencia en el output, especificalo explicitamente. Sin formato definido, Claude toma decisiones propias que pueden variar entre sesiones.

```markdown
## Formato de salida

**Resumen**: una oracion sobre la calidad general.

**Critico**: problemas que bloquean el merge
**Advertencia**: problemas que deberian corregirse
**Sugerencia**: mejoras opcionales

Para cada item: cita la linea problematica, explica el problema, propone una correccion.
```

## Incluye comandos cuando corresponda

Si tu skill necesita contexto del repositorio, dile a Claude que comandos ejecutar. No asumas que Claude sabra cual es el estado actual.

```markdown
1. Ejecuta `git diff main...HEAD` para ver los cambios del branch
2. Ejecuta `git log main...HEAD --oneline` para revisar el historial de commits
3. Escribe la descripcion basandote en esos cambios
```

## Errores comunes

**Skill demasiado generico**: un skill que hace "todo" no hace nada bien. Prefiere skills enfocados en una sola tarea.

**Descripcion igual al nombre**: si el name es `revisar-codigo` y la description dice "revisa codigo", no hay informacion adicional para el matching. Agrega contexto.

**Sin reiniciar Claude Code**: los cambios a skills no se reflejan hasta reiniciar la sesion. Es el error mas frecuente al desarrollar skills.

**Conflicto de nombres sin saberlo**: si un skill no se activa como esperas, verifica con `/skills` que no hay otro skill con el mismo nombre de mayor prioridad que lo este sobreescribiendo.
