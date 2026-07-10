# Controladores del Sistema

> 🎓 **Lo que aprenderás aquí:** El corazón del sistema. 30+ controladores que puedes estudiar como ejemplos de: CRUD básico, transacciones multi-tabla, autenticación con 8 capas de seguridad, punto de venta (POS) con PDF, control de stock bidireccional, backups automáticos, polling de notificaciones, y 47 permisos granulares. Si solo lees un documento, que sea este.

## Ubicación: `app/controllers/`

### Estructura General

Cada controlador es un archivo PHP con **funciones globales** (no clases). No se usa namespace en los controladores, solo `require_once` del archivo helper y `use` de modelos.

```
app/controllers/
├── controller_helpers.php   ← Helper compartido (jsonResponse, auth, permisos)
├── FrontController.php      ← Punto de entrada único (clase con namespace)
├── PlantasController.php     ← CRUD típico
├── ComprasController.php    ← Transaccional
├── VentasController.php     ← POS + PDF
├── LoginController.php      ← Autenticación
├── DashboardController.php  ← Sistema (carga vistas con permisos)
├── ReportsController.php    ← Reportes + PDF
├── ... (30+ controladores)
```

---

## 1. controller_helpers.php — Funciones Compartidas

Archivo incluido por TODOS los controladores. Provee las funciones base del sistema:

```php
<?php
// app/controllers/controller_helpers.php

// === RESPUESTA JSON ===
function jsonResponse(array $data, int $statusCode = 200): void
{
    if (!headers_sent()) {
        header('Content-Type: application/json; charset=utf-8');
    }
    http_response_code($statusCode);
    echo json_encode($data, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
    exit();
}

// === MANEJO DE ERRORES ===
function handleError(\Exception $e, bool $isAjax): void
{
    if ($isAjax) {
        jsonResponse(['success' => false, 'message' => $e->getMessage()], 500);
    }
    http_response_code(500);
    echo 'Error: ' . htmlspecialchars($e->getMessage());
    exit();
}

// === DETECCIÓN AJAX ===
function isAjaxRequest(): bool
{
    return !empty($_SERVER['HTTP_X_REQUESTED_WITH'])
        && strtolower($_SERVER['HTTP_X_REQUESTED_WITH']) === 'xmlhttprequest';
}

// === AUTENTICACIÓN ===
function checkModuleAuth(): void
{
    if (session_status() === PHP_SESSION_NONE) {
        session_start();
    }
    if (!isset($_SESSION['user_id'])) {
        if (isAjaxRequest()) {
            jsonResponse([
                'success' => false,
                'message' => 'No autorizado',
                'redirect' => BASE_URL . 'login',
            ], 401);
        }
        header('Location: ' . BASE_URL . 'login');
        exit();
    }
}

// === PERMISOS ===
function checkPermisoOrFail(string $codigo): void
{
    $permisos = $_SESSION['user_permisos'] ?? [];
    if (!in_array($codigo, $permisos, true)) {
        jsonResponse([
            'success' => false,
            'message' => 'No tienes permiso para realizar esta acción.',
        ], 403);
    }
}

// === OBTENER DATOS DE PETICIÓN ===
function getRequestData(): array
{
    $contentType = $_SERVER['CONTENT_TYPE'] ?? $_SERVER['HTTP_CONTENT_TYPE'] ?? '';

    if (strpos($contentType, 'application/json') !== false) {
        $raw = file_get_contents('php://input');
        $data = json_decode($raw, true);
        return is_array($data) ? $data : [];
    }

    if ($_SERVER['REQUEST_METHOD'] === 'GET') {
        return $_GET;
    }

    return $_POST;
}

// === VALIDAR + SANITIZAR ===
function validateAndSanitize(array $rules): array
{
    $data = getRequestData();
    $sanitized = \SysInescolara\helpers\Validation::sanitize($data);
    $validation = \SysInescolara\helpers\Validation::validate($sanitized, $rules);

    if (!$validation['valid']) {
        $errors = implode('; ', $validation['errors']);
        throw new \InvalidArgumentException("Errores de validación: $errors");
    }

    return $sanitized;
}
```

---

## 2. Patrón General de un Controlador CRUD

Cada controlador CRUD (Plantas, Especies, Lotes, Insumos, etc.) sigue esta estructura:

### `index()` — Punto de entrada único

```php
function index(): void
{
    checkModuleAuth();                          // 1. Verificar sesión
    $action = $_GET['action'] ?? '';             // 2. Detectar acción AJAX

    if (isAjaxRequest() && $action !== '') {     // 3. Si es AJAX, ejecutar acción
        try {
            match ($_SERVER['REQUEST_METHOD'] . '_' . $action) {
                'GET_get_data'  => handleGetData(),
                'POST_add_ajax' => handleAddEdit('add'),
                'POST_edit_ajax'=> handleAddEdit('edit'),
                'POST_delete_ajax'=> handleDelete(),
                default         => jsonResponse([...], 400),
            };
        } catch (\Exception $e) {
            handleError($e, true);
        }
        return;
    }

    // 4. Si NO es AJAX, cargar vista con datos
    $data = loadViewData();                     // Obtener datos para combos, etc.
    require ROOT_PATH . 'app/views/dashboard/vista.php';
}
```

### Funciones wrapper (URL → AJAX)

```php
// URLs públicas que el FrontController resuelve
function get_data(): void   { checkModuleAuth(); handleGetData(); }
function add_ajax(): void   { checkModuleAuth(); checkPermisoOrFail('MODULO_CREATE'); handleAddEdit('add'); }
function edit_ajax(): void  { checkModuleAuth(); checkPermisoOrFail('MODULO_EDIT'); handleAddEdit('edit'); }
function delete_ajax(): void{ checkModuleAuth(); checkPermisoOrFail('MODULO_DELETE'); handleDelete(); }
```

---

## 3. Detalle Completo de Controladores Transaccionales

Cada ficha incluye: modelos utilizados, vista, JS, permisos, acciones, validaciones, transacciones, tablas BD afectadas, y características especiales.

---

### 3.1 ComprasController.php — Compras

**Ruta:** `/compras`
**Vista:** `dashboard/compras.php` | **JS:** `compras.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `Purchase` | CRUD compra + cabecera + detalles + transacciones |
| `CuentaPagar` | Creación automática de cuenta por pagar |
| `Supplier` | Cargar combo de proveedores |
| `Supplies` | Cargar combo de insumos |
| `Location` | Cargar combo de ubicaciones |
| `Plant` | Creación rápida de planta desde el modal |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `COMPRAS_CREATE` | Crear compra |
| `COMPRAS_EDIT` | Editar compra |
| `COMPRAS_DELETE` | Eliminar compra |
| `COMPRAS_COMPLETE` | Recibir / Cancelar |

#### Acciones AJAX
| ?action= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `obtener_compras` | GET | `compras_obtenerComprasAjax()` | Lista todas las compras |
| `obtener_detalles` | GET | `compras_obtenerDetallesAjax()` | Detalles de una compra específica |
| `agregar_ajax` | POST | `compras_manejarAgregarEditar('add')` | Crear compra con transacción |
| `editar_ajax` | POST | `compras_manejarAgregarEditar('edit')` | Editar compra (reemplaza detalles) |
| `eliminar_ajax` | POST | `compras_manejarEliminar()` | Soft delete |
| `recibir_ajax` | POST | `compras_manejarRecibir()` | Aplica stock + marca recibida |
| `cancelar_ajax` | POST | `compras_manejarCancelar()` | Solo pendientes → cancelada |
| `agregar_planta_rapido` | POST | `compras_agregarPlantaRapido()` | Crear planta sin salir del modal |

#### Validaciones principales
- Proveedor requerido (`id_proveedor > 0`)
- Fecha requerida (`fecha_compra !== ''`)
- Items requeridos (array no vacío, parseado de JSON)
- Cada item: tipo_item + id_item + cantidad + costo_unitario
- Montos: subtotal ≥ 0, total > 0
- En eliminar: verificar existencia previa

#### Transacciones
```php
$modelo->iniciarTransaccion();
try {
    $modelo->agregar(...);          // INSERT compra
    $nuevoId = $modelo->obtenerUltimoId();
    foreach ($items as $item) {
        $modelo->agregarDetalle(...); // INSERT compra_detalle (por cada item)
    }
    $modelo->confirmarTransaccion();  // commit
} catch (\Exception $e) {
    $modelo->revertirTransaccion();   // rollback
    throw $e;
}
```

#### Tablas BD afectadas
- `compra` — cabecera (INSERT/UPDATE)
- `compra_detalle` — items (INSERT/DELETE masivo en editar)
- `pago_compra` — cuenta por pagar creada automáticamente (INSERT)
- `insumo` / `herramienta` — stock actualizado al recibir (UPDATE)

#### Características especiales
- **FKs reales**: `compra_detalle.id_insumo`, `compra_detalle.id_herramienta`, `compra_detalle.id_planta`
- **Editar**: elimina detalles existentes y los reinserta (reemplazo completo)
- **Recibir**: llama `aplicarStock($id)` que incrementa `insumo.stock_actual` / `herramienta.stock_actual`
- **Planta rápida**: crea planta sin especie desde el formulario de compras
- **Cuenta por pagar**: catch separado para no romper la transacción si falla

---

### 3.2 VentasController.php — Ventas (POS)

**Ruta:** `/ventas`
**Vista:** `dashboard/ventas.php` | **JS:** `ventas.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `Venta` | CRUD venta, detalles, lotes disponibles, clientes |
| `Client` | Cargar combo de clientes |
| `Employee` | Cargar combo de vendedores |
| `PdfHelper` | Generación de comprobante PDF |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `VENTAS_CREATE` | Registrar venta |
| `VENTAS_DELETE` | Cancelar venta |
| `VENTAS_PDF` | Descargar comprobante PDF |

