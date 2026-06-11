# Base de Datos y SQL (con SYSINECOLARA)

> **Objetivo:** Aprender SQL usando las consultas reales del proyecto. Desde SELECT básico hasta transacciones y soft delete.

---

## 1. ¿Qué es una Base de Datos Relacional?

Una BD relacional guarda datos en **tablas** (como hojas de Excel) que se conectan entre sí.

```
Tabla: plantas
┌──────────┬──────────────┬────────────────┬────────────┐
│ id_planta │ nombre_comun │ nombre_tecnico │ id_especie │
├──────────┼──────────────┼────────────────┼────────────┤
│    1     │    Rosa      │  Rosa gallica  │     1      │
│    2     │   Cactus     │  Cactaceae sp  │     2      │
└──────────┴──────────────┴────────────────┴────────────┘

Tabla: especie
┌─────────────┬──────────────────┐
│ id_especie  │ nombre_especie    │
├─────────────┼──────────────────┤
│      1      │ Rosácea          │
│      2      │ Cactácea         │
└─────────────┴──────────────────┘
```

**SYSINECOLARA tiene 2 BASES DE DATOS:**
1. `sysinescolara` — Datos del vivero (plantas, lotes, compras, ventas...)
2. `SysInescolara-Seguridad` — Usuarios, roles, permisos, auditoría

---

## 2. SELECT — Leer Datos

### El SELECT más básico (de `Plant.php`):
```sql
SELECT COUNT(*) FROM plantas WHERE activo = 1
```
Esto cuenta cuántas plantas activas hay. El `*` significa "todo".

### SELECT con columnas específicas (`DashboardData.php`):
```sql
SELECT e.nombre_especie AS label, COUNT(p.id_planta) AS value
FROM especie e
LEFT JOIN plantas p ON p.id_especie = e.id_especie AND p.activo = 1
WHERE e.activo = 1
GROUP BY e.id_especie, e.nombre_especie
ORDER BY value DESC
LIMIT 10
```

**Cláusulas SQL una por una:**
| Palabra | Significado | Ejemplo |
|---------|-------------|---------|
| `SELECT` | Qué columnas quiero ver | `SELECT nombre_comun` |
| `FROM` | De qué tabla | `FROM plantas` |
| `WHERE` | Filtro (condición) | `WHERE activo = 1` |
| `JOIN` | Unir con otra tabla | `LEFT JOIN especie ON ...` |
| `GROUP BY` | Agrupar filas iguales | `GROUP BY especie` |
| `ORDER BY` | Ordenar resultados | `ORDER BY nombre ASC` |
| `LIMIT` | Máximo de filas | `LIMIT 10` |
| `AS` | Alias (renombrar columna) | `COUNT(*) AS total` |

---

## 3. WHERE — Filtrar Datos

```sql
-- Filtro simple:
SELECT * FROM plantas WHERE activo = 1

-- Filtro con AND:
SELECT * FROM lote 
WHERE cantidad_actual < 20 AND activo = 1

-- Filtro con LIKE (búsqueda por texto):
SELECT * FROM clientes WHERE nombre_cliente LIKE '%Rosa%'
-- El % significa "cualquier texto antes/después"

-- Filtro con IN (varios valores):
SELECT * FROM asignar_tarea 
WHERE estatus_tarea IN ('pendiente', 'en_progreso')
```

---

## 4. JOIN — Unir Tablas

### LEFT JOIN (de `Plant.php:getAll()`):
```sql
SELECT p.nombre_comun, e.nombre_especie AS especie_nombre
FROM plantas p
LEFT JOIN especie e ON p.id_especie = e.id_especie AND e.activo = 1
WHERE p.activo = 1
```

**Visual:**
```
plantas (p)                     especie (e)
┌──────────┬──────────────┐    ┌─────────────┬──────────────────┐
│ id_planta │ id_especie   │    │ id_especie  │ nombre_especie    │
│    1     │      1       │←──→│      1      │ Rosácea          │
│    2     │      2       │←──→│      2      │ Cactácea         │
│    3     │    NULL      │    └─────────────┴──────────────────┘
│          │              │         ↑
│          │              │    LEFT JOIN: aunque no tenga especie,
│          │              │    igual aparece la planta (con NULL)
```

