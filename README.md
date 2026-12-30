# TA-IC-02 — NewSQL frente a NoSQL

Investigación individual de Aplicaciones Distribuidas (UTEQ, SPA 2026–2027, paralelo A). Compara **CockroachDB** (NewSQL) y **Apache Cassandra** (NoSQL) y justifica cuál se usaría en el PFC Revisión Técnica Vehicular.

- **Estudiante:** Allison Michelle Mera Jumbo
- **Docente:** Dr. Gleiston Cicerón Guerrero Ulloa

## Contenido

| Archivo | Descripción |
|---|---|
| `main.pdf` | Documento compilado |
| `main.tex` | Fuente del documento |
| `referencias.bib` | Referencias en formato IEEE (biblatex) |

## Compilación

### En Overleaf

1. Descargar el repositorio como ZIP (**Code → Download ZIP**).
2. En Overleaf, elegir **New Project → Upload Project** y subir el ZIP.
3. Usar el compilador **pdfLaTeX** con `main.tex` como documento principal y pulsar **Recompile**.

### En local

Requiere TeX Live o MiKTeX con `biblatex`, `biblatex-ieee` y `biber`.

```bash
latexmk -pdf main.tex
```

Sin `latexmk`:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

## Uso de inteligencia artificial

La declaración está en la sección 4 del documento.