#### Acciones AJAX
| ?accion= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `listar` | GET | `ventas_listarAjax()` | Lista ventas con desglose de IVA |
| `guardar` | POST | `ventas_manejarGuardar()` | Registrar venta (contado/crédito) |
| `detalles` | GET | `ventas_obtenerDetallesAjax()` | Venta completa con detalles |
| `cancelar` | POST | `ventas_manejarCancelar()` | Cancelar venta |
| `buscar_lotes` | GET | `ventas_buscarLotesAjax()` | Autocomplete lotes (min 2 chars) |
| `precio_lote` | GET | `ventas_precioLoteAjax()` | Precio unitario de lote |
| `buscar_clientes` | GET | `ventas_buscarClientesAjax()` | Autocomplete clientes |
| `trabajadores` | GET | `ventas_trabajadoresAjax()` | Lista vendedores activos |
| `comprobante` | GET | `ventas_comprobanteAjax()` | Descarga PDF |

#### Validaciones principales
- Cliente y trabajador requeridos
- `tipo_venta` debe ser `contado` o `credito`
- Productos: cada uno debe tener `id_lote`, `cantidad > 0`, `precio_unitario >= 0`
- Pagos: método válido (`efectivo`, `transferencia`, `pago_movil`, `punto`), `monto > 0`
- Referencias: solo dígitos, máx 6 caracteres (en transferencia/pago_móvil)

#### Cálculo de IVA (en listado):
```php
$subtotalConIva = (float)($v['monto_subtotal'] ?? 0);
$montoSinIva = $subtotalConIva / 1.16;
$montoIva = $montoSinIva * 0.16;
$montoTotal = $montoSinIva + $montoIva;
```
**Nota:** El `monto_subtotal` en BD ya incluye IVA. Se divide entre 1.16 para desglosar.

#### Generación de PDF (Comprobante)
```php
// 1. Obtener venta con detalles
$venta = $modelo->obtenerVentaConDetalles($id);
// 2. Calcular IVA desglosado
$subtotalConIva = array_sum(array_column($venta['detalles'], 'sub_total'));
$montoSinIva = $subtotalConIva / 1.16;
$montoIva = $montoSinIva * 0.16;
// 3. Renderizar HTML temporal
ob_start();
require ROOT_PATH . 'app/views/dashboard/ventas_comprobante_pdf.php';
$html = ob_get_clean();
// 4. Generar PDF con Dompdf
$pdf = new PdfHelper();
$output = $pdf->fromHtml($html);
// 5. Enviar al navegador
header('Content-Type: application/pdf');
header('Content-Disposition: attachment; filename="comprobante-' . $venta['referencia'] . '.pdf"');
echo $output;
```

#### Tablas BD afectadas
- `venta` — cabecera (INSERT)
- `venta_detalle` — productos vendidos (INSERT)
- `pago_venta` — pagos registrados (INSERT)
- `cuenta_cobrar` — creada si es crédito (INSERT)
- `lote` — `cantidad_actual` reducida (UPDATE)

---

### 3.3 PricesController.php — Precios

**Ruta:** `/precios`
**Vista:** `dashboard/prices.php` | **JS:** `prices.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `PriceCalculation` | CRUD cálculo de precios |
| `Batch` | Validar existencia de lote |
| `Plant` | Cargar combo de plantas |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `PRECIOS_CREATE` | Guardar precio por planta |
| `PRECIOS_EDIT` | Editar cálculo |
| `PRECIOS_DELETE` | Eliminar cálculo |

#### Acciones AJAX
| ?action= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `get_prices` | GET | `prices_getPricesAjax()` | Lista todos los cálculos |
| `calcular_por_planta` | GET | `prices_calcularPorPlantaAjax()` | Calcula costo por planta |
| `guardar_por_planta` | POST | `prices_guardarPorPlantaAjax()` | Guarda precio para múltiples lotes |
| `edit_ajax` | POST | `prices_handleEdit()` | Actualizar cálculo existente |
| `delete_ajax` | POST | `prices_handleDelete()` | Eliminar cálculo (real, no soft delete) |

#### Validaciones principales
- Lote debe existir (`$batchModel->exists()`)
- `precio_final_sugerido > 0`
- `costo_total_insumo` y `porcentaje_ganancia` como float
- Si no hay fecha, usa `date('Y-m-d')`

#### Guardado por planta (masivo)
```php
// 1. Obtener lotes de la planta
// 2. Para cada lote:
//    - Si ya tiene precio: UPDATE
//    - Si no: INSERT
// 3. Usa existsByBatch() para detectar si ya existe
foreach ($loteIds as $idLote) {
    if ($model->existsByBatch($idLote)) {
        $model->update($existingId, ...);  // actualiza existente
    } else {
        $model->add(...);                   // crea nuevo
        $existingId = $model->getLastInsertId();  // captura ANTES
    }
}
```

#### Fix importante (lastInsertId)
```php
// ⚠️ PDO::lastInsertId() retorna '0' DESPUÉS de commit()
// En transacciones multi-sentencia, capturar ANTES:
$model->add(...);
$newId = $model->getLastInsertId();  // ← capturar aquí
// ... luego commit()
```

#### Tablas BD afectadas
- `calculo_precio` — INSERT/UPDATE/DELETE
- **Sin transacciones** (operaciones individuales)

#### Diferencias con otros CRUD
- `delete_ajax()` usa soft delete? **NO**. Elimina físicamente el registro (no tiene campo `activo`).
- No tiene restauración (`restore_ajax`).

---

### 3.4 InventarioController.php — Ajustes de Inventario

**Ruta:** `/inventario`
**Vista:** `dashboard/inventario.php` | **JS:** `inventario.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `Inventory` | Ajustes + movimientos + consolidado |
| `Supplies` | Validar y actualizar stock de insumo |
| `Employee` | Cargar combo de trabajadores |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `INVENTARIO_ADJUST` | Registrar ajuste de stock |

#### Acciones AJAX
| ?action= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `get_consolidated` | GET | `inventory_getConsolidatedAjax()` | Stock consolidado de todos los insumos |
| `get_movements` | GET | `inventory_getMovementsAjax()` | Historial de movimientos |
| `get_adjustments` | GET | `inventory_getAdjustmentsAjax()` | Historial de ajustes |
| `add_adjustment` | POST | `inventory_addAdjustmentAjax()` | Registrar nuevo ajuste |

#### Validaciones principales
- `id_insumo > 0`, `id_trabajador > 0`
- `tipo_ajuste` debe ser `entrada` o `salida`
- `cantidad > 0`, `motivo !== ''`, `fecha !== ''`
- Sin validación de stock suficiente (se permite salida incluso si queda negativo)

