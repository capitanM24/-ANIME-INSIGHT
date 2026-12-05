# Anime Insight — Prototipo local sin API

## Ejecutar
Abre `index.html` desde un servidor estático o publica el contenido en GitHub Pages. No requiere Node.js, npm, backend, claves ni llamadas a APIs.

## Archivos
- `index.html`: interfaz.
- `styles.css`: diseño adaptable.
- `app.js`: filtros, gráficos, indicadores y exportación CSV.
- `data.json`: catálogo y métricas locales.
- `assets/posters/`: portadas vectoriales ilustrativas locales.

## Importante sobre los datos
Los valores de calificación, miembros, favoritos y usuarios que calificaron incluidos en `data.json` son **simulados**. Se incorporaron para que la tabla, los gráficos, los filtros y la exportación CSV funcionen sin servicios externos. No son cifras oficiales de MyAnimeList y no deben presentarse como resultados empíricos. Para el informe académico, reemplázalos por una base recopilada y documentada con fecha, fuente y método de extracción.

Las portadas SVG son diseños vectoriales ilustrativos creados para este prototipo; no son pósteres oficiales ni reproducen el arte promocional de las series. Se almacenan localmente y no requieren conexión.

## Indicadores
- `score`: calificación de demostración en escala 0–10.
- `members`: miembros simulados.
- `favorites`: favoritos simulados.
- `scored_by`: usuarios que calificaron, simulados.

Los gráficos y promedios son descriptivos de la muestra de prueba. No predicen éxito, ventas, ingresos ni audiencia real. `members` no equivale a visualizaciones.

## Publicar en GitHub Pages
Sube todos los archivos y carpetas a la raíz del repositorio. En Settings → Pages, selecciona Deploy from a branch, `main` y `/(root)`.

## Referencias para recopilar datos reales
- https://myanimelist.net/
- https://aja.gr.jp/english/japan-anime-data