**Diferencia entre JOINs:**
| Tipo | ¿Qué incluye? |
|------|---------------|
| `INNER JOIN` | Solo filas que coinciden en AMBAS tablas |
| `LEFT JOIN` | TODAS las filas de la izquierda + las que coinciden de la derecha |
| `RIGHT JOIN` | TODAS las filas de la derecha + las que coinciden de la izquierda |

> En SYSINECOLARA se usa casi siempre `LEFT JOIN` para no perder datos aunque la relación sea opcional.

---

## 5. Subconsultas (Consultas dentro de consultas)

### De `Plant.php:getAll()` — obtener precio vigente:
```sql
SELECT p.*,
    (SELECT cp.precio_final_sugerido
     FROM calculo_precio cp
     JOIN lote l ON cp.id_lote = l.id_lote
     WHERE l.id_planta = p.id_planta
     ORDER BY cp.fecha_calculo DESC
     LIMIT 1) AS precio_vigente
FROM plantas p
```

Esto es como un JOIN, pero la subconsulta retorna UN SOLO VALOR por cada fila. Se usa cuando el JOIN sería muy complejo.

---

## 6. INSERT — Crear Datos

### De `Plant.php:add()`:
```sql
INSERT INTO plantas (nombre_comun, nombre_tecnico, id_especie, imagen)
VALUES (:nombre_comun, :nombre_tecnico, :id_especie, :imagen)
```

En PHP se ejecuta con parámetros:
```php
$stmt = $db->prepare("INSERT INTO plantas (...) VALUES (...)");
$stmt->execute([
    ':nombre_comun' => 'Rosa',
    ':nombre_tecnico' => 'Rosa gallica',
    ':id_especie' => 1,
    ':imagen' => 'uploads/rosa.jpg',
]);
```

---

## 7. UPDATE — Actualizar Datos

### De `Plant.php:update()`:
```sql
UPDATE plantas 
SET nombre_comun = :nombre_comun, 
    nombre_tecnico = :nombre_tecnico, 
    id_especie = :id_especie, 
    imagen = :imagen 
WHERE id_planta = :id
```

**¡SIEMPRE usa WHERE en UPDATE!** Sin WHERE, actualizarías TODAS las filas.

---

## 8. DELETE vs Soft Delete

### DELETE real (físico):
```sql
DELETE FROM calculo_precio WHERE id_calculo = 5
```
El registro **desaparece**. No hay forma de recuperarlo.

### Soft Delete (lógico) — cómo lo hace SYSINECOLARA:
```sql
-- En vez de borrar, se marcan como inactivos:
UPDATE plantas SET activo = 0 WHERE id_planta = :id

-- Y en las consultas, solo se traen los activos:
SELECT * FROM plantas WHERE activo = 1
```

**Ventajas del Soft Delete:**
- Puedes restaurar: `UPDATE plantas SET activo = 1 WHERE id = 5`
- No se pierden referencias (FKs)
- Historial completo

**Código real en `Plant.php`:**
```php
public function delete(int $id): bool
{
    // Soft delete: UPDATE, no DELETE
    $stmt = $this->db->prepare("UPDATE plantas SET activo = 0 WHERE id_planta = :id");
    return $stmt->execute([':id' => $id]);
}

public function restore(int $id): bool
{
    // Restaurar: reactivar
    $stmt = $this->db->prepare("UPDATE plantas SET activo = 1 WHERE id_planta = :id");
    return $stmt->execute([':id' => $id]);
}
```

**Modelos con soft delete (11):** Plant, Species, Supplies, Tool, Batch, Supplier, Employee, Client, Location, UnidadMedida, Task

---

## 9. Llaves Primarias y Foráneas

### Llave Primaria (PK) — identifica cada fila:
```sql
CREATE TABLE plantas (
    id_planta INT AUTO_INCREMENT PRIMARY KEY,
    -- Cada planta tiene un id_planta ÚNICO
    -- AUTO_INCREMENT: se genera solo (1, 2, 3...)
);
```