#### Transacciones
```php
try {
    $model->beginTransaction();
    $model->addAdjustment(...);          // INSERT ajuste_inventario
    $model->updateSupplyStock(...);      // UPDATE insumo.stock_actual ± cantidad
    $newId = $model->getLastInsertId();
    $model->commit();
} catch (\Exception $e) {
    $model->rollback();
    throw $e;
}
```

#### Tablas BD afectadas
- `ajuste_inventario` — INSERT (motivo, cantidad, tipo, fecha, id_trabajador)
- `insumo.stock_actual` — UPDATE (incremento o decremento)

#### Características especiales
- Registra stock anterior y nuevo en auditoría
- `checkPermisoOrFail('INVENTARIO_ADJUST')` verifica permiso específico
- Botón de ajuste condicional: se muestra solo si el usuario tiene permiso

---

### 3.5 AmpliacionController.php — Ampliación de Cultivo

**Ruta:** `/ampliacion`
**Vista:** No tiene vista propia (redirige a `dashboard/ampliacion`)
**JS:** `ampliacion.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `Ampliacion` | CRUD intercambios + lotes + plantas + ubicaciones |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `AMPLIACION_CREATE` | Registrar ampliación |
| `AMPLIACION_DELETE` | Eliminar ampliación |

#### Acciones AJAX
| ?action= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `get_exchanges` | GET | `ampliacion_getExchangesAjax()` | Lista intercambios |
| `get_detail` | GET | `ampliacion_getDetailAjax()` | Detalle de intercambio |
| `get_lotes` | GET | `ampliacion_getLotesAjax()` | Lotes disponibles |
| `get_plantas` | GET | `ampliacion_getPlantasAjax()` | Plantas activas |
| `get_ubicaciones` | GET | `ampliacion_getUbicacionesAjax()` | Ubicaciones |
| `get_especies` | GET | `ampliacion_getEspeciesAjax()` | Especies |
| `add_ajax` | POST | `ampliacion_handleAdd()` | Registrar intercambio |
| `delete_ajax` | POST | `ampliacion_handleDelete()` | Desactivar intercambio |

#### Validaciones principales
- Items de salida/entrada parseados de JSON
- **Salida**: cada item debe tener `id_lote > 0` y `cantidad > 0`
- **Entrada**: cada item debe tener `id_ubicacion > 0`, `cantidad > 0`, y una planta existente O nombre de nueva planta
- Si no hay items de salida ni entrada, error
- `id_trabajador_gestor > 0` (obligatorio)

#### Transacciones (en `Ampliacion::registerExchange`)
```php
// registerExchange() en el modelo maneja:
// 1. INSERT movimiento_planta (cabecera)
// 2. Para cada salida: INSERT movimiento_planta_detalle (origen)
//    → UPDATE lote.cantidad_actual (restar)
// 3. Para cada entrada: INSERT movimiento_planta_detalle (destino)
//    → Si nueva planta: INSERT plantas + INSERT lote
//    → Si planta existente: INSERT o UPDATE lote (sumar)
// 4. commit / rollback
```

#### Tablas BD afectadas
- `movimiento_planta` — cabecera del intercambio
- `movimiento_planta_detalle` — items de salida y entrada
- `lote.cantidad_actual` — UPDATE (restar en salida, sumar en entrada)
- `plantas` — INSERT si se crea nueva planta en entrada

#### Características especiales
- **Doble flujo**: salida (reduce stock) + entrada (aumenta stock) en una sola operación
- **Creación de planta inline**: si en los items de entrada se especifica `nueva_planta_nombre`, crea la planta automáticamente
- **index() redirige**: `header('Location: dashboard/ampliacion')` — el controlador solo sirve AJAX, la vista la carga DashboardController

---

### 3.6 OrnatosController.php — Ornatos

**Ruta:** `/ornatos`
**Vista:** No tiene vista propia (todo AJAX)
**JS:** `ornatos.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `Ornato` | CRUD ornatos + detalles |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `ORNATOS_CREATE` | Registrar ornato |
| `ORNATOS_EDIT` | Editar ornato |
| `ORNATOS_DELETE` | Eliminar ornato |

#### Acciones AJAX
| ?accion= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `listar` | GET | `ornatos_listarAjax()` | Lista de ornatos |
| `guardar` | POST | `ornatos_manejarGuardar('crear')` | Crear ornato + detalles |
| `actualizar` | POST | `ornatos_manejarGuardar('editar')` | Editar ornato + detalles |
| `detalles` | GET | `ornatos_obtenerDetallesAjax()` | Detalles de un ornato |
| `eliminar` | POST | `ornatos_manejarEliminar()` | Soft delete |

#### Validaciones principales
- `id_cliente > 0` (obligatorio)
- `tipo_ornato` debe ser `Venta` o `Donacion`
- Fecha obligatoria con formato `YYYY-MM-DD` (regex)
- `monto_total >= 0`
- Items: cada detalle debe tener `id_lote > 0` y `cantidad > 0`
- Items parseados de JSON

#### Tablas BD afectadas
- `ornatos` — cabecera (INSERT/UPDATE)
- `detalle_ornatos` — items (INSERT/UPDATE/DELETE en editar)
- Sin transacciones explícitas en el controlador

#### Características especiales
- `index()` retorna `jsonResponse(['success' => false])` si no es AJAX (API pura)
- **Sin transacciones** en el controlador (el modelo no usa transacciones)
- Los detalles se agregan/actualizan por separado

---

### 3.7 TrazabilidadController.php — Trazabilidad / Cuarentena

**Ruta:** `/trazabilidad`
**Vista:** `dashboard/trazabilidad.php` | **JS:** `trazabilidad.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `Trazabilidad` | CRUD cuarentenas + stock de lotes |
| `Batch` | Validar existencia y stock de lote |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `TRAZABILIDAD_CREATE` | Registrar cuarentena |
| `TRAZABILIDAD_EDIT` | Editar cuarentena |
| `TRAZABILIDAD_DELETE` | Eliminar cuarentena |

#### Acciones AJAX
| ?action= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `get_trazabilidad` | GET | `trazabilidad_getTrazabilidadAjax()` | Lista cuarentenas |
| `get_batches` | GET | `trazabilidad_getBatchesAjax()` | Lotes disponibles |
| `add_ajax` | POST | `trazabilidad_handleAddEdit('add')` | Crear + deducir stock |
| `edit_ajax` | POST | `trazabilidad_handleAddEdit('edit')` | Editar + ajustar stock |
| `delete_ajax` | POST | `trazabilidad_handleDelete()` | Eliminar + restaurar stock |

#### Validaciones principales
- `id_lote > 0` (debe existir en BD)
- `cantidad > 0`, y en creación: `cantidad <= lote.cantidad_actual`
- `estado_salud !== ''` (requerido)
- `fecha_registro !== ''` (requerido)

#### Manejo de stock (el más complejo)
| Operación | Efecto en lote.cantidad_actual |
|-----------|-------------------------------|
| **CREAR** | `deductBatchStock()`: resta cantidad |
| **EDITAR** (mismo lote, misma cantidad) | Sin cambios |
| **EDITAR** (mismo lote, +cantidad) | `deductBatchStock()`: resta diferencia |
| **EDITAR** (mismo lote, -cantidad) | `restoreBatchStock()`: suma diferencia |
| **EDITAR** (lote diferente) | Restaurar lote anterior + deducir nuevo |
| **ELIMINAR** | `restoreBatchStock()`: devuelve cantidad |

#### Transacciones
```php
// En CREATE:
$model->beginTransaction();
$model->add(...);                       // INSERT trazabilidad
$newId = $model->getLastInsertId();
$model->deductBatchStock($idLote, $cantidad);  // UPDATE lote SET cantidad_actual -= ?
$model->commit();

// En EDIT (lote diferente):
$model->beginTransaction();
$model->restoreBatchStock($oldLoteId, $oldCantidad);  // devolver stock anterior
$model->deductBatchStock($idLote, $cantidad);          // deducir del nuevo
$model->update(...);                                    // UPDATE trazabilidad
$model->commit();

// En DELETE:
$model->beginTransaction();
$model->delete($id);                      // soft delete
$model->restoreBatchStock($idLote, $cantidad);  // devolver stock
$model->commit();
```

#### Tablas BD afectadas
- `trazabilidad` — INSERT/UPDATE/soft DELETE
- `lote.cantidad_actual` — UPDATE (±) según operación

#### Características especiales
- **Control de stock bidireccional**: cuarentena quita plantas del lote; al eliminar, las devuelve
- **Edición con recálculo**: ajusta stock según diferencias
- **Sin límite de cuarentenas por lote**

---

### 3.8 MermasController.php — Mermas

**Ruta:** `/mermas`
**Vista:** `dashboard/mermas.php` | **JS:** `mermas.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `Merma` | CRUD mermas + cuarentenas disponibles |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `MERMAS_CREATE` | Registrar merma |

