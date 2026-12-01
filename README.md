# RetailPro — Base de Datos y Consultas SQL (`Ventas_Tech_DB`)

## Contexto del Proyecto
El equipo de análisis y comercial de **RetailPro** necesita una base de datos relacional estructurada y consultas SQL claras para obtener métricas clave, rankings, clientes recurrentes, detección de clientes y productos sin movimiento y una vista base enriquecida para llevar luego a **Power BI**.

## Descripción del Repositorio y Base de Datos
- **Base de Datos:** `Ventas_Tech_DB` en **SQL Server**.
- **Modelo:** Relacional normalizado (3NF) con tablas maestras/dimensionales (`categorias`, `clientes`, `productos` y `territorios` en la extensión del modelo) y tabla de hechos (`ventas`).
- **Archivos SQL del repositorio:**
  1. `ventas_tech_db.sql`: creación de la base, tablas, claves primarias/foráneas, carga inicial de datos y validaciones.
  2. `m4_consultas_negocio.sql`: resumen mensual, ranking Top 5 de productos, clientes recurrentes (`HAVING`) y clasificación frente al promedio por producto (`WITH` + `CASE WHEN`), más hallazgos de cierre.
  3. `m5_consultas_joins.sql`: vista base enriquecida (`INNER JOIN`), clientes y productos sin ventas (`LEFT JOIN` + `WHERE ... IS NULL`) y consolidado por origen/período (`UNION ALL`), cada una con su hallazgo de negocio.

## Estructura y Contenido de los Scripts

### 1. Base de datos (`ventas_tech_db.sql`)
- Creación de `Ventas_Tech_DB` y definición de tablas (`categorias`, `clientes`, `productos`, `ventas` y extensión de `territorios` / segmentación).
- Carga de registros con columnas explicitadas, `SET IDENTITY_INSERT` y consultas `SELECT` de validación.

### 2. Consultas de negocio (`m4_consultas_negocio.sql`)
1. **Resumen Ejecutivo Mensual:** total facturado (`cantidad * precio_unitario`), cantidad de pedidos y ticket promedio agrupados por mes.
2. **Ranking Top 5 de Productos:** `TOP 5` por facturación total junto con unidades vendidas (`SUM(cantidad)`).
3. **Clientes Recurrentes:** clientes con más de un pedido mediante `GROUP BY` y `HAVING COUNT(*) > 1`.
4. **Rendimiento frente al Promedio (`WITH` + `CASE WHEN`):** compara el total facturado de cada producto contra el promedio de los totales por producto y etiqueta `'Por encima'` o `'Por debajo'`.
5. **Hallazgos de Cierre:** tres conclusiones cuantitativas basadas en los resultados.

### 3. Consultas con JOINs y consolidación (`m5_consultas_joins.sql`)
1. **Vista Base del Proyecto (`INNER JOIN`):** cruza `ventas` con `clientes`, `territorios`, `productos` y `categorias` para contar con una tabla base enriquecida para Power BI.
2. **Clientes sin Ventas (`LEFT JOIN`):** detecta clientes registrados sin compras (`WHERE ... IS NULL`) para acciones de CRM.
3. **Productos sin Ventas (`LEFT JOIN`):** detecta artículos del catálogo sin movimiento (`WHERE ... IS NULL`) para revisión de Producto.
4. **Consolidado (`UNION ALL`):** une dos bloques de ventas con una columna literal identificadora y agrupa el total por origen sin eliminar filas.

## Motor y Ejecución en SSMS
- **Motor Utilizado:** Microsoft SQL Server (SQL Server Management Studio / SSMS).
- **Orden y pasos de ejecución:**
  1. Abrí `ventas_tech_db.sql` en **SSMS**, conectate a tu instancia de SQL Server y ejecutá el script completo (**F5**) para crear la base, las tablas y cargar los datos.
  2. Abrí `m4_consultas_negocio.sql`, asegurate de estar en el contexto de `Ventas_Tech_DB` y ejecutalo (**F5**) para revisar las métricas y hallazgos.
  3. Abrí `m5_consultas_joins.sql`, verificá el contexto de `Ventas_Tech_DB` y ejecutalo (**F5**) para obtener la vista enriquecida, los casos sin ventas y el consolidado.
