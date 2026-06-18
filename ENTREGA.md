# Parte A. Repaso de los 3 Pilares

**Micro-tarea:** Generador de slugs a partir de un título.

**Pilar 1 — Herramienta:** Claude Code usando el flujo OpenSpec (propose → apply → archive).

Elijo Claude Code porque razona bien sobre especificaciones y código, lo que lo hace ideal para un desarrollo spec-driven.

**Pilar 2 — Contexto:**

- Lenguaje/entorno: Python 3.11+, función pura sin dependencias externas.
- Restricciones de salida:
    - minúsculas.
    - espacios como guiones.
    - colapsar guiones repetidos.
    - recortar guiones al inicio y fin.
    - eliminar símbolos no alfanuméricos.
    - normalizar acentos (á=a, ñ=n).
- Ejemplos:
    - "Hola Mundo! 2024" = hola-mundo-2024
    - "  ¿Qué tal?  " = que-tal
    - "C++ & Rust" = c-rust
- Límite máximo de longitud del slug: 128 caracteres.

¿Algo que omito?
Transliteración de alfabetos no latinos.

**Pilar 3 — Prompt:**

Quiero un generador de slugs en Python (3.11+), usando solo la librería estándar, que convierta un título en un slug apto para URL. Entrégalo como una sola función pura myslugify(title: str) -> str

Reglas:
- pasar todo a minúsculas.
- normalizar acentos (á=a, é=e, ñ=n, ü=u).
- reemplazar cualquier carácter no alfanumérico por guión.
- colapsar guiones repetidos en uno solo.
- recortar guiones al inicio y al final.

Ejemplos:
- "Hola Mundo! 2024"  ->  "hola-mundo-2024"
- "  ¿Qué tal?  "      ->  "que-tal"
- "C++ & Rust"         ->  "c-rust"
- ""                   ->  ""

**Resultado:**

Listo. Creé myslugify.py con la función pura y todos los ejemplos pasan.

```python
import re
import unicodedata


def myslugify(title: str) -> str:
    """Convierte un título en un slug apto para URL."""
    normalized = unicodedata.normalize("NFKD", title.lower())
    without_accents = "".join(c for c in normalized if not unicodedata.combining(c))
    return re.sub(r"[^a-z0-9]+", "-", without_accents).strip("-")
```

Cómo funciona cada regla:
- Minúsculas: title.lower().
- Acentos: NFKD descompone á → a + tilde combinante, ñ → n + ~, ü → u + ¨; luego se filtran las marcas combinantes con unicodedata.combining.
- No alfanumérico → guión, colapsar repetidos y recortar extremos: el re.sub(r"[^a-z0-9]+", "-", ...) reemplaza cualquier secuencia de no alfanuméricos por un solo guión, y .strip("-") quita los de los bordes.

Salida verificada:
- 'Hola Mundo! 2024'  -> 'hola-mundo-2024'
- '  ¿Qué tal?  '     -> 'que-tal'
- 'C++ & Rust'        -> 'c-rust'
- ''                  -> ''

Solo usa la librería estándar (re, unicodedata).

No funcionó del todo a la primera: el código salió correcto respecto al prompt, pero se me olvidó trasladar al prompt el límite de 128 caracteres que sí estaba en el contexto. El resultado cumplía el prompt, no la intención completa.

Mejora: antes de lanzar el prompt, revisar que toda restricción del contexto (como el límite de 128 caracteres) quede escrita en el prompt. El contexto que no llega al prompt no se aplica.

# Parte B. Instalación de OpenSpec en sandbox

Pasos realizados:
1. Verifiqué Node.js v24.10.0 (cumple el requisito ≥ 20.19.0).
2. Instalé el CLI de forma global: `npm install -g @fission-ai/openspec@latest`
3. Ejecuté `openspec init` y seleccioné Claude Code como herramienta.
4. Se generó `openspec/config.yaml` (schema: spec-driven) y la carpeta `.claude/` con 5 comandos opsx y 5 skills.

Evidencia (salida de comandos):

```text
$ openspec --version
1.4.1

$ ls -R openspec/
changes
config.yaml
specs

openspec//changes:
archive

openspec//changes/archive:

openspec//specs:
```

## Paso 4 — Exploración guiada

**4.1. `openspec/project.md`:** no se genera en esta versión. El contexto del proyecto (tech stack, conventions, testing practices) vive en `openspec/config.yaml`, dentro del bloque `context`.

**4.2. Estructura interna de `openspec/`:**
- Propuestas: `openspec/changes/<nombre>/`
- Specs maestras: `openspec/specs/<capability>/spec.md`
- Archivado: `openspec/changes/archive/YYYY-MM-DD-<nombre>/`

**4.3. Vocabulario del flujo OPSX:** change (unidad de trabajo), artifacts (proposal - qué, design - cómo, tasks - pasos), delta spec (los cambios propuestos a una spec), schema (la plantilla del flujo) y el ciclo propose → apply → archive.

## Paso 5 — 3 observaciones

1. El estado de un change (la unidad de trabajo en OpenSpec: una propuesta de cambio) se identifica por su ubicación en el árbol de directorios, no por un campo que indique en qué fase está. Mientras se trabaja en él vive en `changes/`; cuando se termina, pasa a `changes/archive/`. El directorio indica el estado.

2. Las specs (especificaciones: los documentos que describen cómo debe comportarse el producto) se construyen poco a poco. La carpeta `openspec/specs/` empieza vacía. Cada propuesta incluye una delta spec, que describe los nuevos cambios; dentro de esa delta spec, cada requisito nuevo se marca como `ADDED`. Esos cambios se fusionan con las specs maestras al ejecutar el comando `archive`.

3. El flujo de trabajo no es fijo: lo define un schema (una plantilla que indica qué documentos se generan y en qué orden). El esquema `spec-driven` establece la secuencia propose → apply → archive. Existe otro, `workspace-planning`, para multi-repositorios; también se pueden crear esquemas propios con `schema fork` o `schema init`.