#### Acciones AJAX
| ?action= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `get_mermas` | GET | `mermas_getAllAjax()` | Lista de mermas |
| `get_quarantine` | GET | `mermas_getQuarantineAjax()` | Cuarentenas disponibles |
| `add_ajax` | POST | `mermas_handleAdd()` | Registrar merma |
| `delete_ajax` | POST | `mermas_handleDelete()` | Soft delete |

#### Validaciones principales
- `id_trazabilidad > 0` (debe existir en BD)
- `cantidad > 0`
- `motivo` debe ser: `plaga`, `daño_mecanico`, `factor_climatico`, `enfermedad`, `otro`
- `fecha_merma !== ''`
- Usuario autenticado en sesión

#### Tablas BD afectadas
- `mermas_historico` — INSERT/soft DELETE
- **Sin transacciones** en el controlador (el modelo maneja todo)

#### Características especiales
- Las mermas se registran contra una cuarentena (trazabilidad), no directamente contra un lote
- Motivos predefinidos con valores fijos (no editables)
- No hay validación de que la cantidad de merma no exceda la cuarentena

---

### 3.9 RecoleccionController.php — Recolección de Semillas

**Ruta:** `/recoleccion`
**Vista:** No tiene vista propia (redirige a `dashboard/seed-collection`)
**JS:** `seed-collection.js`

#### Modelos que utiliza
| Modelo | Propósito |
|--------|-----------|
| `SeedCollection` | CRUD recolecciones + registrar insumos |
| `Location` | Validar ubicaciones |
| `Employee` | Validar trabajadores |
| `Plant` | Relación con plantas |
| `Supplies` | Gestión de insumos |
| `UnidadMedida` | Unidades para semillas |
| `AuditLog` | Registro de auditoría |

#### Permisos requeridos
| Permiso | Acción |
|---------|--------|
| `RECOLECCION_CREATE` | Crear recolección |
| `RECOLECCION_EDIT` | Editar recolección |
| `RECOLECCION_DELETE` | Eliminar recolección |
| `RECOLECCION_COMPLETE` | Completar + registrar insumos |

#### Acciones AJAX
| ?action= | Método | Función | Descripción |
|----------|--------|---------|-------------|
| `get_recolecciones` | GET | `recoleccion_getRecoleccionesAjax()` | Lista recolecciones |
| `add_ajax` | POST | `recoleccion_handleAddEdit('add')` | Crear recolección |
| `edit_ajax` | POST | `recoleccion_handleAddEdit('edit')` | Editar recolección |
| `delete_ajax` | POST | `recoleccion_handleDelete()` | Soft delete con FK check |
| `completar_ajax` | POST | `recoleccion_handleCompletar()` | Marcar como Realizada |
| `registrar_insumo_ajax` | POST | `recoleccion_handleRegistrarInsumo()` | Registrar semillas como insumos |

#### Validaciones principales
- `id_trabajador > 0`, `id_ubicacion > 0`
- `fecha_asignacion` validada con `Validation::validate()` (tipo fecha)
- Solo se pueden completar recolecciones con estatus `Pendiente`
- Solo se pueden registrar insumos en recolecciones `Realizada`
- Items de semillas parseados de JSON
- FK constraint en delete: captura `23000/1451`

#### Flujo de completado y registro
```
recoleccion_handleAdd()         → INSERT recoleccion_semillas (estatus: Pendiente)
recoleccion_handleCompletar()   → UPDATE estatus = 'Realizada', fecha_recoleccion
recoleccion_handleRegistrarInsumo() → INSERT insumo (semilla) por cada tipo
```

#### Tablas BD afectadas
- `recoleccion_semillas` — INSERT/UPDATE/soft DELETE (tiene campo `activo`)
- `insumo` — INSERT al registrar semillas como insumos
- `detalle_recoleccion` — INSERT de items (en `registerSeedsWithTransaction`)

#### Características especiales
- **Flujo en 3 pasos**: Crear → Completar → Registrar insumos
- `Validation::validate()` usado directamente (no `validateAndSanitize`)
- FK constraint check con mensaje amigable
- `index()` redirige a `dashboard/seed-collection`

---

## 4. Controladores Estratégicos del Sistema

Estos controladores no gestionan datos operativos del vivero sino que **soportan, protegen y mantienen** todo el sistema. Son la columna vertebral de SYSINECOLARA.

---

### 4.1 DashboardController.php — El Centro de Mando

**Ruta:** `/dashboard` (y 20+ subrutas como `/dashboard/plants`, `/dashboard/compras`, etc.)
**Archivo:** `app/controllers/DashboardController.php` — 667 líneas, **el más grande del sistema**
**Vista principal:** `dashboard/index.php`
**JS:** `dashboard.js` (gráficos Chart.js)

#### ¿Qué es y por qué es importante?

El DashboardController es **el controlador más complejo y el que más responsabilidades tiene**. Actúa como un **router secundario** que carga las vistas de prácticamente todos los módulos del sistema. Su función principal es ser el **punto de entrada visual** de la aplicación después del login.

#### ¿Cómo funciona? — El patrón híbrido

El DashboardController tiene **dos roles**:

**Rol 1 — Dashboard principal (KPIs):**
```php
function index(): void
{
    dashboardCheckPermiso('DASHBOARD_VIEW');

    $dashboardData = new \SysInescolara\models\DashboardData();

    // 7 consultas diferentes a la BD
    $stats = $dashboardData->getStats();             // 12+ KPIs
    $recentActivity = $dashboardData->getRecentActivity(10);  // últimos eventos
    $lowStockLots = $dashboardData->getLowStockLots(20);      // alertas lotes
    $lowStockSupplies = $dashboardData->getLowStockSupplies(10); // alertas insumos
    $plantsBySpecies = $dashboardData->getPlantsBySpecies();   // chart doughnut
    $inventorySummary = $dashboardData->getInventorySummary(); // chart bar
    $pendingTasks = $dashboardData->getPendingTasks();         // widget tareas

    require ROOT_PATH . 'app/views/dashboard/index.php';
}
```

Estas 7 llamadas a `DashboardData` ejecutan consultas SQL a **ambas bases de datos** (sysinescolara y SysInescolara-Seguridad) y preparan los datos para:
- 16 tarjetas KPI (organizadas en 4 secciones: Producción, Inventario, Comercial, Personal)
- 2 gráficos Chart.js (doughnut de plantas por especie, barra de inventario)
- Feed de actividad reciente
- Lista de tareas pendientes
- Alertas de stock bajo

**Rol 2 — Router de vistas (20+ funciones):**
```php
// Cada función carga una vista diferente con sus datos
function plantas(): void {
    dashboardCheckPermiso('PLANTAS_VIEW');
    $species = (new Species())->getAll();
    require ROOT_PATH . 'app/views/dashboard/plants.php';
}

function compras(): void {
    dashboardCheckPermiso('COMPRAS_VIEW');
    $proveedores = (new Supplier())->getAll();
    $insumos = (new Supplies())->getAll();
    $ubicaciones = (new Location())->getAll();
    require ROOT_PATH . 'app/views/dashboard/compras.php';
}

// ... y 20+ más: ventas(), usuarios(), supplies(), tasks(),
//     batches(), clients(), employees(), species(), suppliers(),
//     tools(), prices(), reports(), auditlog(), backups(),
//     perfil(), locations(), roles(), ornatos(), ampliacion(),
//     trazabilidad(), mermas(), seedcollection(), cuentas_pagar(),
//     unitMeasures(), asistente()
```

**Importancia:** Cada función de este router:
1. Verifica un **permiso específico** (`PLANTAS_VIEW`, `COMPRAS_VIEW`, etc.)
2. **Recarga permisos desde la BD** en tiempo real (si se cambió el rol del usuario, se refleja inmediatamente)
3. Pre-carga los datos necesarios para los combos/selectores de la vista
4. Renderiza la vista correspondiente

#### Sistema de permisos propio

