# Como funciona un skill

## Ciclo de vida

### 1. Inicio de sesion

Cuando Claude Code arranca, escanea cuatro ubicaciones en orden de prioridad y carga solo el `name` y `description` de cada skill que encuentre. Las instrucciones completas no se cargan todavia. Esto es intencional: mantiene la ventana de contexto liviana.

### 2. Matching semantico

Cuando escribes un mensaje, Claude compara tu intencion contra las descripciones de todos los skills disponibles. Este proceso es semantico, no literal. No necesitas usar las palabras exactas de la descripcion.

Por ejemplo, si tienes un skill con esta descripcion:

```
description: Explica codigo con diagramas visuales y analogias.
```

Un mensaje como "que hace esta funcion" puede activarlo aunque no contenga las palabras "diagramas" ni "analogias", porque la intencion coincide.

### 3. Confirmacion

Cuando Claude detecta un skill relevante, te pide confirmacion antes de cargarlo. Este paso existe para que seas consciente del contexto que Claude esta usando. Puedes rechazarlo si el skill detectado no es el que necesitas.

### 4. Ejecucion

Despues de confirmar, Claude lee el archivo `SKILL.md` completo y sigue las instrucciones que contiene.

## Jerarquia de prioridad

Si dos skills tienen el mismo nombre, la jerarquia determina cual gana:

```
Enterprise  (mayor prioridad)
    |
Personal  (~/.claude/skills/)
    |
Proyecto  (.claude/skills/ en el repo)
    |
Plugin    (menor prioridad)
```

Esto permite que las organizaciones establezcan estandares a traves de skills enterprise mientras que los desarrolladores pueden crear variantes personales con nombres distintos.

Si tu empresa tiene un skill enterprise llamado `code-review` y tu creas uno personal con el mismo nombre, el enterprise tiene precedencia.

Para evitar conflictos usa nombres descriptivos:
- En lugar de `review` usa `revision-frontend` o `revision-seguridad`
- En lugar de `test` usa `tests-unitarios-python` o `tests-integracion`

## Actualizar y eliminar skills

Para actualizar un skill, edita su `SKILL.md`. Para eliminarlo, borra su directorio. En ambos casos reinicia Claude Code para que los cambios tomen efecto.

```bash
# Actualizar: editar el archivo y reiniciar
vim ~/.claude/skills/mi-skill/SKILL.md

# Eliminar el skill
rm -rf ~/.claude/skills/mi-skill
```

## Verificar skills disponibles

Dentro de Claude Code puedes listar los skills cargados con el comando `/skills`. Deberia mostrar el nombre de cada skill disponible en tu sesion actual.
