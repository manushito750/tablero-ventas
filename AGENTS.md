# Instrucciones para Codex

## Proyecto
Tablero de ventas en español (Perú, moneda S/). Versión 1: un solo `index.html` sin build. Datos ficticios.

## Reglas
- Mantén la interfaz en español, con textos claros orientados al usuario de negocio.
- Todo texto que venga del usuario o de un CSV se escapa con `esc()` antes de usar `innerHTML`.
- No pongas claves de API ni secretos en el código del navegador. Si se agrega IA, va detrás de un backend.
- Al agregar librerías, fija la versión exacta y respeta la CSP del `<meta>`; actualízala si cambia un origen.
- Conserva soporte para modo oscuro, teclado (foco visible) y pantallas móviles.
- Si agregas un backend, usa consultas parametrizadas y valida la entrada en el servidor.

## Verificación antes de cada commit
1. Abre la página sin errores en la consola.
2. Agrega una venta, elimínala, importa la plantilla CSV y un CSV con filas inválidas.
3. Cambia filtros y meta; confirma que KPIs, gráficos y análisis se actualizan.
4. Prueba un cliente con texto como `<img src=x onerror=alert(1)>`: debe mostrarse como texto.

## Pendientes sugeridos
Filtro por fechas, embudo por etapa, backend con base de datos, autenticación y roles, análisis con LLM vía servidor.
