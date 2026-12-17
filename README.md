# ¿Dónde hay futuro laboral en Argentina?

Proyecto final del curso de **Data Analysis con Python** (módulo 6). Análisis de datos sobre empleo privado formal y dinámica poblacional en las provincias argentinas.

## Introducción

Este proyecto arranca con un video de Salvador Di Stéfano que me quedó dando vueltas. En resumen decía esto: él vive en Rosario pero se mueve a trabajar a Capital y a Trenque Lauquen porque en Rosario no consigue laburo, y que mucha gente va a tener que hacer lo mismo. Que ya no es tan común nacer, estudiar y trabajar toda la vida en el mismo lugar, y que probablemente toque moverse a provincias como Neuquén, Bahía Blanca, Mendoza o San Juan a buscar trabajo.

Eso me generó una duda concreta: ¿qué hay de cierto en los datos? ¿qué provincias están creando empleo privado formal y cuáles se están achicando? ¿y cuáles además crecieron en población más (o menos) que el promedio del país?

La idea del trabajo es salir a buscar datos públicos, cruzarlos y dejar una foto lo más clara y honesta posible para alguien que está pensando en mudarse por trabajo, sin vender humo.

## Pregunta

> ¿Qué provincias de Argentina combinan más posibilidades de empleo privado formal y crecimiento poblacional?

Sub-preguntas: dónde crece/cae el empleo registrado (mar-2023 vs. mar-2026), dónde crece la población y cuál es la densidad de empleo formal (puestos cada 1.000 hab.), qué provincias combinan ambas cosas y qué rubros empujan en las mejor posicionadas.

## Audiencia y rol

Informe pensado como **consultor freelance** para una audiencia no técnica (personas/orientadores que evalúan mudarse de provincia). Las conclusiones priorizan la decisión práctica; el detalle técnico está en el notebook.

## Fuentes de datos

Detalle completo (links, licencia, fecha de descarga) en [`fuentes.md`](fuentes.md).

- **Fuente principal — OEDE (Ministerio de Trabajo / argentina.gob.ar):** empleo asalariado privado registrado por departamento, sector y mes (2019-01 a 2026-03, ~280.000 filas). De acá salen el empleo, su variación y los rubros.
- **Complemento — INDEC, Censo 2010 y 2022:** población por provincia (2022: resultados provisionales). Sirve para la densidad de empleo y el crecimiento poblacional.
- **RIGI (opcional, contexto):** proyectos aprobados (inversión declarada), una sola slide.

> Los CSV crudos son pesados y **no se versionan** en el repo (ver `.gitignore`). Se descargan desde los links de [`fuentes.md`](fuentes.md) en `data/raw/`.

## Qué hay en este repo

```
proyecto-final/
├── README.md
├── fuentes.md         # links, licencias y fechas de descarga
├── notebook.ipynb     # limpieza + EDA + KPIs + visuales + conclusiones
├── data/
│   ├── raw/           # datos crudos (no commiteados; descargar con fuentes.md)
│   └── processed/     # tablas limpias generadas por el notebook
└── docs/index.html    # presentación 5–10 min en HTML/CSS (sin código), publicada con GitHub Pages
```

## Presentación

La presentación es una página web (`docs/index.html`): se abre en el navegador y se pasa con las flechas ← → (tecla `F` para pantalla completa). Una vez publicado el repo, se ve en GitHub Pages (Settings → Pages → rama `main`, carpeta `/docs`).

El video de la slide 3 se reproduce desde `docs/video.mp4` (archivo local, ignorado por git porque es contenido de terceros). Si no está, la slide muestra un cuadro fijo; para publicarlo, definí `VIDEO_URL` en `docs/index.html` con un link no listado.

## Cómo correr el notebook

Requisitos: Python 3.10+.

```bash
# 1. (opcional) crear entorno
python -m venv .venv
source .venv/bin/activate

# 2. instalar dependencias
pip install pandas matplotlib seaborn jupyter

# 3. descargar el archivo de OEDE en data/raw/ (ver fuentes.md).
#    Las tablas de población ya están en data/processed/.

# 4. abrir el notebook
jupyter notebook notebook.ipynb
```

Ejecutar las celdas en orden. El notebook lee el empleo de `data/raw/` y la población de `data/processed/`, y guarda la tabla por provincia en `data/processed/panel_provincias.csv`.

## Alcance y limitaciones

- Se analiza **empleo asalariado privado registrado** (puestos ocupados): no incluye informalidad, empleo público ni vacantes disponibles.
- "Posibilidades laborales" se usa como proxy de creación y densidad de empleo formal, no como oferta de puestos.
- El crecimiento poblacional mezcla migración, natalidad y estructura de edad; no es solo atractivo laboral.
- Las ventanas temporales difieren según la fuente (empleo 2023–2026; censo 2010–2022): se muestran dos fotos, no una relación causa-efecto.
- Todas las provincias ganaron población entre 2010 y 2022, por eso el crecimiento poblacional se compara contra el promedio del país (14,8%).
- Asociación ≠ causalidad. Crecimiento pasado no garantiza crecimiento futuro.

## Licencia de los datos

Cada fuente mantiene su propia licencia/términos de uso (ver [`fuentes.md`](fuentes.md)). El análisis de este repo es de uso educativo.

## Autoría

Trabajo realizado por Nazareno David Susunday. Análisis, interpretación y conclusiones propias.