```php
function dashboardCheckAuth(): void
{
    if (session_status() === PHP_SESSION_NONE) session_start();
    if (!isset($_SESSION['user_id'])) {
        header('Location: ' . BASE_URL . 'login');
        exit();
    }
    // Recarga permisos desde la BD en CADA petición
    // Esto asegura que cambios en roles se reflejen al instante
    require_once ROOT_PATH . 'vendor/autoload.php';
    $userModel = new \SysInescolara\models\User();
    $_SESSION['user_permisos'] = $userModel->getRolePermissions(
        (int)($_SESSION['user_rol_id'] ?? 0),
        (int)($_SESSION['user_id'] ?? 0)
    );
}

function dashboardCheckPermiso(string $codigo): void
{
    dashboardCheckAuth();
    $permisos = $_SESSION['user_permisos'] ?? [];
    if (!in_array($codigo, $permisos, true)) {
        http_response_code(403);
        // Renderiza página 403 estilizada con CSS inline
        echo '<!DOCTYPE html>...<h1>403</h1><p>No tienes permisos...</p>...';
        exit();
    }
}
```

**Diferencia clave con `checkModuleAuth()`:** Mientras `checkModuleAuth()` solo verifica que hay sesión, `dashboardCheckPermiso()` además **recarga los permisos desde la BD en cada petición**, garantizando que cualquier cambio de rol sea efectivo inmediatamente.

#### Perfil de usuario (en DashboardController)

El DashboardController también maneja la **edición del perfil de usuario**:
```php
function perfil(): void
{
    dashboardCheckAuth();
    // Obtener datos del usuario
    $user = $userModel->getById($userId);

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        // Validar: nombre obligatorio, contraseña actual requerida
        // Verificar contraseña actual con verifyPassword()
        // Si nueva contraseña: validar fortaleza (8+ chars, mayúsc, minúsc, número, especial)
        // Si avatar: upload con ImageUploader
        // Actualizar: updateProfile()
        // Actualizar sesión con nuevos datos
    }

    require ROOT_PATH . 'app/views/dashboard/perfil.php';
}
```

#### Importancia estratégica

| Aspecto | Por qué es importante |
|---------|----------------------|
| **Único punto de entrada** | Después del login, TODAS las vistas se cargan a través de este controlador |
| **Seguridad en tiempo real** | Recarga permisos en cada petición, no usa versión cacheada en sesión |
| **17 módulos cargados** | Casi todos los módulos del sistema dependen de él para renderizar sus vistas |
| **KPIs centralizados** | Las 7 consultas a DashboardData son la fuente única de métricas del sistema |
| **Manejo de errores** | Verifica que cada archivo de vista exista antes de cargarlo (fallback con 500) |

---

### 4.2 LoginController.php — La Puerta de Entrada

**Ruta:** `/login`
**Archivo:** `app/controllers/LoginController.php`
**Modelo:** `User` (en BD SysInescolara-Seguridad)
**Vista:** `auth/login.php` (layout: `layouts/auth.php`)

#### ¿Qué es y por qué es importante?

Es el **primer controlador que se ejecuta**. Sin login no hay acceso a nada del sistema. Implementa **autenticación multicapa** con:
1. Validación de formulario
2. Google reCAPTCHA v2
3. Autenticación contra BD con `password_verify()`
4. `session_regenerate_id()` contra session fixation
5. Carga de permisos del rol
6. Auditoría de LOGIN/LOGOUT

#### Las 4 funciones principales

```php
// 1. MOSTRAR FORMULARIO
function show(): void
{
    if (isset($_SESSION['user_id'])) {
        header('Location: ' . BASE_URL . 'dashboard');
        exit();
    }
    // Cargar email desde cookie "remember me"
    $old['email'] = $_COOKIE['remember_email'] ?? '';
    renderLoginView(null, $old, $success);
}

// 2. PROCESAR LOGIN (el corazón)
function login(): void
{
    $identificador = trim($_POST['nombre_usuario'] ?? ($_POST['email'] ?? ''));
    $password = $_POST['password'] ?? '';

    // CAPA 1: Validar campos completos
    if ($identificador === '' || $password === '') {
        renderLoginView("Por favor, complete todos los campos.", ...);
        return;
    }

    // CAPA 2: Verificar reCAPTCHA contra Google
    $recaptchaToken = $_POST['g-recaptcha-response'] ?? '';
    if (empty($recaptchaToken)) {
        renderLoginView("Complete la verificación de seguridad.", ...);
        return;
    }

    $recaptchaSecret = getenv('RECAPTCHA_SECRET_KEY') ?: '6LeIxAcTAAAAAGG-vFI1TnRWxMZNFuojJ4WifJWe';
    // Llamada a https://www.google.com/recaptcha/api/siteverify
    $verifyResponse = file_get_contents('https://www.google.com/recaptcha/api/siteverify', false, stream_context_create([
        'http' => [
            'method' => 'POST',
            'header' => 'Content-type: application/x-www-form-urlencoded',
            'content' => http_build_query([
                'secret' => $recaptchaSecret,
                'response' => $recaptchaToken,
                'remoteip' => $_SERVER['REMOTE_ADDR'] ?? '',
            ]),
        ],
    ]));
    $verifyData = json_decode($verifyResponse, true);
    if (!($verifyData['success'] ?? false)) {
        renderLoginView("Verificación de seguridad fallida.", ...);
        return;
    }

    // CAPA 3: Autenticar contra BD
    $user = $userModel->authenticate($identificador, $password);
    // authenticate() usa password_verify() contra el hash en BD

    if ($user) {
        // CAPA 4: Regenerar ID de sesión (previene session fixation)
        session_regenerate_id(true);

        // CAPA 5: Guardar datos en sesión
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['user_nombre'] = $user['nombre_usuario'];
        $_SESSION['user_email'] = $user['correo_electronico'];
        $_SESSION['user_avatar'] = $user['avatar'] ?? null;
        $_SESSION['user_rol_id'] = $user['rol_id'];

        // CAPA 6: Cargar permisos del rol
        $_SESSION['user_permisos'] = $userModel->getRolePermissions(
            (int)($user['rol_id'] ?? 0),
            (int)($user['id'] ?? 0)
        );

        // CAPA 7: Auditoría
        AuditLog::record('LOGIN', 'usuarios', $user['id'], null, [
            'nombre_usuario' => $user['nombre_usuario'],
        ]);

        // CAPA 8: Remember me (cookie 30 días)
        if (!empty($_POST['remember'])) {
            setcookie('remember_email', $identificador, time() + 86400 * 30, '/');
        }

        header('Location: ' . BASE_URL . 'dashboard');
        exit();
    }

    renderLoginView("Usuario o contraseña incorrectos.", ...);
}

// 3. CERRAR SESIÓN
function logout(): void
{
    session_start();
    // Auditoría antes de destruir
    AuditLog::record('LOGOUT', 'usuarios', $_SESSION['user_id'] ?? 0, null, null);
    session_unset();
    session_destroy();
    header('Location: ' . BASE_URL . 'login');
}

// 4. VERIFICAR SESIÓN (AJAX)
function check_session(): void
{
    jsonResponse([
        'active' => isset($_SESSION['user_id']),
        'user_nombre' => $_SESSION['user_nombre'] ?? null,
        'user_rol_id' => $_SESSION['user_rol_id'] ?? null,
    ]);
}
```

#### Flujo de autenticación completo

```
Usuario → GET /login
  → LoginController::show()
  → renderLoginView() → vista con formulario + reCAPTCHA

Usuario → POST /login (email + password + reCAPTCHA token)
  → LoginController::login()
    → 1. Validar campos (throw si vacíos)
    → 2. Verificar reCAPTCHA (llamada HTTPS a Google)
         → Si falla: "Verificación de seguridad fallida"
    → 3. $userModel->authenticate() → consulta BD Seguridad
         → password_verify($password, $user['contraseña'])
         → Si no coincide: "Usuario o contraseña incorrectos"
    → 4. session_regenerate_id(true)
    → 5. Cargar $_SESSION
    → 6. Cargar permisos del rol
    → 7. AuditLog::record('LOGIN')
    → 8. Redirect a /dashboard

Usuario hace clic en "Cerrar sesión"
  → LoginController::logout()
    → AuditLog::record('LOGOUT')
    → session_destroy()
    → Redirect a /login
```

