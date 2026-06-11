# Modelos del Sistema

> 🎓 **Lo que aprenderás aquí:** Patrón CRUD completo (crear, leer, actualizar, eliminar), consultas SQL preparadas, transacciones de base de datos, y el bug de `lastInsertId()` que te ahorrará horas de debugging. Hay 33 modelos para estudiar.

## Ubicación: `app/models/`

### Estructura Base

Todos los modelos extienden `SysInescolara\core\Database` y típicamente implementan `ReadableInterface` y/o `DeletableInterface`.

```php
namespace SysInescolara\models;

use SysInescolara\core\Database;
use SysInescolara\interfaces\ReadableInterface;
use SysInescolara\interfaces\DeletableInterface;
use PDO;

class MiModelo extends Database implements ReadableInterface, DeletableInterface
{
    public function __construct() { parent::__construct(); }
    // ...
}
```

### Métodos CRUD Estándar

Todo modelo provee estos 6 métodos:

```php
public function getAll(): array
    // SELECT ... FROM tabla WHERE activo = 1 ORDER BY ...
    // Retorna array asociativo. PK como 'id' para DataTables.

public function getById(int $id): ?array
    // SELECT ... FROM tabla WHERE id = :id
    // Retorna array o null.

public function add(...$params)
    // INSERT INTO tabla (...) VALUES (...)
    // Retorna bool o id.

public function update(int $id, ...$params)
    // UPDATE tabla SET ... WHERE id = :id
    // Lanza Exception si no existe.

public function delete(int $id): bool
    // UPDATE tabla SET activo = 0 WHERE id = :id  (soft delete)
    // Retorna bool.

public function exists(int $id): bool
    // SELECT COUNT(*) FROM tabla WHERE id = :id
    // Retorna bool.

public function restore(int $id): bool
    // UPDATE tabla SET activo = 1 WHERE id = :id
    // Retorna bool.
```

### Interfaces

#### ReadableInterface
```php
interface ReadableInterface {
    public function getAll(): array;
    public function getById(int $id): ?array;
    public function getLastInsertId(): ?int;
}
```

#### DeletableInterface
```php
interface DeletableInterface {
    public function delete(int $id): bool;
    public function exists(int $id): bool;
    public function restore(int $id): bool;
}
```

---

## Lista Completa de Modelos

### Catálogos Base

| Modelo | Tabla | PK | Función Principal |
|--------|-------|----|-------------------|
| `Species.php` | especie | id_especie | CRUD especies botánicas |
| `Location.php` | ubicacion | id_ubicacion | CRUD espacios del vivero |
| `UnidadMedida.php` | unidad_medida | id_unidad_medida | CRUD unidades de medida |

### Producción

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Plant.php` | plantas | CRUD + obtención de precio vía subconsulta |
| `Batch.php` | lote | CRUD lotes de producción |
| `PriceCalculation.php` | calculo_precio | Cálculo de precios con transacciones |

### Recursos

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Supplies.php` | insumo | CRUD + gestión de stock |
| `Tool.php` | herramienta | CRUD + registro de uso con estado |

### Personas

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Employee.php` | trabajadores | CRUD personal |
| `Client.php` | cliente | CRUD clientes |
| `Supplier.php` | proveedores | CRUD proveedores |

### Tareas

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Task.php` | tareas | CRUD catálogo + tareas con transacciones |
| `AsignarTarea.php` | asignar_tarea | CRUD asignaciones |
| `ConsumoInsumo.php` | consumo_insumos | CRUD consumos ligados a tareas |
| `UsoHerramienta.php` | uso_herramienta | CRUD usos de herramientas |

### Compras

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Purchase.php` | compra | CRUD completo + transacciones con ítems + FKs reales |
| `CuentaPagar.php` | cuentas_pagar | Gestión de cuentas por pagar |
| `Purchase.php` (incluye pago_compra) | pago_compra | Registro de pagos |

### Ventas

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Venta.php` | venta | CRUD + detalles + pagos + PDF |
| `CuentaCobrar.php` | (vistas) | Gestión de cuentas por cobrar |

