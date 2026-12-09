**[English version ↓](#english-version)**

# Práctica 7

## Datos generales

- **Unidad de Aprendizaje:** Teoría de la Computación
- **Carrera:** Ingeniería en Sistemas Computacionales
- **Profesor:** Gabriel Hurtado Aviles
- **Fecha de entrega:** la indicada en Classroom

## Nombres de los integrantes del equipo

- Iker Gael Cruz Vargas
- Maria Fernanda Santos Fuentes
- Perla Santos Martinez
-

---

## Contenido de la práctica

**Equivalencia entre gramáticas independientes del contexto y autómatas de pila.**

| Ejercicio | Documento | Archivos |
|---|---|---|
| 1a. ADP a GIC: ejemplo de clase, reactivos 368 y 369 de la Lista 6 y puntaje adicional | [docs/practica7/01-adp-a-gic.md](docs/practica7/01-adp-a-gic.md) | [`automatas/practica7/`](automatas/practica7/) · [`gramaticas/practica7/`](gramaticas/practica7/) |
| 1b. GIC a ADP: ejemplo de clase y reactivos 377 a 380 de la Lista 6 | [docs/practica7/02-gic-a-adp.md](docs/practica7/02-gic-a-adp.md) | [`gramaticas/practica7/`](gramaticas/practica7/) · [`automatas/practica7/`](automatas/practica7/) |
| 2. Extensión del software y puntaje adicional (conversión inversa) | [docs/practica7/03-software.md](docs/practica7/03-software.md) | `src/gramatica_libre.py`, `src/conversion_pila.py`, `src/comparacion.py`, `src/app.py` |
| Conclusiones y referencias (APA) | [docs/practica7/04-conclusiones-y-referencias.md](docs/practica7/04-conclusiones-y-referencias.md) | |

### Índice de evidencias

| Evidencia | Ubicación |
|---|---|
| Conversiones con transiciones numeradas y coloreadas, producciones que aporta cada transición, simplificación, derivación y recorrido de una cadena aceptada | [Ejercicio 1a](docs/practica7/01-adp-a-gic.md) · [Ejercicio 1b](docs/practica7/02-gic-a-adp.md) |
| Construcciones en `.jff`: autómatas originales, normalizados para JFLAP, gramáticas obtenidas y autómatas obtenidos | [`automatas/practica7/`](automatas/practica7/) · [`gramaticas/practica7/`](gramaticas/practica7/) |
| Listas de cadenas con el resultado esperado en JFLAP | [`casos/practica7/`](casos/practica7/) |
| Capturas de JFLAP | [`evidencias/practica7/jflap/`](evidencias/practica7/jflap/) |
| Capturas del software: conversión, simulación, comparación de tres modelos e inconclusos | [`evidencias/practica7/`](evidencias/practica7/) · descritas en el [Ejercicio 2](docs/practica7/03-software.md#capturas-del-software-en-funcionamiento) |
| Comparación entre modelos y con JFLAP | Tablas de *Comparación de resultados* en los Ejercicios 1a y 1b, [pruebas](docs/practica7/03-software.md#23-pruebas-automatizadas) y pestaña **Actions** |

Herramientas de apoyo:

- [`scripts/equivalencia.py`](scripts/equivalencia.py): genera los `.jff` derivados y el reporte en
  Markdown de cada caso (conversión, derivación, recorrido y comparación).
- [DOCKER.md](DOCKER.md): guía completa para ejecutar el software y las pruebas con Docker.

Prácticas anteriores: [docs/practica6/](docs/practica6/) · [docs/practica5/](docs/practica5/) ·
[docs/practica4/](docs/practica4/).

---

## Cómo usar el software

### Requisitos

- Python 3.11, 3.12 o 3.13, **o** Docker Desktop.
- Git, o descargar el repositorio desde **Code → Download ZIP**.

### Opción 1. En tu computadora

Windows (PowerShell), desde la carpeta del repositorio:

```powershell
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src\app.py
```

Linux o macOS:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src/app.py
```

`flet[all]` agrega el componente de escritorio y abre la aplicación en una ventana. Para abrirla en el
navegador, en PowerShell ejecuta `$env:FLET_FORCE_WEB_SERVER="true"` (en Linux:
`export FLET_FORCE_WEB_SERVER=true`) antes de `python src/app.py` y abre <http://localhost:8550>.

### Opción 2. Con Docker

Desde la carpeta `entorno/`:

```bash
docker compose build
docker compose up py312
```

Abre <http://localhost:8550>. Los detalles, los requisitos y la solución de problemas están en
[DOCKER.md](DOCKER.md).

### Opción 3. Desde GitHub, sin instalar nada

En la página del repositorio: **Code → Codespaces → Create codespace on main**. Al terminar de preparar
el entorno, ejecuta `python src/app.py` en la terminal y abre el puerto 8550 cuando aparezca el aviso.

### Cargar autómatas

El software no abre un diálogo para elegir archivos de tu computadora, porque también funciona en el
navegador y en contenedores. Para usar un archivo tuyo, cópialo a `automatas/` y pulsa **↻** junto a
la lista de archivos de la sección. Las secciones de autómatas finitos solo muestran autómatas
finitos, las secciones **Pila** y **Equivalencia** muestran autómatas de pila (`.jff` de tipo *pda* o `.json` de pila), y
**Equivalencia** también muestra gramáticas (`.txt` de `gramaticas/` o `.jff` de tipo *grammar*).

Todo lo que exporta el software se guarda en `salidas/`.

### Funciones nuevas: sección Equivalencia

1. En la barra lateral, abre **Equivalencia**. Se carga la gramática del reactivo 377 como ejemplo.
2. En **Modelo de partida** elige:
   - **Gramática (GIC a ADP)**: elige una gramática de la lista o escríbela en el cuadro, un renglón
     por variable, por ejemplo `S -> aSb | λ`. El lado izquierdo debe ser una sola variable. Pulsa
     **Convertir a ADP**.
   - **Autómata de pila (ADP a GIC a ADP)**: elige un autómata de pila de la lista. En *ADP de partida y
     gramática obtenida* aparecen las producciones que aporta cada transición, la simplificación y la
     gramática obtenida, que además se pasa al editor y se convierte de nuevo en autómata.
3. La tabla *Correspondencia entre producciones y transiciones* numera y colorea la transición
   inicial, la de cada producción, la de cada terminal y la de salida. El lienzo usa los mismos colores.
4. En *Comparación de resultados por cadena*, escribe las cadenas separadas por comas (λ es la vacía) y
   pulsa **Comparar**. Cada modelo da *acepta*, *rechaza* o *inconcluso*, y cada renglón indica si
   coinciden, si hay discrepancia o si quedó sin decidir. **Guardar reporte** lo escribe en
   `salidas/equivalencia/`. La casilla **Poda segura** decide los casos que la recursión por la
   izquierda deja inconclusos.
5. Para simular, elige el autómata en *Autómata en el lienzo y en la simulación*, escribe una cadena y
   pulsa **Iniciar**. Avanza o retrocede con **◀ ▶**: se muestran el estado, la entrada pendiente, el
   tope, la pila, la transición usada con su número y color, la forma sentencial y la derivación por la
   izquierda que da el analizador de la gramática.

Las secciones **Pila** (Práctica 6) y **Visualizar** (Práctica 5) siguen disponibles.

### Ejecutar las pruebas

```bash
pytest -q
```

En Docker: `docker compose run --rm py311 pytest -q` (y `py312`, `py313`). En GitHub, la pestaña
**Actions** las ejecuta con Python 3.11, 3.12 y 3.13 en cada *push*.

Las pruebas comparan todos los modelos con las listas de `casos/practica7/`, que tienen el resultado
esperado de JFLAP para cada cadena. Para ver el reporte de un caso o volver a generar los `.jff`:

```bash
python scripts/equivalencia.py lista6-368
python scripts/equivalencia.py --archivos
```

---

## Estructura del repositorio

```
.
├── README.md  DOCKER.md  requirements.txt  pytest.ini  main.py  pyproject.toml
├── .github/workflows/pruebas.yml     pruebas en Python 3.11, 3.12 y 3.13
├── entorno/                          Dockerfile y compose.yml
├── src/
│   ├── lenguajes.py  automata.py  formatos.py  conversiones.py  expresiones.py  ...
│   ├── automata_pila.py              automata de pila y archivos .jff/.json (sin Flet)
│   ├── simulacion_pila.py            configuraciones y simulacion de la pila (sin Flet)
│   ├── gramatica_libre.py            gramaticas y analizador de Earley (sin Flet)
│   ├── conversion_pila.py            conversiones GIC a ADP y ADP a GIC (sin Flet)
│   ├── comparacion.py                resultados por cadena y reporte (sin Flet)
│   ├── disposicion.py  dibujo.py     posiciones y dibujo en el lienzo
│   └── app.py                        interfaz
├── tests/                            pruebas con pytest
├── automatas/practica7/              automatas de pila de la Practica 7 (.jff)
├── gramaticas/practica7/             gramaticas de la Practica 7 (.txt y .jff)
├── casos/practica7/                  listas de cadenas con el resultado de JFLAP
├── scripts/                          equivalencia.py, pila.py, gramaticas.py
├── docs/practica7/                   reporte de la Practica 7
└── evidencias/practica7/             capturas del software y de JFLAP
```

---

<a id="english-version"></a>

# English version

# Lab 7

## General information

- **Course:** Theory of Computation
- **Degree program:** Computer Systems Engineering
- **Professor:** Gabriel Hurtado Aviles
- **Due date:** as posted in Classroom

## Team members

- Iker Gael Cruz Vargas
- Maria Fernanda Santos Fuentes
- Perla Santos Martinez
-

---

## Lab contents

**Equivalence between context-free grammars and pushdown automata.**

| Exercise | Document | Files |
|---|---|---|
| 1a. PDA to CFG: class example, problems 368 and 369 from List 6, and extra credit | [docs/practica7/01-adp-a-gic.md](docs/practica7/01-adp-a-gic.md) | [`automatas/practica7/`](automatas/practica7/) · [`gramaticas/practica7/`](gramaticas/practica7/) |
| 1b. CFG to PDA: class example and problems 377 to 380 from List 6 | [docs/practica7/02-gic-a-adp.md](docs/practica7/02-gic-a-adp.md) | [`gramaticas/practica7/`](gramaticas/practica7/) · [`automatas/practica7/`](automatas/practica7/) |
| 2. Software extension and extra credit (reverse conversion) | [docs/practica7/03-software.md](docs/practica7/03-software.md) | `src/gramatica_libre.py`, `src/conversion_pila.py`, `src/comparacion.py`, `src/app.py` |
| Conclusions and references (APA) | [docs/practica7/04-conclusiones-y-referencias.md](docs/practica7/04-conclusiones-y-referencias.md) | |

### Evidence index

| Evidence | Location |
|---|---|
| Conversions with numbered, color-coded transitions, the productions each transition contributes, simplification, a derivation and the run of an accepted string | [Exercise 1a](docs/practica7/01-adp-a-gic.md) · [Exercise 1b](docs/practica7/02-gic-a-adp.md) |
| Constructions in `.jff`: original automata, automata normalized for JFLAP, resulting grammars and resulting automata | [`automatas/practica7/`](automatas/practica7/) · [`gramaticas/practica7/`](gramaticas/practica7/) |
| String lists with the result expected in JFLAP | [`casos/practica7/`](casos/practica7/) |
| JFLAP screenshots | [`evidencias/practica7/jflap/`](evidencias/practica7/jflap/) |
| Software screenshots: conversion, simulation, three-model comparison and inconclusive results | [`evidencias/practica7/`](evidencias/practica7/) · described in [Exercise 2](docs/practica7/03-software.md#capturas-del-software-en-funcionamiento) |
| Comparison between models and with JFLAP | *Comparación de resultados* tables in Exercises 1a and 1b, [tests](docs/practica7/03-software.md#23-pruebas-automatizadas) and the **Actions** tab |

Supporting tools:

- [`scripts/equivalencia.py`](scripts/equivalencia.py): writes the derived `.jff` files and a Markdown
  report for each case (conversion, derivation, run and comparison).
- [DOCKER.md](DOCKER.md): full guide to running the software and the tests with Docker (in Spanish).

Previous labs: [docs/practica6/](docs/practica6/) · [docs/practica5/](docs/practica5/) ·
[docs/practica4/](docs/practica4/).

The lab documents are written in Spanish.

---

## How to use the software

### Requirements

- Python 3.11, 3.12 or 3.13, **or** Docker Desktop.
- Git, or download the repository with **Code → Download ZIP**.

### Option 1. On your computer

Windows (PowerShell), from the repository folder:

```powershell
py -3.12 -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src\app.py
```

Linux or macOS:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install "flet[all]==0.86.5"
python src/app.py
```

`flet[all]` adds the desktop component and opens the app in a window. To open it in the browser instead,
run `$env:FLET_FORCE_WEB_SERVER="true"` in PowerShell (Linux: `export FLET_FORCE_WEB_SERVER=true`)
before `python src/app.py`, then open <http://localhost:8550>.

### Option 2. With Docker

From the `entorno/` folder:

```bash
docker compose build
docker compose up py312
```

Open <http://localhost:8550>. Details, requirements and troubleshooting are in [DOCKER.md](DOCKER.md).

### Option 3. From GitHub, with nothing to install

On the repository page: **Code → Codespaces → Create codespace on main**. When the environment is ready,
run `python src/app.py` in the terminal and open port 8550 when prompted.

### Loading automata

The software does not open a file picker for your computer, because it also runs in the browser and in
containers. To use your own file, copy it into `automatas/` and press **↻** next to the section's file
list. The finite automata sections only list finite automata, the **Pila** and **Equivalencia** sections list
pushdown automata (`.jff` files of type *pda* or pushdown `.json` files), and **Equivalencia** also lists grammars
(`.txt` files in `gramaticas/` or `.jff` files of type *grammar*).

Everything the software exports is saved in `salidas/`.


### New features: the Equivalencia section

1. In the side bar, open **Equivalencia**. The grammar from problem 377 is loaded as an example.
2. In **Modelo de partida** choose:
   - **Gramatica (GIC a ADP)**: pick a grammar from the list or type it in the box, one line per
     variable, for example `S -> aSb | λ`. The left side must be a single variable. Press
     **Convertir a ADP**.
   - **Automata de pila (ADP a GIC a ADP)**: pick a pushdown automaton from the list. *ADP de partida y
     gramatica obtenida* shows the productions each transition contributes, the simplification and the
     resulting grammar, which is also copied to the editor and converted back into an automaton.
3. The *Correspondencia entre producciones y transiciones* table numbers and colors the initial
   transition, one transition per production, one per terminal and the exit transition. The canvas
   uses the same colors.
4. In *Comparacion de resultados por cadena*, type the strings separated by commas (λ is the empty
   string) and press **Comparar**. Each model answers *acepta* (accepts), *rechaza* (rejects) or
   *inconcluso* (inconclusive), and each row says whether the models agree, disagree, or remain
   undecided. **Guardar reporte** saves the report in `salidas/equivalencia/`. The **Poda segura**
   (safe pruning) checkbox decides the cases that left recursion would leave inconclusive.
5. To simulate, choose the automaton in *Automata en el lienzo y en la simulacion*, type a string and
   press **Iniciar**. Step forward or back with **◀ ▶**: the state, pending input, stack top, stack,
   the transition used with its number and color, the sentential form, and the leftmost derivation
   from the grammar parser are shown.

The **Pila** (Lab 6) and **Visualizar** (Lab 5) sections are still available.

### Running the tests

```bash
pytest -q
```

With Docker: `docker compose run --rm py311 pytest -q` (and `py312`, `py313`). On GitHub, the
**Actions** tab runs them with Python 3.11, 3.12 and 3.13 on every push.

The tests compare every model with the lists in `casos/practica7/`, which hold JFLAP's expected result
for each string. To see the report for one case or rewrite the `.jff` files:

```bash
python scripts/equivalencia.py lista6-368
python scripts/equivalencia.py --archivos
```

---

## Repository layout

```
.
├── README.md  DOCKER.md  requirements.txt  pytest.ini  main.py  pyproject.toml
├── .github/workflows/pruebas.yml     tests on Python 3.11, 3.12 and 3.13
├── entorno/                          Dockerfile and compose.yml
├── src/
│   ├── lenguajes.py  automata.py  formatos.py  conversiones.py  expresiones.py  ...
│   ├── automata_pila.py              pushdown automaton and .jff/.json files (no Flet)
│   ├── simulacion_pila.py            configurations and stack simulation (no Flet)
│   ├── gramatica_libre.py            grammars and Earley parser (no Flet)
│   ├── conversion_pila.py            CFG to PDA and PDA to CFG conversions (no Flet)
│   ├── comparacion.py                per-string results and report (no Flet)
│   ├── disposicion.py  dibujo.py     layout and canvas drawing
│   └── app.py                        user interface
├── tests/                            pytest tests
├── automatas/practica7/              Lab 7 pushdown automata (.jff)
├── gramaticas/practica7/             Lab 7 grammars (.txt and .jff)
├── casos/practica7/                  string lists with JFLAP's results
├── scripts/                          equivalencia.py, pila.py, gramaticas.py
├── docs/practica7/                   Lab 7 report
└── evidencias/practica7/             software and JFLAP screenshots
```

