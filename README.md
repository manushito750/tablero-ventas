# Tablero de ventas

Tablero comercial de una sola página (HTML, CSS y JavaScript, sin compilación) con datos ficticios.

## Qué hace la versión 1
- **Indicadores**: ventas ganadas, ticket promedio, tasa de cierre, pipeline abierto y avance del mes frente a la meta.
- **Gráficos**: ventas por mes contra la meta, mix por producto y ventas por vendedor.
- **Datos**: agregar ventas con un formulario, cargar un CSV (plantilla incluida), exportar y restablecer los datos de ejemplo. Todo se guarda en el navegador (`localStorage`).
- **Acción con resultado útil**: el botón *Generar análisis* produce resumen, proyección del próximo mes (regresión lineal sobre 6 meses), brecha frente a la meta, oportunidades estancadas, concentración de clientes y acciones sugeridas.

## Cómo ejecutarlo
Abre `index.html` en el navegador, o sirve la carpeta: `python3 -m http.server 8000`.

## Publicarlo en GitHub
```bash
git init && git add . && git commit -m "Tablero de ventas v1"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/tablero-ventas.git
git push -u origin main
```
Luego, en el repositorio: **Settings → Pages → Deploy from a branch → main / (root)**.

## Mejorar con Codex
Abre el repositorio en Codex (CLI, IDE o web). Codex lee `AGENTS.md` automáticamente. Prompts sugeridos:
1. "Agrega un filtro por rango de fechas y un gráfico del embudo por estado. Actualiza las pruebas manuales."
2. "Crea un backend mínimo (Node + SQLite) con endpoints REST para ventas y migra el almacenamiento desde localStorage."
3. "Agrega un endpoint `/api/analisis` que llame a un modelo de lenguaje con la clave en variable de entorno y devuelva el plan de acción; el navegador nunca debe ver la clave."
4. "Agrega autenticación y roles (gerente ve todo, vendedor solo lo suyo)."

## Seguridad
- El contenido ingresado por el usuario se escapa antes de mostrarse (prevención de XSS).
- La exportación CSV neutraliza fórmulas (`=`, `+`, `-`, `@`).
- La carga de CSV valida columnas, fechas, montos y estados, y limita tamaño (2 MB) y filas (5.000).
- Incluye una política CSP restrictiva. No hay claves ni servidores en esta versión.
