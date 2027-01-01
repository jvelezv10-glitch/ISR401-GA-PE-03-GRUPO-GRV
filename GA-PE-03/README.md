# GA-PE-03: especificación de requisitos de software

Práctica experimental de la unidad 3 de Ingeniería de Requerimientos (ISR-401), paralelo B, UTEQ.
Sistema: PVIA, plataforma de ventas con módulo de recomendación para establecimientos de suministros eléctricos de Quevedo.

Grupo GRV:

- Gilces Carranza José Ignacio
- Robinson Espinoza Jeanpierre
- Vélez Vinces Jostin Gustavo

## Archivos

- `main.tex`: archivo principal.
- `secciones/`: capítulos del documento.
- `figuras/`: logos de la carátula y fuentes editables de los DFD en TikZ (`dfd-0.tex` y `dfd-1.tex`).
- `referencias.bib`: referencias.

## Cómo compilar

- Compilador: pdfLaTeX y BibTeX, con TeX Live, MiKTeX u Overleaf.
- Archivo principal: `main.tex`.
- Dependencias: paquetes incluidos en la instalación completa de TeX Live o MiKTeX.

Desde la carpeta `GA-PE-03/`:

```bash
pdflatex main
bibtex main
pdflatex main
pdflatex main
```
