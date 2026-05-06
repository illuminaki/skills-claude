# Que es un skill

Un skill es una unidad de instruccion reutilizable para Claude Code. Piensalo como una plantilla de comportamiento: en lugar de explicarle a Claude cada vez como quieres que haga algo, lo defines una sola vez y lo invocas cuando lo necesitas.

## Estructura del archivo

Todo skill vive en un archivo llamado `SKILL.md` dentro de un directorio cuyo nombre coincide con el skill. La estructura minima es:

```
~/.claude/skills/
  nombre-del-skill/
    SKILL.md
```

El archivo `SKILL.md` tiene dos secciones separadas por frontmatter YAML:

```markdown
---
name: nombre-del-skill
description: Descripcion de cuando usar este skill. Usa cuando el usuario pida X o diga Y.
---

Instrucciones que Claude seguira cuando el skill este activo.
```

### La seccion de frontmatter

Entre los primeros `---` va el frontmatter con dos campos obligatorios:

**name**: el identificador del skill. Debe coincidir con el nombre del directorio. Usa guiones en lugar de espacios.

**description**: el criterio de activacion. Claude compara semanticamente los mensajes del usuario contra este texto para decidir si el skill aplica. Una buena descripcion incluye:
- Que hace el skill
- Ejemplos de frases que lo activan

Ejemplo de descripcion debil:
```
description: Revisa codigo.
```

Ejemplo de descripcion efectiva:
```
description: Revisa codigo en busca de errores, problemas de seguridad y buenas practicas.
Usa cuando el usuario pida revisar codigo, auditar un archivo, hacer code review,
o pregunte "que piensas de este codigo".
```

### La seccion de instrucciones

Despues del segundo `---` van las instrucciones que Claude seguira. Pueden incluir:

- Pasos secuenciales numerados
- Formato de salida esperado
- Comandos que Claude debe ejecutar (como `git diff`)
- Restricciones o reglas especificas

Claude no carga estas instrucciones en memoria al iniciar. Solo las lee cuando el skill es confirmado por el usuario. Esto mantiene el contexto liviano.

## Tipos de skill segun su ubicacion

| Tipo | Ubicacion | Alcance |
|------|-----------|---------|
| Enterprise | Configuracion administrada | Toda la organizacion |
| Personal | `~/.claude/skills/` | Todos tus proyectos |
| Proyecto | `.claude/skills/` dentro del repo | Solo ese repositorio |
| Plugin | Directorio de plugins | Instalados externamente |

Un skill personal funciona en cualquier proyecto que abras. Un skill de proyecto solo esta disponible cuando Claude Code esta abierto dentro de ese repositorio.
