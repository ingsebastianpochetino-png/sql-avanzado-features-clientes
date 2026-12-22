# SQL avanzado: features de clientes para Machine Learning

Ejercicio del módulo 8 del curso de Machine Learning. A partir de cuatro tablas relacionales, se calculan métricas por cliente (features) con SQL: gasto total, gasto por categoría, clientes activos y ranking por ciudad.

## Archivo

- `Ej_SQL_avanzado_modulo8.ipynb`: crea las tablas, carga los datos y ejecuta las consultas.

## Cómo ejecutarlo

1. Abrir el notebook en Google Colab.
2. Ir a **Entorno de ejecución → Reiniciar y ejecutar todo**.

Usa `sqlite3`, que ya viene con Python, así que no hay que instalar nada. La base se crea en memoria y se borra al cerrar la sesión.

Las consultas también funcionan en DuckDB, cambiando la conexión:

```python
import duckdb
conn = duckdb.connect(":memory:")
```

## Datos

Los datos son ficticios.

| Tabla | Columnas | Cada fila es |
|---|---|---|
| `clientes` | `id_cliente`, `nombre`, `ciudad`, `edad` | un cliente |
| `pedidos` | `id_pedido`, `id_cliente` | una compra |
| `productos` | `id_producto`, `nombre`, `categoria`, `precio` | un producto |
| `detalles_pedido` | `id_pedido`, `id_producto`, `cantidad` | un producto dentro de un pedido |

Relaciones:

- `clientes` → `pedidos` por `id_cliente`
- `pedidos` → `detalles_pedido` por `id_pedido`
- `productos` → `detalles_pedido` por `id_producto`

## Consultas

| Punto | Qué calcula | Cómo |
|---|---|---|
| 1. Valor del cliente (LTV) | Gasto total, con 0 para quien no compró | `LEFT JOIN` + `COALESCE(SUM(...), 0)` |
| 2. Métricas por categoría | `gasto_alimentos` y `gasto_tecnologia` | `SUM(CASE WHEN ... END)` |
| 3. Clientes activos | Más de 3 compras y gasto promedio por compra mayor a 50 | `COUNT(DISTINCT ...)` + `HAVING` |
| 4. Ranking | Puesto por gasto total dentro de cada ciudad | `DENSE_RANK() OVER (PARTITION BY ...)` |

El notebook incluye además dos consultas previas: los pedidos de cada cliente y la cantidad de pedidos por cliente.

## Resultados

| id | Cliente | Ciudad | Pedidos | Gasto total | Alimentos | Tecnología | Ranking en su ciudad |
|---|---|---|---|---|---|---|---|
| 1 | Sebastian | CABA | 2 | 120 | 20 | 100 | 1 |
| 2 | Agustina | La Pampa | 4 | 320 | 120 | 200 | 1 |
| 3 | Arturo | La Pampa | 4 | 260 | 110 | 150 | 2 |
| 4 | Sebastian | Chaco | 0 | 0 | 0 | 0 | 1 |

Clientes activos (punto 3): Agustina, con un promedio de 80 por compra, y Arturo, con 65.

## Aprendizajes

- Después de un `JOIN`, preguntarse qué representa cada fila antes de sumar o contar. Un pedido con dos productos ocupa dos filas, por eso se usa `COUNT(DISTINCT id_pedido)`.
- Toda columna del `SELECT` va en el `GROUP BY` o dentro de una agregación.
- `GROUP BY` junta filas; las funciones de ventana no.