#### Importancia estratégica

| Aspecto | Por qué es importante |
|---------|----------------------|
| **Primera línea de defensa** | Sin autenticación, no se puede acceder a ningún módulo |
| **reCAPTCHA** | Bloquea bots y ataques automatizados de fuerza bruta |
| **session_regenerate_id** | Previene session fixation (cada login cambia el ID) |
| **Permisos en sesión** | Los permisos se cargan una vez al login y se usan en todo el sistema |
| **Auditoría** | Cada LOGIN y LOGOUT queda registrado en la bitácora |
| **Remember me** | Cookie opcional de 30 días para no tener que loguearse siempre |

---

### 4.3 AuditlogController.php — La Bitácora del Sistema

**Ruta:** `/auditoria`
**Archivo:** `app/controllers/AuditlogController.php` — 39 líneas (**el más pequeño**)
**Modelo:** `AuditLog` (en BD SysInescolara-Seguridad)
**Vista:** `dashboard/auditlog.php`
**JS:** `auditlog.js`

#### Código completo

```php
<?php
// app/controllers/AuditlogController.php

require_once __DIR__ . '/controller_helpers.php';
use SysInescolara\models\AuditLog;

function index(): void
{
    checkModuleAuth();
    $action = $_GET['action'] ?? '';

    if (isAjaxRequest() && $action !== '') {
        try {
            match ($_SERVER['REQUEST_METHOD'] . '_' . $action) {
                'GET_get_auditlogs' => auditlog_getAuditLogsAjax(),
                default => jsonResponse(['success' => false, 'message' => 'Acción AJAX inválida'], 400),
            };
        } catch (\Exception $e) {
            handleError($e, true);
        }
        return;
    }

    $view = ROOT_PATH . 'app/views/dashboard/auditlog.php';
    if (!is_file($view)) {
        http_response_code(500);
        echo 'Vista de bitácora no encontrada.';
        return;
    }
    require $view;
}

function get_auditlogs(): void {
    checkModuleAuth();
    checkPermisoOrFail('AUDIT_VIEW');
    auditlog_getAuditLogsAjax();
}

function auditlog_getAuditLogsAjax(): void
{
    $model = new AuditLog();
    $logs = $model->getAll();
    jsonResponse(['success' => true, 'auditlogs' => $logs, 'count' => count($logs)]);
}
```

#### ¿Qué es y por qué es importante?

Es el controlador **más simple del sistema en código** (39 líneas, una sola acción AJAX), pero **el más importante para auditoría y seguridad**. Su función es **solo lectura**: mostrar los logs que otros controladores generan.

#### ¿Quién escribe en la bitácora?

Cada controlador del sistema llama a `AuditLog::record()` en sus operaciones críticas. Ejemplos reales del código:

| Controlador | Acción | Llamada |
|-------------|--------|---------|
| PlantasController | CREATE | `AuditLog::record('CREATE', 'plantas', $newId, null, $data)` |
| PlantasController | UPDATE | `AuditLog::record('UPDATE', 'plantas', $id, $oldData, $newData)` |
| PlantasController | DELETE | `AuditLog::record('DEACTIVATE', 'plantas', $id, $oldData, null)` |
| LoginController | LOGIN | `AuditLog::record('LOGIN', 'usuarios', $userId, null, $data)` |
| LoginController | LOGOUT | `AuditLog::record('LOGOUT', 'usuarios', $userId, null, null)` |
| ComprasController | CREATE | `AuditLog::record('CREATE', 'compra', $nuevoId, null, $data)` |
| ComprasController | RECIBIR | `AuditLog::record('UPDATE', 'compra', $id, $old, $new)` |
| VentasController | CREATE | `AuditLog::record('CREATE', 'venta', $nuevoId, null, $datos)` |
| BackupsController | CREATE | `AuditLog::record('CREATE', 'backups', null, null, $files)` |
| Trazabilidad | CREATE | `AuditLog::record('CREATE', 'trazabilidad', $newId, null, $data)` |

#### Firma del método record()

```php
AuditLog::record(
    string $accion,      // 'CREATE' | 'UPDATE' | 'DEACTIVATE' | 'LOGIN' | 'LOGOUT'
    string $tabla,       // 'plantas' | 'compra' | 'venta' | 'usuarios' | etc.
    ?int $idRegistro,    // ID del registro afectado (puede ser null para acciones globales)
    ?array $valorAnterior, // Datos antes del cambio (para comparar)
    ?array $valorNuevo     // Datos después del cambio
);
```

#### ¿Qué almacena la tabla auditoria_logs?

| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_auditoria | INT (PK) | Auto-incremental |
| id_usuario | INT | FK al usuario que realizó la acción |
| nombre_usuario | VARCHAR | Nombre del usuario (redundante para consultas rápidas) |
| accion | VARCHAR | CREATE, UPDATE, DEACTIVATE, LOGIN, LOGOUT |
| tabla_afectada | VARCHAR | Nombre de la tabla modificada |
| id_registro_afectado | INT | ID del registro |
| valor_anterior | JSON | Snapshot antes del cambio |
| valor_nuevo | JSON | Snapshot después del cambio |
| fecha_accion | DATETIME | Cuándo ocurrió |
| direccion_ip | VARCHAR | IP desde donde se hizo la petición |

#### Importancia estratégica

| Aspecto | Por qué es importante |
|---------|----------------------|
| **Rastreabilidad** | Cada acción queda registrada con quién, qué, cuándo y desde dónde |
| **Recuperación** | El `valor_anterior` permite revertir cambios accidentales |
| **Seguridad** | Detecta accesos no autorizados o comportamientos anómalos |
| **Cumplimiento** | Requisito para cualquier sistema de gestión empresarial |
| **Simpleza** | 39 líneas de código, pero es el "testigo" de todo el sistema |

---

### 4.4 BackupsController.php — Respaldo de la Base de Datos

**Ruta:** `/backups`
**Archivo:** `app/controllers/BackupsController.php` — 123 líneas
**Modelo:** `Backup`
**Vista:** `dashboard/backups.php`
**JS:** `backups.js`

#### Código completo

```php
<?php
// app/controllers/BackupsController.php

require_once __DIR__ . '/controller_helpers.php';
use SysInescolara\models\Backup;
use SysInescolara\models\AuditLog;

function index(): void
{
    checkModuleAuth();
    $action = $_GET['action'] ?? '';

    if ($action !== '') {
        try {
            if (isAjaxRequest()) {
                // Acciones AJAX: listar, crear, restaurar, eliminar
                match ($_SERVER['REQUEST_METHOD'] . '_' . $action) {
                    'GET_get_backups'     => backups_getBackupsAjax(),
                    'POST_create_backup'  => backups_createBackupAjax(),
                    'POST_restore_backup' => backups_restoreBackupAjax(),
                    'POST_delete_backup'  => backups_deleteBackupAjax(),
                    default => jsonResponse([...], 400),
                };
            } elseif ($_SERVER['REQUEST_METHOD'] === 'GET' && $action === 'download_backup') {
                // Acción NO AJAX: descargar archivo
                checkPermisoOrFail('BACKUPS_CREATE');
                backups_downloadBackup();
            }
        } catch (\Exception $e) {
            handleError($e, isAjaxRequest());
        }
        return;
    }

    require ROOT_PATH . 'app/views/dashboard/backups.php';
}
```

#### ¿Qué es y por qué es importante?

Es el **controlador de continuidad del negocio**. Permite crear, listar, descargar, restaurar y eliminar respaldos de **ambas bases de datos** (sysinescolara + SysInescolara-Seguridad).

#### Las 5 acciones

**1. Crear respaldo (respaldar ambas BD):**
```php
function backups_createBackupAjax(): void
{
    $model = new Backup();
    $dbConfigs = $model->getDbConfigs(); // Obtiene configs de ambas BD

    foreach ($dbConfigs as $config) {
        // Usa mysqldump para exportar
        $result = $model->create(
            $config['host'], $config['port'], $config['name'],
            $config['user'], $config['pass'], $config['label']
        );
        if (!$result['success']) {
            jsonResponse(['success' => false, 'message' => "Error: {$result['message']}"]);
            return;
        }
        $results[] = $result;
    }

    AuditLog::record('CREATE', 'backups', null, null, [
        'files' => array_map(fn($r) => $r['filename'], $results)
    ]);

    jsonResponse([
        'success' => true,
        'message' => 'Respaldo completo creado exitosamente.',
        'files' => array_map(fn($r) => $r['filename'], $results),
        'total_size' => array_sum(array_map(fn($r) => $r['size'], $results)),
    ]);
}
```

