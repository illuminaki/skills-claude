<img src="img/portada.png" alt="Portada Skills en Claude Code" width="100%" />

# Skills en Claude Code

Este repositorio es una guia practica para aprender a crear skills en Claude Code. Incluye documentacion teorica, ejemplos funcionales y buenas practicas.

## Que es un skill

Un skill es una instruccion reutilizable que le enseña a Claude como comportarse ante una tarea especifica. Se define en un archivo `SKILL.md` dentro de un directorio con el nombre del skill.

Cuando Claude Code inicia, escanea las ubicaciones de skills y carga sus nombres y descripciones. Cuando tu mensaje coincide semanticamente con la descripcion de un skill, Claude te pide confirmacion antes de cargar las instrucciones completas.

## Estructura del repositorio

```
skills-claude/
  README.md                       <- este archivo
  docs/
    01-que-es-un-skill.md         <- teoria: concepto y estructura
    02-como-funciona.md           <- teoria: matching y prioridad
    03-buenas-practicas.md        <- guia de escritura de skills
    guion-short.md                <- guion para video corto (max 2:50 min)
  .claude/
    skills/
      revisar-pr/
        SKILL.md                  <- skill de proyecto: revision de PR
      explicar-codigo/
        SKILL.md                  <- skill de proyecto: explicacion de codigo
      generar-tests/
        SKILL.md                  <- skill de proyecto: generacion de tests
  SKILL.md                        <- skill suelto de referencia: descripcion de PR
  SKILL (1).md                    <- skill suelto de referencia: commit messages
  SKILL (2).md                    <- skill suelto de referencia: code review
```

## Como usar los skills de este repositorio

Los skills en `.claude/skills/` son skills de proyecto. Claude Code los carga automaticamente cuando abres una sesion dentro de este repositorio. No necesitas configurar nada.

Para convertir uno en skill personal (disponible en todos tus proyectos), copia el directorio a `~/.claude/skills/`:

```bash
cp -r .claude/skills/revisar-pr ~/.claude/skills/
```

Reinicia Claude Code para que los cambios tomen efecto.

## Documentacion

| Documento | Contenido |
|-----------|-----------|
| [Que es un skill](docs/01-que-es-un-skill.md) | Concepto, estructura del archivo, frontmatter |
| [Como funciona](docs/02-como-funciona.md) | Matching semantico, jerarquia de prioridad, ciclo de vida |
| [Buenas practicas](docs/03-buenas-practicas.md) | Como escribir skills efectivos, errores comunes |
| [Guion short](docs/guion-short.md) | Guion para video explicativo de 2:30 min |

## Leccion rapida

1. Crea un directorio: `mkdir ~/.claude/skills/mi-skill`
2. Crea el archivo: `~/.claude/skills/mi-skill/SKILL.md`
3. Agrega frontmatter con `name` y `description`
4. Agrega las instrucciones despues del segundo `---`
5. Reinicia Claude Code
6. Verifica con `/skills` que aparece en la lista

---

## Quien hizo esto

Este repo lo armó con cariño [illuminaki](https://github.com/illuminaki), encontráme por acá:

- GitHub: [github.com/illuminaki](https://github.com/illuminaki)
- YouTube: [youtube.com/@illuminaki](https://www.youtube.com/@illuminaki)
- Instagram: [instagram.com/el_illuminaki](https://www.instagram.com/el_illuminaki/)


