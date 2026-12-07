# Pruebas del tablero de ventas

Registro de las pruebas realizadas sobre el tablero, con datos ficticios.

- **Fecha de las pruebas:** 7 de diciembre de 2026.
- **Versiones evaluadas:**
  - v1: primera versión.
  - v2: primera mejora de Codex (metas por vendedor, filtro de fechas, embudo).
  - v3: segunda mejora de Codex (reparto de metas, proyección independiente del rango de fechas, detalle de errores de CSV).
  - v4: tercera mejora de Codex (foco al editar metas, mensaje "Sin datos", texto del indicador). **Es la versión final.**
- **Método:** navegador Chromium automatizado (Playwright) abriendo `index.html`, con Chart.js cargado localmente.
- **Datos:** 130 ventas de ejemplo generadas con una semilla fija. Las fechas se generan en relación con el día actual, así que los montos de este documento valen para el 7-dic-2026. En otra fecha cambian los montos, pero las reglas esperadas son las mismas.
- **Meta inicial del equipo:** S/ 160,000 mensuales, repartida en 4 vendedores (S/ 40,000 cada uno).

## Revisión de la v1 y mejoras solicitadas

Al revisar la v1 se observó:

1. La meta del equipo se comparaba con la vista de un solo vendedor (Ana Torres aparecía con 44% de la meta, cuando era una persona de cuatro).
2. La proyección podía apuntar a un mes pasado (Diego Salas: "Proyección de Nov" estando en diciembre).
3. Con meta 0 el texto mostraba "Infinity%".
4. Los errores de importación de CSV no indicaban fila ni motivo.

**Ronda 1:** metas por vendedor, meta de la vista coherente con los filtros, proyección siempre del mes en curso y manejo de meta en 0.

**Ronda 2:** reparto correcto al aparecer vendedores nuevos, conservar metas manuales al cambiar la meta del equipo, meta y proyección independientes del rango de fechas, mínimo de datos para proyectar y detalle de errores en la importación de CSV.

**Ronda 3:** conservar el foco al editar metas, mostrar "Sin datos" cuando los filtros no devuelven operaciones y corregir el texto del indicador "Mes en curso".

## Prueba 1: caso de uso habitual

**Datos:** los datos de ejemplo, más una venta nueva con estos valores: fecha 2026-12-05, cliente Cliente Prueba SAC, vendedor Ana Torres, región Lima, producto Consultoría, monto S/ 15,000, estado Ganada. Después se filtró por Ana Torres y se generó el análisis.

**Esperado:**
- Las ventas ganadas y el mes en curso suben exactamente S/ 15,000.
- Con el filtro de Ana, el avance se compara con su meta individual (S/ 40,000).
- El análisis se genera sin errores.

| Medida | Antes | Después |
|---|---|---|
| Ventas ganadas | S/ 1,569,800 (90 operaciones) | S/ 1,584,800 (91 operaciones) |
| Mes en curso (equipo) | S/ 13,700 (9% de la meta del equipo, S/ 160,000) | S/ 28,700 (18%) |
| Mes en curso (Ana) | S/ 9,500 | S/ 24,500 |

**Resultado v1:** aprobada en las sumas. Con el filtro de Ana, el avance se comparaba con la meta del equipo (6% en vez de 24%).

**Resultado v4 (final):** aprobada. Ana muestra 61% de su meta de S/ 40,000 y proyección de S/ 70,613 (177%). Los cuatro gráficos se dibujan y el embudo coincide con los indicadores. No hubo errores de JavaScript.

## Prueba 2: datos vacíos o inválidos

| Datos usados | Esperado | Resultado v1 | Resultado v4 (final) |
|---|---|---|---|
| CSV vacío | Rechazo con mensaje claro | Correcto | Correcto |
| CSV solo con encabezado | Mensaje "sin filas de datos" | Decía "vacío" | "El archivo no contiene filas de datos" |
| CSV sin columnas obligatorias | Lista de columnas faltantes | Correcto | Correcto |
| 6 filas inválidas (fecha 2026-13-45, monto -50, monto "abc", estado "Pendiente", fecha 10/01/2026, campo vacío) | Ninguna se importa y se explica por qué | No se importaron, sin detalle | No se importaron; muestra "Fila 2: fecha inválida; Fila 3: monto inválido…" y "y 1 más" |
| CSV con una línea en blanco y una fila con monto 0 | Importa las válidas e informa la inválida | No probado | 2 importadas; "Fila 4: monto inválido" (la línea en blanco se cuenta bien) |
| Formulario con monto 0 y cliente en blanco | No guarda la venta | No guardó | No guardó |
| Vendedor V1 con región R2 (sin operaciones) | Mensaje de "sin datos" | Correcto | "Sin datos con los filtros actuales" (en v3 mostraba un análisis lleno de ceros) |
| Meta en 0 | Sin textos absurdos | "Infinity%" | "Falta definir la meta" |
| CSV de 2 filas (2 meses de historia) | No proyectar | Proyectaba S/ 1,800 | "Datos insuficientes para proyectar" |
| Cliente `<img src=x onerror=alert(1)>` y vendedor `<b>Hack</b>` | Se muestran como texto | Correcto | Correcto, sin alertas |

**Resultado:** aprobada en seguridad y robustez. No se aceptaron datos inválidos y no hubo errores de JavaScript.

## Prueba 3: las mejoras solicitadas

**Datos:** los datos de ejemplo recién cargados, filtros por vendedor, región, producto y fechas, y cambios de metas.

### Metas y proyección (rondas 1 y 2)