### Llave Foránea (FK) — conecta tablas:
```sql
-- Antes (sin FK real, solo lógica):
CREATE TABLE compra_detalle (
    id_insumo INT,  -- "confiamos" que existe en la tabla insumo
);

-- Después (con FK real, versión definitiva):
CREATE TABLE compra_detalle (
    id_insumo INT,
    FOREIGN KEY (id_insumo) REFERENCES insumo(id_insumo)
    -- La BD NO PERMITE insertar un id_insumo que no exista en insumo
);
```

**¿Qué ganas con FKs reales?**
- La BD evita datos huérfanos
- No puedes borrar un insumo si está referenciado
- Consultas más rápidas (la BD usa índices automáticos)

---

## 10. CASE WHEN — Condicionales en SQL

### De `DashboardData.php` — clasificar stock:
```sql
SELECT
    CASE
        WHEN l.cantidad_actual <= 0 THEN 'Sin stock'
        WHEN l.cantidad_actual < 20 THEN 'Bajo'
        WHEN l.cantidad_actual < 50 THEN 'Medio'
        ELSE 'Alto'
    END AS nivel_stock,
    COUNT(*) AS total_lotes
FROM lote l
WHERE l.activo = 1
GROUP BY nivel_stock
```

Es como un `if/else` dentro de SQL. Asigna un valor según condiciones.

---

## 11. COALESCE y NULL

En BD, `NULL` significa "sin valor". Muchas operaciones con NULL dan NULL.

```sql
-- Si precio_vigente es NULL, muestra 0:
SELECT COALESCE(precio_vigente, 0) AS precio FROM calculo_precio

-- Si suma es NULL, muestra 0:
SELECT COALESCE(SUM(total), 0) FROM venta WHERE activo = 1
```

**`COALESCE`** retorna el primer valor NO NULL de la lista.

---

## 12. Transacciones en SQL

Las transacciones agrupan operaciones. O todas se ejecutan, o ninguna:

```sql
START TRANSACTION;

INSERT INTO compra (proveedor, fecha, total) VALUES (1, '2024-01-01', 500);
INSERT INTO compra_detalle (id_compra, insumo, cantidad) VALUES (@id, 1, 10);
UPDATE insumo SET stock = stock + 10 WHERE id = 1;

-- Si todo salió bien:
COMMIT;

-- Si algo falló:
ROLLBACK;
-- Las 3 operaciones anteriores se deshacen
```

En PHP:
```php
$db->beginTransaction();   // START TRANSACTION
$db->commit();             // COMMIT
$db->rollBack();           // ROLLBACK
```

---

## 13. Las 2 Bases de Datos de SYSINECOLARA

### `sysinescolara` (operativa):
```
┌─────────────────────────────┐
│  plantas, especie, lote     │
│  insumo, herramienta        │
│  cliente, proveedor         │
│  compra, compra_detalle     │
│  venta, venta_detalle       │
│  movimiento_planta          │
│  trazabilidad               │
│  mermas_historico           │
│  +20 tablas más             │
└─────────────────────────────┘
```

### `SysInescolara-Seguridad` (seguridad):
```
┌─────────────────────────────┐
│  usuarios                   │
│  roles                      │
│  roles_permisos             │
│  usuario_permisos           │
│  auditoria_logs             │
│  notificaciones              │
│  password_resets            │
└─────────────────────────────┘
```

¿Por qué separarlas? Backups independientes, la seguridad no se mezcla con datos operativos, y puedes escalar cada BD por separado.

---

## 14. Las Consultas Más Comunes del Proyecto

| Propósito | SQL |
|-----------|-----|
| Contar registros | `SELECT COUNT(*) FROM tabla WHERE activo = 1` |
| Sumar montos | `SELECT COALESCE(SUM(total), 0) FROM venta` |
| Últimos registros | `SELECT * FROM tabla ORDER BY fecha DESC LIMIT 10` |
| Buscar texto | `SELECT * FROM clientes WHERE nombre LIKE '%texto%'` |
| Agrupar y contar | `SELECT tipo, COUNT(*) FROM tabla GROUP BY tipo` |
| Una fila por ID | `SELECT * FROM tabla WHERE id = :id` |
| Stock bajo | `SELECT * FROM insumo WHERE stock_actual < stock_minimo` |

---

> **Siguiente paso:** [[Frontend HTML CSS JS AJAX]] — cómo se ve todo esto en el navegador.