**2. Descargar respaldo (no AJAX, directo):**
```php
function backups_downloadBackup(): void
{
    $filepath = $model->getFilePath($filename);
    header('Content-Type: application/sql');
    header('Content-Disposition: attachment; filename="' . basename($filepath) . '"');
    header('Content-Length: ' . filesize($filepath));
    readfile($filepath);
    exit();
}
```

**3. Listar respaldos:** Escanea el directorio de backups y devuelve lista con nombres, tamaños y fechas.

**4. Restaurar respaldo:** Ejecuta el archivo .sql contra la BD usando `mysql` CLI.

**5. Eliminar respaldo:** Borra el archivo .sql del servidor.

#### ¿Cómo se genera el respaldo?

El modelo `Backup` usa **mysqldump** vía shell:
```
mysqldump -h host -P puerto -u usuario -p'contraseña' nombre_bd > archivo.sql
```

#### Importancia estratégica

| Aspecto | Por qué es importante |
|---------|----------------------|
| **Protección de datos** | Sin backups, un error o ataque significa pérdida total de información |
| **Dos BD** | Respaldar ambas bases (operativa + seguridad) simultáneamente |
| **Restauración** | Permite revertir a un estado anterior en caso de desastre |
| **Descarga** | Los respaldos se pueden descargar y almacenar externamente |
| **Auditoría** | Cada backup/restauración queda registrado |

---

### 4.5 NotificationsController.php — Centro de Notificaciones

**Ruta:** `/notificaciones` (solo AJAX, no tiene vista HTML)
**Archivo:** `app/controllers/NotificationsController.php` — 90 líneas
**Modelo:** `Notification` (en BD SysInescolara-Seguridad)
**JS:** `notifications.js` (incluido en todas las vistas del dashboard)

#### Código completo

```php
<?php
// app/controllers/NotificationsController.php

require_once __DIR__ . '/controller_helpers.php';
use SysInescolara\models\Notification;

// 1. OBTENER NO LEÍDAS (polling principal)
function get_unread(): void
{
    $userId = (int)($_SESSION['user_id'] ?? 0);
    $count = $notifModel->getUnreadCount($userId);
    $recent = $notifModel->getRecent($userId, 5);
    jsonResponse(['success' => true, 'count' => $count, 'notifications' => $recent]);
}

// 2. MARCAR UNA COMO LEÍDA
function mark_read(): void
{
    $id = (int)($_POST['id'] ?? 0);
    $userId = (int)($_SESSION['user_id'] ?? 0);
    $ok = $notifModel->markAsRead($id, $userId);
    jsonResponse(['success' => $ok]);
}

// 3. MARCAR TODAS COMO LEÍDAS
function mark_all_read(): void
{
    $userId = (int)($_SESSION['user_id'] ?? 0);
    $ok = $notifModel->markAllAsRead($userId);
    jsonResponse(['success' => $ok]);
}

// 4. ELIMINAR NOTIFICACIÓN
function delete_notification(): void
{
    $id = (int)($_POST['id'] ?? 0);
    $userId = (int)($_SESSION['user_id'] ?? 0);
    $ok = $notifModel->delete($id, $userId);
    jsonResponse(['success' => $ok]);
}

// 5. CREAR NOTIFICACIÓN (para otros módulos)
function create_notification(): void
{
    $userId = (int)($_POST['user_id'] ?? 0);
    $titulo = trim($_POST['titulo'] ?? '');
    $mensaje = trim($_POST['mensaje'] ?? '');
    $tipo = trim($_POST['tipo'] ?? 'info');
    $link = trim($_POST['link'] ?? '');

    $ok = $notifModel->create($userId, $titulo, $mensaje, $tipo, $link ?: null);
    jsonResponse(['success' => $ok]);
}
```

#### ¿Qué es y por qué es importante?

Es el **sistema de alertas tempranas** del sistema. Mediante **polling cada 5 segundos**, notifica al usuario de eventos importantes sin necesidad de recargar la página.

#### ¿Cómo funciona el polling?

En **todas las vistas del dashboard** se incluye:
```php
<script src="<?= BASE_URL ?>public/assets/js/dashboard/notifications.js"></script>
```

Este archivo JS ejecuta:
```javascript
function checkNotifications() {
    $.ajax({
        url: BASE_URL + 'notificaciones/check',
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        success: function(response) {
            if (response.success && response.count > 0) {
                $('#notifBadge').text(response.count).show();
                // Actualizar dropdown con las 5 más recientes
            }
        }
    });
}

// Se ejecuta CADA 5 SEGUNDOS automáticamente
setInterval(checkNotifications, 5000);
```

#### ¿Qué tipo de notificaciones se generan?

Actualmente el sistema de notificaciones está **implementado pero no integrado** con todos los módulos. Está diseñado para soportar:

| Tipo | Evento | Generado por |
|------|--------|-------------|
| `stock_bajo` | Un insumo o lote tiene stock por debajo del mínimo | DashboardData / tarea programada |
| `tarea_vencida` | Una tarea no se completó en fecha | DashboardData |
| `cuenta_vencida` | Una cuenta por cobrar está vencida | CuentaCobrar |
| `info` | Notificación informativa general | Admin/usuarios |
| `alerta` | Alerta del sistema | Sistema |

#### Importancia estratégica

| Aspecto | Por qué es importante |
|---------|----------------------|
| **Tiempo real** | Polling cada 5s sin recargar la página |
| **Proactivo** | El sistema alerta antes de que haya problemas |
| **Ligero** | 90 líneas de código, consultas simples de COUNT |
| **Integrado** | El JS está en todas las vistas del dashboard |
| **Extensible** | Otros módulos pueden crear notificaciones fácilmente |

---

## 9. Resumen de Controladores por Tipo

### CRUD Base (10) — Patrón idéntico

| Archivo | Modelo | URL | Acciones | Permisos | Tablas BD |
|---------|--------|-----|----------|----------|-----------|
| `PlantasController.php` | Plant | /plantas | get, add, edit, delete | PLANTAS_VIEW/CREATE/EDIT/DELETE | plantas |
| `SpeciesController.php` | Species | /especies | get, add, edit, delete | — | especie |
| `BatchesController.php` | Batch | /lotes | get, add, edit, delete | — | lote |
| `SuppliesController.php` | Supplies | /insumos | get, add, edit, delete | — | insumo |
| `ToolsController.php` | Tool | /herramientas | get, add, edit, delete | — | herramienta |
| `EmployeesController.php` | Employee | /trabajadores | get, add, edit, delete | — | trabajadores |
| `ClientsController.php` | Client | /clientes | get, add, edit, delete | — | cliente |
| `SuppliersController.php` | Supplier | /proveedores | get, add, edit, delete | — | proveedor |
| `TasksController.php` | Task | /tareas | get, assign, complete, cancel | TAREAS_ASSIGN/EDIT/DELETE | asignar_tarea, consumo_insumos, uso_herramienta |
| `LocationsController.php` | Location | /ubicaciones | get, add, edit, delete | — | ubicacion |

### Transaccionales (9) — Con transacciones + lógica de negocio