| Caso | Esperado | Resultado v1 | Resultado v4 (final) |
|---|---|---|---|
| Sin filtro | 9% de S/ 160,000 | 9% | 9% |
| Ana Torres | Meta S/ 40,000; mes en curso 24%; proyección 177% | 6% y 44% (contra S/ 160,000) | 24% y 177% |
| Luis Vargas | Proyección 213% de S/ 40,000 | 53% | 213% |
| Carla Ríos | Proyección 123% de S/ 40,000 | 31% | 123% |
| Diego Salas | Mes "Dic"; referencia del promedio de 3 meses | "Proyección de Nov" | "Referencia para Dic 2026: S/ 5,667" |
| Filtro de región o producto | "Meta no disponible con este filtro" | Comparaba con la meta del equipo | Mensaje correcto |
| "Desde 05-dic" sin vendedor | Meta de la vista S/ 160,000 | No aplicaba | S/ 160,000 (en v2 daba S/ 80,000) |
| Proyección con rango de fechas (ninguno, "Desde 01-dic", "Nov 2026") | La misma en los tres casos | No aplicaba | S/ 185,653 (116%) en los tres (en v2 daba S/ 0) |
| Meta del equipo S/ 200,000 y un vendedor nuevo (Sofía Nuñez) | Suma S/ 200,000 | No aplicaba | S/ 40,000 × 5 = S/ 200,000 (en v2 sumaba S/ 240,000) |
| Ana = S/ 70,000 y meta del equipo S/ 250,000 | Ana se conserva; el resto se reparte | No aplicaba | Ana S/ 70,000, otros S/ 45,000, suma S/ 250,000 (en v2 se perdía la meta de Ana) |
| Meta manual que excede la meta del equipo (Carla = S/ 400,000) | Se rechaza con aviso | No aplicaba | Rechazada con mensaje |
| Meta del equipo S/ 50,000 (menor que lo manual) | Se rechaza con aviso | No aplicaba | Rechazada; la meta queda en S/ 250,000 |
| Recargar la página | Se conservan las metas manuales | No aplicaba | Conservadas |
| Botón "Restablecer metas" | Reparto en partes iguales | No aplicaba | S/ 50,000 × 5 |

### Usabilidad y mensajes (ronda 3)

| Caso | Esperado | Resultado v3 | Resultado v4 (final) |
|---|---|---|---|
| Escribir una meta y presionar Tab, tres veces seguidas | El cursor pasa a la siguiente meta | El cursor iba al final de la página | Pasa de la meta 1 a la 2, a la 3 y a la 4; los valores se guardan (S/ 60,000, 30,000, 20,000 y 50,000, suma S/ 160,000) |
| Editar la meta del equipo (S/ 220,000) y hacer clic en una meta individual | El clic entra al campo | El clic no entraba | El campo recibe el foco y la meta del equipo conserva S/ 220,000 |
| Filtros sin operaciones (Ana Torres, región Norte, fecha desde 2030) | "Sin datos con los filtros actuales" | Análisis con ceros | Mensaje correcto |
| Rango de fechas invertido (desde 31-dic, hasta 01-dic) | "Sin datos con los filtros actuales" | Análisis con ceros | Mensaje correcto |
| Indicador "Mes en curso", todos los vendedores | "de la meta del equipo" | "de la meta total" | "6% de la meta del equipo (S/ 220,000)" |
| Indicador "Mes en curso", un vendedor | "de la meta" | "de la meta total" | "0% de la meta (S/ 110,000)" |
| Vendedor nuevo tras editar metas | El panel se redibuja y sigue funcionando | Correcto | Las 5 metas suman S/ 220,000; editar a Sofía a S/ 10,000 deja a Luis en S/ 100,000 |
| Botón "Restablecer metas" y luego "Restablecer datos de ejemplo" | Reparto en partes iguales y edición posterior sin problemas | Correcto | 5 × S/ 44,000; con datos de ejemplo 4 × S/ 40,000; editar a Carla en S/ 55,000 deja a los demás en S/ 35,000 |

**Resultado:** aprobada en v4. En v1 fallaba toda la coherencia entre meta, proyección y filtros. Los defectos de v2 y v3 quedaron corregidos y no hubo errores de JavaScript.

## Observaciones menores (no bloquean)

1. **Última meta automática.** Cuando solo queda un vendedor con meta automática, su campo solo acepta un valor que haga que las metas sumen exactamente la meta del equipo. Si no, se rechaza con aviso. Es coherente con la regla del reparto, pero puede sorprender.
2. **Rango de fechas y mes en curso.** Si el rango de fechas no incluye el mes actual, el indicador "Mes en curso" muestra S/ 0 y 0%.
3. **Tendencia lineal.** Para vendedores con ventas irregulares, la tendencia lineal puede dar S/ 0. En ese caso la aplicación muestra el promedio de los últimos 3 meses como referencia y no lo compara con la meta.

## Cómo repetir las pruebas manualmente

1. Abre `index.html` en el navegador y pulsa "Restablecer datos de ejemplo" (dos veces, para confirmar).
2. **Prueba 1:** agrega la venta de ejemplo con el formulario, filtra por Ana Torres y pulsa "Generar análisis".
3. **Prueba 2:** descarga la plantilla, modifícala con filas inválidas (fechas mal escritas, montos negativos, estados desconocidos) y súbela con "Cargar archivo CSV".
4. **Prueba 3:** cambia la meta del equipo, edita una meta de vendedor y avanza con Tab a la siguiente, agrega una venta con un vendedor nuevo y prueba los filtros de fechas, región y producto, incluyendo combinaciones sin resultados.
