# Guion: Como crear un skill en Claude Code

Duracion objetivo: 2:20 - 2:50 min
Formato: screenshare + voz en off

---

## Bloque 1 - Hook (0:00 - 0:15)

[Pantalla: terminal con Claude Code abierto]

Voz:
"Le explicas lo mismo a Claude una y otra vez. Que revise el PR con este formato, que los commits sigan esta convencion. Hay una forma mejor: los skills."

---

## Bloque 2 - Que es un skill (0:15 - 0:40)

[Pantalla: explorador de archivos mostrando estructura de carpetas]

Voz:
"Un skill es un archivo con instrucciones que Claude sigue cuando lo necesitas. Lo defines una vez y lo usas en cualquier proyecto. Vamos a crear uno."

[Pantalla: terminal]

Voz:
"Primero crea el directorio. Los skills personales viven en la carpeta skills dentro de tu configuracion de Claude."

```bash
mkdir ~/.claude/skills/revisar-pr
```

---

## Bloque 3 - Crear el archivo (0:40 - 1:20)

[Pantalla: editor abriendo el archivo nuevo]

Voz:
"Crea el archivo SKILL.md dentro de ese directorio."

```bash
touch ~/.claude/skills/revisar-pr/SKILL.md
```

Voz:
"El archivo tiene dos partes. La primera es el frontmatter: el nombre y la descripcion. La descripcion es clave: Claude la usa para decidir cuando activar este skill."

[Pantalla: escritura del frontmatter]

```markdown
---
name: revisar-pr
description: Revisa un pull request en busca de errores y buenas practicas.
Usa cuando el usuario pida revisar un PR o hacer code review.
---
```

Voz:
"Despues del segundo guion triple van las instrucciones. Aqui defines exactamente como quieres que Claude trabaje."

[Pantalla: escritura de las instrucciones]

```markdown
1. Ejecuta git diff main...HEAD para ver los cambios
2. Identifica errores criticos, advertencias y sugerencias
3. Responde con este formato: Critico / Advertencia / Sugerencia
```

---

## Bloque 4 - Activar y probar (1:20 - 1:55)

[Pantalla: terminal, reinicio de Claude Code]

Voz:
"Guarda el archivo y reinicia Claude Code. Los skills se cargan al inicio, no en caliente."

[Pantalla: comando /skills]

Voz:
"Verifica que el skill aparece en la lista con /skills."

[Pantalla: usuario escribe en Claude Code]

Voz:
"Ahora pruebalo. Escribe algo como 'revisa mi PR'. Claude detecta que la intencion coincide con el skill, te pide confirmacion, y cuando confirmas sigue las instrucciones que definiste. Mismo formato cada vez."

---

## Bloque 5 - Prioridad y consejos (1:55 - 2:25)

[Pantalla: diagrama simple de jerarquia]

Voz:
"Si trabajas en equipo, ten en cuenta la jerarquia. Enterprise tiene mas prioridad que personal, personal sobre proyecto, proyecto sobre plugins. Si hay conflicto de nombres, el de mayor prioridad gana."

Voz:
"Tres consejos rapidos: uno, la descripcion es el criterio de activacion, escribe frases concretas que el usuario podria escribir. Dos, nombres especificos evitan conflictos: revisar-pr es mejor que review. Tres, siempre reinicia Claude Code despues de editar un skill."

---

## Bloque 6 - Cierre (2:25 - 2:40)

[Pantalla: estructura final de carpetas]

Voz:
"Para actualizar un skill edita el SKILL.md. Para eliminarlo borra el directorio. La documentacion completa esta en el repositorio que ves en pantalla."

[Pantalla: URL del repo o carpeta]

Voz:
"Cualquier tarea repetitiva que le explicas a Claude puede convertirse en un skill."

---

## Notas de produccion

- Grabar en resolucion 1920x1080 minimo
- Fuente de terminal aumentada a 18px para legibilidad
- No mostrar notificaciones del sistema durante la grabacion
- El editor debe tener el archivo SKILL.md resaltado con syntax highlighting para YAML
- Cortar los momentos de espera mientras el terminal responde
