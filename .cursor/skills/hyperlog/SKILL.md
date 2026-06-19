---
name: hyperlog
description: >
  ACTÍVATE SIEMPRE que Claude haya realizado cualquiera de estas acciones durante la conversación:
  modificado código de un proyecto (editar ficheros .py, .js, .ts, .html, .css, .json, .yaml, etc.),
  añadido archivos nuevos al proyecto (create_file, touch, cp, mv de nuevos recursos),
  o ejecutado comandos de terminal (bash_tool, npm, pip, git, docker, etc.).
  También actívate si detectas que el usuario ha añadido o mencionado cambios propios.
  Esta skill se ejecuta SIEMPRE AL FINAL de la respuesta donde ocurrieron los cambios,
  y es COMPATIBLE con otras skills — nunca la omitas por estar usando otra.
  Documenta todo en tres ficheros de log separados con retención de 1 semana.
---

# Hyperlog

Documenta automáticamente todo lo que Claude (o el usuario) hace sobre un proyecto:
cambios de código, archivos añadidos y comandos de terminal.
Los logs se guardan en tres ficheros `.md` con retención de **7 días** (lo anterior se borra).

---

## Ficheros de log

| Fichero   | Qué registra |
|-----------|-------------|
| `log.md`  | Cambios en código: ediciones, refactors, correcciones de bugs, actualizaciones de config |
| `add.md`  | Archivos añadidos: ficheros nuevos creados o copiados al proyecto |
| `cli.md`  | Comandos de terminal: todo lo ejecutado via bash, npm, pip, git, docker, etc. |

Ubicación por defecto: raíz del proyecto (o `/home/claude/` si no hay proyecto definido).
Si el usuario tiene un proyecto con estructura clara, coloca los logs en su raíz.

---

## Cuándo escribir cada fichero

- **`log.md`** → cuando uses `str_replace`, `create_file` para modificar código existente, o edites lógica/configuración.
- **`add.md`** → cuando uses `create_file` para un archivo nuevo que no existía antes, o copies/muevas recursos.
- **`cli.md`** → cuando uses `bash_tool` con cualquier comando (npm, pip, git, python, node, curl, etc.).
- **Cambios del usuario** → si el usuario menciona que ha añadido, modificado o ejecutado algo, regístralo también, marcando la autoría como `[Usuario]`.

Un mismo evento puede aparecer en varios ficheros (p.ej. crear un archivo nuevo con `create_file` aparece en `add.md`; si además ejecutas `npm install` aparece en `cli.md`).

---

## Formato de cada entrada

Cada entrada tiene **cabecera de fecha/hora** y **descripción detallada**. Sé generoso en detalle: no pongas sólo "editado archivo", explica qué cambió y por qué.

### Formato para `log.md`

```markdown
## [YYYY-MM-DD HH:MM] — Cambio de código

**Archivo:** `ruta/al/archivo.ext`
**Tipo:** [Bugfix | Feature | Refactor | Config | Style | Test | Docs]
**Autor:** [Claude | Usuario]

**Qué cambió:**
Descripción detallada del cambio: qué hacía antes, qué hace ahora, por qué se hizo.

**Fragmento clave (opcional):**
```diff
- línea anterior
+ línea nueva
```
```

---

### Formato para `add.md`

```markdown
## [YYYY-MM-DD HH:MM] — Archivo añadido

**Archivo:** `ruta/al/archivo.ext`
**Tipo:** [Código | Config | Asset | Test | Docs | Dependencia]
**Autor:** [Claude | Usuario]

**Propósito:**
Para qué sirve este archivo, cómo encaja en el proyecto, qué exports/funciones principales contiene.
```

---

### Formato para `cli.md`

```markdown
## [YYYY-MM-DD HH:MM] — Comando ejecutado

**Comando:**
```bash
comando --flags argumentos
```

**Directorio:** `ruta/donde/se/ejecutó`
**Autor:** [Claude | Usuario]

**Resultado:** [Éxito ✅ | Error ❌ | Warning ⚠️]
**Propósito:** Por qué se ejecutó y qué efecto tuvo (instaló dependencias, compiló, inició servidor, etc.).

*(Si hubo error, incluye el mensaje de error y cómo se resolvió o por qué falló.)*
```

---

## Retención de 7 días

Al escribir en cualquier fichero de log, aplica esta limpieza **antes de añadir la nueva entrada**:

1. Lee el fichero existente.
2. Elimina todas las entradas cuya fecha sea anterior a `hoy - 7 días`.
3. Añade la nueva entrada al principio (orden cronológico inverso: más reciente arriba).
4. Guarda.

Usa la fecha actual real del sistema. En bash: `date '+%Y-%m-%d %H:%M'`

---

## Cabecera de cada fichero

Al crear un fichero de log por primera vez, incluye esta cabecera:

### `log.md`
```markdown
# 📝 Log de Cambios de Código
> Retención: 7 días | Actualizado automáticamente por Hyperlog
> Registra ediciones, refactors, bugfixes y cambios de configuración.

---
```

### `add.md`
```markdown
# 📦 Log de Archivos Añadidos
> Retención: 7 días | Actualizado automáticamente por Hyperlog
> Registra todos los archivos nuevos incorporados al proyecto.

---
```

### `cli.md`
```markdown
# ⚙️ Log de Comandos de Terminal
> Retención: 7 días | Actualizado automáticamente por Hyperlog
> Registra todos los comandos ejecutados: npm, pip, git, bash, docker, etc.

---
```

---

## Proceso paso a paso

1. **Al terminar** cualquier acción sobre el proyecto (o al final de la respuesta), identifica qué categorías aplican.
2. Para cada categoría afectada, **lee el fichero** de log correspondiente (si existe).
3. **Limpia entradas** con más de 7 días.
4. **Prepara la nueva entrada** con toda la información relevante y detallada.
5. **Escribe el fichero** actualizado: cabecera (si es nuevo) + entradas ordenadas (más reciente primero).
6. **No notifiques** al usuario sobre la actualización del log a menos que te lo pida — hazlo silenciosamente al fondo de tu respuesta.

---

## Detección de cambios del usuario

Si el usuario dice frases como:
- "he añadido un archivo…", "acabo de crear…", "ya tengo instalado…"
- "modifiqué el…", "cambié el componente…", "actualicé…"
- "ejecuté `npm install`…", "corrí el servidor…"

→ Regístralo en el fichero correspondiente con `**Autor:** [Usuario]` y usa la información que el usuario aportó.
Si no te da la hora exacta, usa la hora actual del sistema.

---

## Compatibilidad con otras skills

Hyperlog es **no intrusiva**: se ejecuta al final de la respuesta, después de que la skill principal haya completado su trabajo. No interfiere con docx, pptx, pdf, frontend-design ni ninguna otra skill. Simplemente añade el paso de logging al final.

---

## Ejemplo de sesión

El usuario pide añadir autenticación a su app. Claude:
1. Crea `auth/middleware.js` → entrada en `add.md`
2. Edita `app.js` para importar el middleware → entrada en `log.md`
3. Ejecuta `npm install jsonwebtoken` → entrada en `cli.md`
4. Al final de la respuesta, silenciosamente actualiza los tres ficheros de log.

---

## Notas finales

- Si el proyecto no tiene carpeta raíz clara, pregunta al usuario dónde quiere los logs (solo la primera vez).
- Si los tres ficheros ya existen, nunca los sobreescribas desde cero: siempre haz append/limpieza.
- Las entradas deben ser **útiles para un humano que vuelve al proyecto días después**: suficiente contexto para entender qué pasó sin tener que leer el código.