### Movimientos

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Inventory.php` | (vistas) | Resumen de inventario general |
| `Ampliacion.php` | movimiento_planta + detalle | Movimientos de plantas |

### Trazabilidad

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Trazabilidad.php` | trazabilidad | Historial fitosanitario |
| `Merma.php` | mermas_historico | Registro de pérdidas |

### Otros

| Modelo | Tabla | Función Principal |
|--------|-------|-------------------|
| `Ornato.php` | ornatos + detalle_ornatos | Gestión de ornatos |
| `SeedCollection.php` | recoleccion_semillas + detalle | Recolección de semillas |
| `DashboardData.php` | (stats) | KPIs y estadísticas del dashboard |
| `Reports.php` | (34 módulos) | Reportes dinámicos con filtros |

### Seguridad

| Modelo | BD | Tabla | Función Principal |
|--------|----|-------|-------------------|
| `User.php` | SysInescolara-Seguridad | usuarios | CRUD + autenticación |
| `Role.php` | SysInescolara-Seguridad | roles | CRUD roles |
| `AuditLog.php` | SysInescolara-Seguridad | auditoria_logs | Registro de auditoría |
| `Notification.php` | SysInescolara-Seguridad | notificaciones | Sistema de notificaciones |
| `PasswordReset.php` | SysInescolara-Seguridad | password_resets | Recuperación de contraseña |

---

## Modelos Destacados

### `Plant.php` - El más complejo del CRUD básico

```php
public function getAll(): array {
    // Obtiene plantas + especie + stock + precio
    $sql = "SELECT
                p.id_planta AS id, p.nombre_comun, p.nombre_tecnico, 
                p.id_especie AS especie_id, p.imagen, p.activo,
                e.nombre_especie AS especie_nombre,
                (SELECT COALESCE(SUM(l2.cantidad_actual), 0) 
                 FROM lote l2 
                 WHERE l2.id_planta = p.id_planta AND l2.activo = 1) AS stock_lotes,
                (SELECT cp.precio_final_sugerido
                 FROM calculo_precio cp
                 JOIN lote l ON cp.id_lote = l.id_lote
                 WHERE l.id_planta = p.id_planta
                 ORDER BY cp.fecha_calculo DESC
                 LIMIT 1) AS precio_vigente
            FROM plantas p
            LEFT JOIN especie e ON p.id_especie = e.id_especie AND e.activo = 1
            WHERE p.activo = 1
            ORDER BY p.nombre_comun ASC";
}
```

**Importante:** La subconsulta de precio fue cambiada de `planta_precio_vigente` (tabla eliminada) a `calculo_precio` con `ORDER BY fecha_calculo DESC LIMIT 1`. Ya no usa el campo `vigente`.

### `PriceCalculation.php` - Transaccional con fix de lastInsertId

```php
public function add($data) {
    $this->db->beginTransaction();
    try {
        $stmt = $this->db->prepare("INSERT INTO calculo_precio (...) VALUES (...)");
        $stmt->execute($data);
        
        $insertId = $this->db->lastInsertId(); // ← CAPTURAR ANTES DE COMMIT
        
        $this->db->commit();
        return $insertId;
    } catch (\Exception $e) {
        $this->db->rollBack();
        throw $e;
    }
}
```

> ⚠️ **Fix importante:** `PDO::lastInsertId()` retorna `'0'` DESPUÉS de `commit()` en transacciones multi-sentencia. Capturar el ID **antes** de commit.

### `Purchase.php` - Gestión de compras con FKs reales

