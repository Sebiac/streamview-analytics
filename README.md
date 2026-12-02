# StreamView Analytics · Optimización del Catálogo (2010–2025)

**Evaluación Final Transversal (ADY1104 · Visualización de Datos · Duoc UC)**  
**Autores:** Sebastián Álvarez y Álvaro Sepúlveda  
**Docente:** Jorge Alberto Castro Silvestre  

Este proyecto analiza **31.991 títulos únicos** (16.000 películas y 15.991 series, periodo 2010–2025) bajo la premisa de que la **valoración sostenida del público** (`nota ≥ 7,5` con `≥ 50 votos`) respalda la retención mensual de suscriptores y orienta una asignación de presupuesto más eficiente.

---

## Estructura del Repositorio

```text
streamview-analytics/
├── data/
│   ├── netflix_movies_detailed_up_to_2025.csv
│   └── netflix_tv_shows_detailed_up_to_2025.csv
├── notebooks/
│   └── StreamView_Analytics_Colab.ipynb
├── dashboard/
│   └── dashboard_ejecutivo.html
├── images/
│   └── fig01..fig06 y capturas de las 4 pestañas
├── src/
│   └── make_figures.py
├── docs/
│   ├── Informe_Ejecutivo_StreamView.pdf
│   └── StreamView_Presentacion_Ejecutiva.pdf
└── README.md
```

---

## Cómo Ejecutar `StreamView_Analytics_Colab.ipynb` en Google Colab

1. Ingresa a [colab.research.google.com](https://colab.research.google.com) y ve a **Archivo → Subir cuaderno** para cargar `notebooks/StreamView_Analytics_Colab.ipynb`.
2. Ten disponibles ambos CSV originales:
   - `netflix_movies_detailed_up_to_2025.csv`
   - `netflix_tv_shows_detailed_up_to_2025.csv`
3. Ejecuta **Entorno de ejecución → Ejecutar todas** (o ejecuta las celdas en orden secuencial).
4. Si los archivos CSV no están presentes en el entorno, la celda de carga abrirá el selector `files.upload()` para subirlos.
5. Verifica que la celda de carga imprima `Total de títulos únicos cargados en el catálogo: 31.991` (16.000 películas y 15.991 series).
6. Revisa la salida de la celda de auditoría (cobertura del umbral de `≥ 50 votos`, correlaciones de Spearman en películas y comparación entre *Thriller/Terror* y *Animación/Familia/Aventura*).
7. La celda de construcción genera `dashboard_ejecutivo.html` (con **4 pestañas**: *Panorama Estratégico*, *Géneros*, *Origen e Idioma* y *Presupuesto*) y la última celda inicia su descarga automática en Colab.
8. Abre `dashboard_ejecutivo.html` en tu navegador (requiere conexión a internet para cargar Plotly desde el CDN).

---

## Ejecución Local en Jupyter y Regeneración de Figuras

```bash
pip install -r requirements.txt
jupyter notebook notebooks/StreamView_Analytics_Colab.ipynb
python src/make_figures.py
```

Notas operativas:
- Ejecuta las celdas en orden porque la generación del dashboard depende del DataFrame `df` creado en la celda de carga.
- En Google Colab, los archivos creados en el sistema de archivos temporal se pierden al cerrar la sesión; descarga `dashboard_ejecutivo.html` antes de salir.
- Usa el botón **«Usar umbral confiable (≥ 50 votos)»** en el dashboard para mitigar el sesgo de supervivencia (especialmente en series, donde solo ~20% llega a 50 votos frente a ~76% en películas).

---

## Decisiones Metodológicas Clave

- **Limpieza y deduplicación:** Se eliminan `rating` (idéntica a `vote_average`) y `duration`, se deduplica por `type + show_id` (31.991 títulos únicos) y se convierten a `NaN` los valores `0` en `budget` y `revenue`.
- **Métrica anti-sesgo:** La **tasa de éxito por título adquirido** mide el porcentaje de títulos con `nota ≥ 7,5` y `≥ 50 votos` sobre *todos* los títulos del segmento analizado, evitando el sesgo de supervivencia al evaluar decisiones de catálogo.
- **Alcance y validación:** Dado que el dataset público no incluye cancelaciones ni horas vistas internas, el vínculo entre valoración sostenida y retención mensual se trata como premisa a comprobar mediante un piloto de 2 trimestres con grupo de control.