| Archivo | Modelos | URL | Acciones | Transacciones | Tablas BD |
|---------|---------|-----|----------|---------------|-----------|
| `ComprasController.php` | Purchase, CuentaPagar, Supplier, Supplies, Plant | /compras | crear(transacción: cabecera+detalles), editar, eliminar, recibir(aplica stock), cancelar | **Sí** (iniciarTransaccion/commit/rollback) | compra, compra_detalle, pago_compra, insumo, herramienta |
| `VentasController.php` | Venta, Client, Employee | /ventas | listar(IVA desglosado), guardar(POS), cancelar, PDF, buscar_lotes, buscar_clientes | **Sí** (Venta::agregar interna) | venta, venta_detalle, pago_venta, cuenta_cobrar, lote |
| `PricesController.php` | PriceCalculation, Batch, Plant | /precios | listar, calcular_por_planta, guardar_por_planta(masivo), editar, eliminar | **No** (operaciones individuales) | calculo_precio |
| `InventarioController.php` | Inventory, Supplies, Employee | /inventario | listar consolidado, movimientos, ajustes, add_adjustment(transacción) | **Sí** (beginTransaction/commit/rollback) | ajuste_inventario, insumo(stock) |
| `AmpliacionController.php` | Ampliacion | /ampliacion | listar, detalle, lotes, plantas, ubicaciones, especies, add(intercambio), delete | **Sí** (Ampliacion::registerExchange) | movimiento_planta, movimiento_planta_detalle, lote(stock), plantas |
| `OrnatosController.php` | Ornato | /ornatos | listar, crear+detalles, editar+detalles, eliminar, detalles | **No** | ornatos, detalle_ornatos |
| `TrazabilidadController.php` | Trazabilidad, Batch | /trazabilidad | listar, batches, crear(quita stock), editar(ajusta stock), eliminar(devuelve stock) | **Sí** (3 tx distintas según operación) | trazabilidad, lote(stock) |
| `MermasController.php` | Merma | /mermas | listar, cuarentenas disponibles, add, delete | **No** | mermas_historico |
| `RecoleccionController.php` | SeedCollection, Location, Employee, Plant, Supplies, UnidadMedida | /recoleccion | listar, add, edit, delete(FK check), completar, registrar_insumo | **Sí** (registerSeedsWithTransaction) | recoleccion_semillas, insumo, detalle_recoleccion |

### Seguridad (5)

| Archivo | Modelo | URL | Acciones | Tablas BD |
|---------|--------|-----|----------|-----------|
| `LoginController.php` | User | /login | show, login(reCAPTCHA+auth), logout, check_session | SysInescolara-Seguridad.usuarios |
| `AuthController.php` | User | /auth | check_session | — |
| `UserController.php` | User | /usuarios | CRUD + permisos | SysInescolara-Seguridad.usuarios |
| `RolesController.php` | Role | /roles | CRUD + permisos checkboxes | SysInescolara-Seguridad.roles + roles_permisos |
| `RecuperarpasswordController.php` | PasswordReset | /recuperar-password | solicitar(token), reset(cambio) | SysInescolara-Seguridad.password_resets |

### Sistema (8)

| Archivo | Modelo(s) | URL | Acciones |
|---------|-----------|-----|----------|
| `DashboardController.php` | DashboardData, User | /dashboard | index(KPIs+charts), plantas(), compras(), ventas(), etc. |
| `ReportsController.php` | Reports, PdfHelper | /reportes | get_modules, get_filters, get_report_data, generate_pdf |
| `AuditlogController.php` | AuditLog | /auditoria | get_all_ajax (DataTable) |
| `BackupsController.php` | — | /backups | Exportar/descargar .sql |
| `NotificationsController.php` | Notification | /notificaciones | check(polling 5s) |
| `CuentasPagarController.php` | CuentaPagar | /cuentas-pagar | listar, detalle+pagos, registrar_pago, anular_pago |
| `Cuentas_cobrarController.php` | CuentaCobrar, Employee | /cuentas-cobrar | listar(server-side), estadísticas, detalle, pagos, clientes, registrar_pago(transacción) |
| `UnitmeasuresController.php` | UnidadMedida | /unidades-medida | CRUD básico |

### Públicos (3)

| Archivo | URL | Función |
|---------|-----|---------|
| `PublicController.php` | /catalogo, /servicios, /nosotros, /contacto | Páginas públicas del sitio |
| `InicioController.php` | /inicio | Home público |
| `FrontController.php` | / (entrada única) | Enrutamiento (clase con namespace) |

---

## 10. Catálogo de Permisos del Sistema

| Código | Módulo | Acción |
|--------|--------|--------|
| `DASHBOARD_VIEW` | Dashboard | Ver dashboard |
| `PLANTAS_CREATE` | Plantas | Crear |
| `PLANTAS_EDIT` | Plantas | Editar |
| `PLANTAS_DELETE` | Plantas | Eliminar |
| `PLANTAS_VIEW` | Plantas | Ver vista (DashboardController) |
| `COMPRAS_CREATE` | Compras | Crear |
| `COMPRAS_EDIT` | Compras | Editar |
| `COMPRAS_DELETE` | Compras | Eliminar |
| `COMPRAS_COMPLETE` | Compras | Recibir / Cancelar |
| `COMPRAS_VIEW` | Compras | Ver vista |
| `VENTAS_CREATE` | Ventas | Registrar |
| `VENTAS_DELETE` | Ventas | Cancelar |
| `VENTAS_PDF` | Ventas | Descargar PDF |
| `VENTAS_ACCESS` | Ventas | Acceder al módulo |
| `PRECIOS_CREATE` | Precios | Guardar cálculo |
| `PRECIOS_EDIT` | Precios | Editar |
| `PRECIOS_DELETE` | Precios | Eliminar |
| `INVENTARIO_ADJUST` | Inventario | Ajustar stock |
| `INVENTARIO_VIEW` | Inventario | Ver vista |
| `AMPLIACION_CREATE` | Ampliación | Crear intercambio |
| `AMPLIACION_DELETE` | Ampliación | Eliminar |
| `ORNATOS_CREATE` | Ornatos | Crear |
| `ORNATOS_EDIT` | Ornatos | Editar |
| `ORNATOS_DELETE` | Ornatos | Eliminar |
| `TRAZABILIDAD_CREATE` | Trazabilidad | Crear cuarentena |
| `TRAZABILIDAD_EDIT` | Trazabilidad | Editar |
| `TRAZABILIDAD_DELETE` | Trazabilidad | Eliminar |
| `MERMAS_CREATE` | Mermas | Registrar |
| `RECOLECCION_CREATE` | Recolección | Crear |
| `RECOLECCION_EDIT` | Recolección | Editar |
| `RECOLECCION_DELETE` | Recolección | Eliminar |
| `RECOLECCION_COMPLETE` | Recolección | Completar + registrar insumos |
| `TAREAS_ASSIGN` | Tareas | Asignar |
| `TAREAS_EDIT` | Tareas | Editar/Completar |
| `TAREAS_DELETE` | Tareas | Cancelar |
| `TAREAS_VIEW` | Tareas | Ver vista |
| `PROVEEDORES_VIEW` | Proveedores | Ver vista |
| `INSUMOS_VIEW` | Insumos | Ver vista |
| `TRABAJADORES_VIEW` | Trabajadores | Ver vista |
| `CLIENTES_VIEW` | Clientes | Ver vista |
| `CUENTAS_PAGAR` | Ctas Pagar | Registrar pago |
| `CUENTAS_DELETE` | Ctas Pagar | Anular pago |
| `CUENTAS_COBRAR_VIEW` | Ctas Cobrar | Ver vista |
| `CUENTAS_COBRAR_PAY` | Ctas Cobrar | Registrar pago |
| `USUARIOS_MANAGE` | Usuarios | Gestionar |
| `ASISTENTE_ACCESS` | Asistente | Acceder |

---

## 11. Patrones y Convenciones

### Flujo de una petición AJAX:

```
FrontController.parseUrl()
  → detecta URL: /plantas
  → sanitize("plantas") = "plantas"
  → ucfirst("plantas") = "Plantas"
  → require "PlantasController.php"
  → busca función index() → la encuentra
  → index()
    → checkModuleAuth()          ← helper
    → detecta ?action=get_plants
    → match('GET_get_plants')
    → plants_getPlantsAjax()
    → jsonResponse(...)           ← helper
```

### Seguridad en capas:
1. `checkModuleAuth()` — sesión activa (en index y cada wrapper)
2. `checkPermisoOrFail('CODIGO')` — permiso específico (en cada acción)
3. `dashboardCheckPermiso()` — alternativa para DashboardController

### Manejo de errores:
- **AJAX**: `handleError($e, true)` → `jsonResponse(..., 500)`
- **HTML**: `handleError($e, false)` → página 500 con mensaje
- **FK constraints**: capturar `PDOException` con código `23000`/`1451`
- **Transacciones**: `try { ... commit } catch { rollback; throw; }`

### Auditoría:
```php
AuditLog::record(
    'CREATE' | 'UPDATE' | 'DEACTIVATE' | 'LOGIN' | 'LOGOUT',  // acción
    'plantas',                                                   // tabla
    $id,                                                         // id_registro
    $oldData ?? null,                                            // valor_anterior
    $newData ?? null                                              // valor_nuevo
);
```