```php
public function crearCompraConDetalles($data) {
    $this->iniciarTransaccion();
    try {
        // 1. Insertar cabecera
        $stmt = $this->db->prepare("INSERT INTO compra (...) VALUES (...)");
        $stmt->execute($data);
        $idCompra = $this->db->lastInsertId();
        
        // 2. Insertar detalles con FKs reales
        foreach ($data['items'] as $item) {
            $stmt = $this->db->prepare("INSERT INTO compra_detalle 
                (id_compra, id_insumo, id_herramienta, id_planta, 
                 categoria_lote, id_ubicacion, cantidad, costo_unitario, subtotal) 
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)");
            $stmt->execute([
                $idCompra,
                $item['id_insumo'] ?? null,
                $item['id_herramienta'] ?? null,
                $item['id_planta'] ?? null,
                $item['categoria_lote'] ?? 'germinado',
                $item['id_ubicacion'] ?? null,
                $item['cantidad'],
                $item['costo_unitario'],
                $item['subtotal'],
            ]);
        }
        
        $this->confirmarTransaccion();
        return $idCompra;
    } catch (\Exception $e) {
        $this->revertirTransaccion();
        throw $e;
    }
}
```

### `Task.php` - Con transacciones atómicas

```php
public static function assignTaskWithConsumptions($assignmentData, $consumptions) {
    $pdo = Database::getConnection();
    $pdo->beginTransaction();
    try {
        // 1. Insertar asignación
        $stmt = $pdo->prepare("INSERT INTO asignar_tarea (...) VALUES (...)");
        $stmt->execute($assignmentData);
        $idAsignacion = $pdo->lastInsertId();
        
        // 2. Para cada consumo: insertar y actualizar stock
        foreach ($consumptions as $consumo) {
            $consumo['id_asignacion'] = $idAsignacion;
            // Insertar consumo
            $stmt = $pdo->prepare("INSERT INTO consumo_insumos (...) VALUES (...)");
            $stmt->execute($consumo);
            // Actualizar stock
            $stmt = $pdo->prepare(
                "UPDATE insumo SET stock_actual = stock_actual - ? WHERE id_insumo = ?"
            );
            $stmt->execute([$consumo['cantidad_usada'], $consumo['id_insumo']]);
        }
        
        $pdo->commit();
        return $idAsignacion;
    } catch (Exception $e) {
        $pdo->rollBack();
        throw $e;
    }
}
```

### `DashboardData.php` - Estadísticas del dashboard

```php
public function getStats(): array {
    return [
        'total_plantas' => ...,       // COUNT FROM plantas WHERE activo = 1
        'total_especies' => ...,      
        'total_lotes' => ...,
        'total_insumos' => ...,
        'total_clientes' => ...,
        'total_proveedores' => ...,
        'total_precios' => ...,       // COUNT FROM calculo_precio (antes planta_precio_vigente)
        'plantas_bajo_stock' => ...,
        'insumos_bajo_stock' => ...,
        'tareas_pendientes' => ...,
        'ventas_hoy' => ...,
        'ingresos_hoy' => ...,
    ];
}
```

### `Reports.php` - 34 módulos de reportes dinámicos

Método clave con `aDateRange()`:
```php
private function aDateRange(string $campoFecha, string $desde, string $hasta): string {
    if (empty($desde) && empty($hasta)) return '';
    if (empty($desde)) return "AND $campoFecha <= '$hasta'";
    if (empty($hasta)) return "AND $campoFecha >= '$desde'";
    return "AND $campoFecha BETWEEN '$desde' AND '$hasta'";
}
```

---

## Convenciones de Modelos

1. **Singular:** El nombre del modelo es singular (Plant, Batch, Species)
2. **Namespace:** `SysInescolara\models`
3. **Constructor:** Siempre llama `parent::__construct()`
4. **`getAll()`:** `PK AS id` para compatibilidad con DataTables
5. **SQL directo:** Sin ORM, consultas SQL preparadas manualmente
6. **Manejo de errores:** try/catch con `error_log()` en getAll, lanza Exception en update/delete
7. **Transacciones:** `beginTransaction()` + `commit()`/`rollBack()` en operaciones multi-tabla
