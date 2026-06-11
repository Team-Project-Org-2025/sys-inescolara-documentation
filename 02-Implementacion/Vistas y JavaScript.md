# Vistas y JavaScript

> 🎓 **Lo que aprenderás aquí:** Cómo se ve y cómo funciona lo que programa el backend. HTML con Bootstrap 5, DataTables con AJAX server-side, formularios dinámicos, modales, confirmaciones con SweetAlert2, polling de notificaciones cada 5 segundos, y 28 archivos JavaScript modulares.

## Ubicación de Vistas: `app/views/dashboard/`

### Estructura General de una Vista

Cada vista del dashboard sigue esta estructura:

```php
<?php include_once __DIR__ . '/../common/links.php'; ?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Título - INECOLARA</title>
    <?= $css_links ?>
    <style>
        /* Estilos específicos del módulo */
    </style>
</head>
<body>
    <!-- Sidebar Overlay (móvil) -->
    <div class="sidebar-overlay" id="sidebarOverlay"></div>

    <!-- Sidebar -->
    <?php $currentPage = 'nombre_modulo'; ?>
    <?php include_once __DIR__ . '/../partials/sidebar.php'; ?>

    <!-- Contenido principal -->
    <main class="main-content">
        <?php $title = 'Título'; ?>
        <?php include_once __DIR__ . '/../partials/dashboard-header.php'; ?>

        <div class="dashboard-content">
            <!-- Header + botón crear -->
            <div class="d-flex justify-content-between align-items-center mb-4">
                <div>
                    <h1>Catálogo</h1>
                    <p style="color: var(--text-secondary);">Descripción del módulo.</p>
                </div>
                <button class="btn btn-primary" id="btnAddItem">
                    <i class="fas fa-plus"></i> Nuevo
                </button>
            </div>

            <!-- DataTable -->
            <div class="card shadow-sm">
                <div class="card-body">
                    <div class="table-responsive">
                        <table id="tabla" class="table table-striped table-hover w-100">
                            <thead>
                                <tr>
                                    <th>Columna 1</th>
                                    <th>Columna 2</th>
                                    <th>Acciones</th>
                                </tr>
                            </thead>
                            <tbody></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- Modal de Crear/Editar -->
    <div class="modal fade" id="formModal" tabindex="-1" data-bs-backdrop="static" data-bs-keyboard="false">
        <div class="modal-dialog">
            <div class="modal-content">
                <form id="form">
                    <input type="hidden" name="id" id="itemId">
                    <div class="modal-header">
                        <h5 class="modal-title" id="formModalTitle">Nuevo</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                    </div>
                    <div class="modal-body">
                        <!-- campos -->
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cancelar</button>
                        <button type="submit" class="btn btn-primary">Guardar</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- Scripts -->
    <script src="<?= BASE_URL ?>public/assets/js/dashboard/notifications.js"></script>
    <?= $scripts_links ?>
    <script type="module" src="<?= BASE_URL ?>public/assets/js/dashboard/modulo.js"></script>
</body>
</html>
```

---

## 2. Ejemplos de Vistas Reales

### Ejemplo 1: plants.php — CRUD con imágenes y lightbox

```php
<div class="dashboard-content">
    <div class="d-flex justify-content-between align-items-center mb-4">
        <div>
            <h1>Catálogo de Plantas</h1>
            <p style="color: var(--text-secondary);">Registro individual de plantas del vivero.</p>
        </div>
        <button class="btn btn-primary" id="btnAddPlant">
            <i class="fas fa-plus"></i> Nueva Planta
        </button>
    </div>

    <div class="card shadow-sm">
        <div class="card-body">
            <div class="table-responsive">
                <table id="plantsTable" class="table table-striped table-hover w-100">
                    <thead>
                        <tr>
                            <th>Imagen</th>
                            <th>Nombre Común</th>
                            <th>Nombre Técnico</th>
                            <th>Especie</th>
                            <th>Stock en Lotes</th>
                            <th>Precio Vigente</th>
                            <th>Acciones</th>
                        </tr>
                    </thead>
                    <tbody></tbody>
                </table>
            </div>
        </div>
    </div>
</div>

<!-- Modal de agregar con previsualización de imagen -->
<div class="modal fade" id="addPlantModal" tabindex="-1" data-bs-backdrop="static" data-bs-keyboard="false">
    <div class="modal-dialog">
        <div class="modal-content">
            <form id="addPlantForm">
                <div class="modal-header">
                    <h5 class="modal-title">Agregar Planta</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body">
                    <div class="mb-3">
                        <label class="form-label">Nombre Común</label>
                        <input type="text" class="form-control" name="nombre_comun" required placeholder="Ej: Rosa, Cactus">
                    </div>
                    <div class="mb-3">
                        <label class="form-label">Nombre Técnico</label>
                        <input type="text" class="form-control" name="nombre_tecnico" placeholder="Ej: Rosa gallica">
                    </div>
                    <div class="mb-3">
                        <label class="form-label">Especie</label>
                        <select class="form-select" name="especie_id">
                            <option value="">Sin especie</option>
                            <?php foreach ($species as $s): ?>
                            <option value="<?= $s['id'] ?>">
                                <?= htmlspecialchars($s['nombre_especie']) ?>
                            </option>
                            <?php endforeach; ?>
                        </select>
                    </div>
                    <div class="mb-3">
                        <label class="form-label">Imagen</label>
                        <input type="file" class="form-control" name="imagen" accept="image/*" id="addPlantImage">
                        <div class="mt-2">
                            <img id="addPlantPreview" class="img-preview">
                        </div>
                    </div>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Cancelar</button>
                    <button type="submit" class="btn btn-primary">Guardar</button>
                </div>
            </form>
        </div>
    </div>
</div>
```

**Características de plants.php:**
- Tabla con 7 columnas incluyendo imagen y precio
- `data-bs-backdrop="static"` en todos los modales
- Modal de edición separado del de creación
- Lightbox para ver imágenes en grande
- Previsualización de imagen antes de subir

### Ejemplo 2: compras.php — Formulario complejo con items dinámicos

```php
<!-- Formulario con cabecera + tabla de items -->
<form id="compraForm">
    <!-- Cabecera -->
    <div class="row g-3">
        <div class="col-md-6">
            <label class="form-label">Proveedor *</label>
            <select class="form-select" name="id_proveedor" required>
                <option value="">Seleccione...</option>
                <?php foreach ($proveedores as $p): ?>
                <option value="<?= $p['id'] ?>">
                    <?= htmlspecialchars($p['nombre_proveedor']) ?>
                </option>
                <?php endforeach; ?>
            </select>
        </div>
        <div class="col-md-3">
            <label class="form-label">Fecha *</label>
            <input type="date" class="form-control" name="fecha_compra" required>
        </div>
        <div class="col-md-3">
            <label class="form-label">Tipo Comprobante</label>
            <select class="form-select" name="tipo_comprobante">
                <option>Factura</option>
                <option>Boleta</option>
                <option>Recibo</option>
                <option>Otro</option>
            </select>
        </div>
    </div>

    <!-- Items dinámicos -->
    <div class="d-flex justify-content-between align-items-center mb-2">
        <label class="form-label mb-0 fw-bold">Items de la Compra</label>
        <button type="button" class="btn btn-sm btn-outline-success" id="btnAddItem">
            <i class="fas fa-plus"></i> Agregar Item
        </button>
    </div>
    <table class="table table-sm table-bordered" id="itemsTable">
        <thead>
            <tr>
                <th>Tipo</th>
                <th>Item</th>
                <th>Cantidad</th>
                <th>Costo Unit.</th>
                <th>Subtotal</th>
                <th></th>
            </tr>
        </thead>
        <tbody id="itemsBody"></tbody>
        <tfoot>
            <tr>
                <td colspan="4" class="text-end">Total:</td>
                <td class="text-end" id="itemsTotalFinal">Bs 0,00</td>
                <td></td>
            </tr>
        </tfoot>
    </table>

    <input type="hidden" name="subtotal" id="frmSubtotal">
    <input type="hidden" name="total" id="frmTotal">
</form>
```

**Características de compras.php:**
- Formulario con cabecera (proveedor, fecha, comprobante)
- Tabla de items dinámica (agregar/quitar filas con JS)
- Cálculo automático de subtotales y total
- Campos ocultos que se sincronizan con JS
- Datos de ubicaciones pasados vía `window.UBICACIONES`

---

## 3. Dashboard (`index.php`) — La Vista Más Compleja

### Estructura del Dashboard

```php
<?php
// Variables recibidas del controlador
$stats = $stats ?? [];
$recentActivity = $recentActivity ?? [];
$lowStockLots = $lowStockLots ?? [];
$lowStockSupplies = $lowStockSupplies ?? [];
$pendingTasks = $pendingTasks ?? [];
$plantsBySpecies = $plantsBySpecies ?? [];
$inventorySummary = $inventorySummary ?? [];

$totalAlerts = count($lowStockLots) + count($lowStockSupplies);
$userName = $_SESSION['user_nombre'] ?? 'Usuario';
$userInitial = strtoupper(substr($userName, 0, 1));
?>
```

### Componentes del Dashboard:

1. **Welcome Banner** — Gradiente verde-dorado con avatar de usuario
   ```html
   <div class="welcome-banner">
       <div class="welcome-text">
           <h1>Bienvenido a SYSINECOLARA</h1>
           <p>Panel de control del Vivero Institucional INECOLARA</p>
       </div>
       <div class="welcome-avatar">
           <?php if ($userAvatar): ?>
               <img src="<?= BASE_URL . $userAvatar ?>">
           <?php else: ?>
               <?= $userInitial ?>
           <?php endif; ?>
       </div>
   </div>
   ```

2. **Quick Actions** — 7 botones de acceso rápido
   ```php
   <div class="quick-actions">
       <a href="<?= BASE_URL ?>dashboard/plants" class="quick-action-btn">
           <i class="fas fa-plus-circle" style="color:var(--color-secondary);"></i> Nueva Planta
       </a>
       <a href="<?= BASE_URL ?>dashboard/batches" class="quick-action-btn">
           <i class="fas fa-plus-circle" style="color:#e5a835;"></i> Nuevo Lote
       </a>
       <!-- ... más botones ... -->
   </div>
   ```

3. **KPI Cards** — 16 indicadores organizados en secciones
   ```php
   <div class="section-divider"><i class="fas fa-seedling"></i> Producción</div>
   <!-- 4 tarjetas de producción -->
   <div class="section-divider"><i class="fas fa-boxes-stacked"></i> Inventario</div>
   <!-- 3 tarjetas de inventario -->
   <div class="section-divider"><i class="fas fa-handshake"></i> Comercial</div>
   <!-- 4 tarjetas comerciales -->
   <div class="section-divider"><i class="fas fa-cog"></i> Personal</div>
   <!-- 4 tarjetas de personal/config -->
   ```

4. **Gráficos** — Chart.js doughnut + bar
5. **Actividad Reciente** — Feed con colores por tipo de acción
6. **Tareas Pendientes** — Lista con badges de estado
7. **Alertas de Stock** — Insumos y lotes bajo mínimo

### Estilos del Dashboard (`dashboard.css` inline en index.php):

```css
.welcome-banner {
    background: linear-gradient(135deg, #1b5e20 0%, #2e7d32 35%, #e5a835 100%);
    border-radius: var(--radius-xl);
    padding: var(--space-8);
    position: relative;
    overflow: hidden;
}
```

---

## 4. JavaScript: `public/assets/js/dashboard/`

### Patrón de un Módulo JS (plants.js)

```javascript
import { showToast, confirmAction, handleAjaxError } from '../helpers.js';

let dataTable;
let editingId = null;

$(document).ready(function() {
    initDataTable();
    initFormEvents();
    initImagePreview();
});

// === DATATABLE ===
function initDataTable() {
    dataTable = $('#plantsTable').DataTable({
        ajax: {
            url: BASE_URL + 'plantas?action=get_plants',
            method: 'GET',
            headers: { 'X-Requested-With': 'XMLHttpRequest' },
            dataSrc: function(json) {
                if (!json.success) {
                    showToast('error', json.message || 'Error al cargar datos');
                    return [];
                }
                $('#totalRecords').text(json.count || json.plants.length || 0);
                return json.plants || [];
            }
        },
        columns: [
            {
                data: 'imagen',
                render: function(data) {
                    if (data) {
                        return `<img src="${BASE_URL}${data}" class="plant-thumb" onclick="openLightbox('${BASE_URL}${data}')">`;
                    }
                    return '<div class="plant-thumb-placeholder"><i class="fas fa-leaf"></i></div>';
                },
                orderable: false
            },
            { data: 'nombre_comun' },
            {
                data: 'nombre_tecnico',
                render: data => data || '<span class="text-muted">—</span>'
            },
            {
                data: 'especie_nombre',
                render: data => data || '<span class="text-muted">Sin especie</span>'
            },
            {
                data: 'stock_lotes',
                render: data => `<strong>${data || 0}</strong>`
            },
            {
                data: 'precio_vigente',
                render: data => data ? `Bs. ${parseFloat(data).toFixed(2)}` : '<span class="text-muted">—</span>'
            },
            {
                data: null,
                render: function(data) {
                    return `
                        <button class="btn btn-sm btn-outline-primary edit-btn" data-id="${data.id}">
                            <i class="fas fa-edit"></i>
                        </button>
                        <button class="btn btn-sm btn-outline-danger delete-btn" data-id="${data.id}">
                            <i class="fas fa-trash"></i>
                        </button>
                    `;
                },
                orderable: false
            }
        ],
        order: [[1, 'asc']],
        pageLength: 10,
        language: {
            url: '//cdn.datatables.net/plug-ins/1.13.6/i18n/es-ES.json'
        },
        drawCallback: function() {
            // ⚠️ Importante: usar this.api() en vez de this
            var info = this.api().page.info();
            // info.recordsDisplay → registros después del filtro
        }
    });
}

// === FORMULARIO: CREAR ===
$('#addPlantForm').on('submit', function(e) {
    e.preventDefault();

    var formData = new FormData(this);
    formData.append('action', 'add_ajax');

    $.ajax({
        url: BASE_URL + 'plantas',
        method: 'POST',
        data: formData,
        processData: false,
        contentType: false,
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        success: function(response) {
            if (response.success) {
                showToast('success', response.message);
                $('#addPlantModal').modal('hide');
                $('#addPlantForm')[0].reset();
                $('#addPlantPreview').hide();
                dataTable.ajax.reload();
            } else {
                showToast('error', response.message);
            }
        },
        error: handleAjaxError
    });
});

// === FORMULARIO: EDITAR ===
$(document).on('click', '.edit-btn', function() {
    var id = $(this).data('id');
    editingId = id;

    $.ajax({
        url: BASE_URL + `plantas/get_plants`,
        method: 'GET',
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        success: function(response) {
            if (response.success) {
                var plant = response.plants.find(p => p.id == id);
                if (plant) {
                    $('#editPlantId').val(plant.id);
                    $('#editPlantName').val(plant.nombre_comun);
                    $('#editPlantTecnico').val(plant.nombre_tecnico || '');
                    $('#editPlantSpecies').val(plant.especie_id || '');

                    if (plant.imagen) {
                        $('#editImageCurrent img').attr('src', BASE_URL + plant.imagen);
                        $('#editImageCurrent').show();
                    } else {
                        $('#editImageCurrent').hide();
                    }

                    $('#editPlantModal').modal('show');
                }
            }
        },
        error: handleAjaxError
    });
});

// === ELIMINAR (CONFIRMAR) ===
$(document).on('click', '.delete-btn', function() {
    var id = $(this).data('id');

    confirmAction('¿Desactivar planta?', 'Se desactivará la planta seleccionada.', function() {
        $.ajax({
            url: BASE_URL + 'plantas',
            method: 'POST',
            data: { id: id, action: 'delete_ajax' },
            headers: { 'X-Requested-With': 'XMLHttpRequest' },
            success: function(response) {
                if (response.success) {
                    showToast('success', response.message);
                    dataTable.ajax.reload();
                } else if (response.type === 'foreign_key') {
                    showToast('error', 'No se puede eliminar: tiene registros asociados.');
                } else {
                    showToast('error', response.message);
                }
            },
            error: handleAjaxError
        });
    });
});

// === PREVISUALIZACIÓN DE IMAGEN ===
function initImagePreview() {
    $('#addPlantImage').on('change', function() {
        previewImage(this, '#addPlantPreview');
    });
    $('#editPlantImage').on('change', function() {
        previewImage(this, '#editPlantPreview');
    });
}

function previewImage(input, previewSelector) {
    var file = input.files[0];
    if (file) {
        var reader = new FileReader();
        reader.onload = function(e) {
            $(previewSelector).attr('src', e.target.result).show();
        };
        reader.readAsDataURL(file);
    }
}

// === LIGHTBOX ===
window.openLightbox = function(src) {
    $('#lightboxImg').attr('src', src);
    $('#imageLightbox').modal('show');
};
```

### Archivos JavaScript en el proyecto:

| Archivo | Módulo | Funciones |
|---------|--------|-----------|
| `plants.js` | Plantas | CRUD, imagen, lightbox |
| `species.js` | Especies | CRUD básico |
| `batches.js` | Lotes | CRUD, filtro por planta |
| `supplies.js` | Insumos | CRUD, alerta stock mínimo |
| `tools.js` | Herramientas | CRUD |
| `employees.js` | Trabajadores | CRUD |
| `clients.js` | Clientes | CRUD |
| `suppliers.js` | Proveedores | CRUD |
| `tasks.js` | Tareas | CRUD + consumos + herramientas |
| `locations.js` | Ubicaciones | CRUD |
| `compras.js` | Compras | Formulario complejo con items dinámicos |
| `ventas.js` | Ventas | POS, búsqueda de lotes, pagos múltiples |
| `dashboard.js` | Dashboard | Charts.js, inicialización |
| `reports.js` | Reportes | Selector de módulo, filtros, exportar PDF |
| `inventario.js` | Inventario | Ajustes de stock |
| `usuarios.js` | Usuarios | CRUD + asignación de roles |
| `roles.js` | Roles | CRUD + permisos checkboxes |
| `auditlog.js` | Auditoría | Tabla de logs |
| `notifications.js` | Notificaciones | Polling cada 5s |
| `prices.js` | Precios | Cálculo, histórico |
| `backups.js` | Backups | Descarga de respaldos |
| `ampliacion.js` | Ampliación | Movimiento entre ubicaciones |
| `cuentas-cobrar.js` | Ctas Cobrar | Pagos, estado |
| `cuentas-pagar.js` | Ctas Pagar | Pagos, estado |
| `seed-collection.js` | Recolección | Registro de semillas |
| `trazabilidad.js` | Trazabilidad | Historial fitosanitario |
| `mermas.js` | Mermas | Registro de pérdidas |
| `ornatos.js` | Ornatos | Gestión |
| `unit-measures.js` | Unidades Medida | CRUD básico |

---

## 5. Datos pasados desde PHP a JavaScript

Tres mecanismos para pasar datos del servidor al cliente:

### 1. Variables globales en window (compras.php):
```php
<script>
window.UBICACIONES = <?= json_encode(array_map(function($u) {
    return ['id' => $u['id'], 'nombre' => $u['nombre_ubicacion']];
}, $ubicaciones)) ?>;
</script>
```

### 2. Constantes PHP en data-attributes:
```php
<!-- En el botón crear -->
<button class="btn btn-primary" data-base-url="<?= BASE_URL ?>">
```

### 3. Session en la vista:
```php
<?php
$userName = $_SESSION['user_nombre'] ?? 'Usuario';
$userInitial = strtoupper(substr($userName, 0, 1));
?>
```

---

## 6. Notificaciones — Polling Automático

Se incluye en todas las vistas del dashboard:

```php
<script src="<?= BASE_URL ?>public/assets/js/dashboard/notifications.js"></script>
```

```javascript
// notifications.js
function checkNotifications() {
    $.ajax({
        url: BASE_URL + 'notificaciones/check',
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        success: function(response) {
            if (response.success && response.count > 0) {
                $('#notifBadge').text(response.count).show();
                // Actualizar dropdown si existe
            }
        }
    });
}

// Polling cada 5 segundos
setInterval(checkNotifications, 5000);
```

---

## 7. Sidebar: `app/views/partials/sidebar.php`

```php
<?php
$currentPage = $currentPage ?? 'dashboard';
$menu = [
    'dashboard' => ['label' => 'Dashboard', 'icon' => 'fas fa-home', 'url' => 'dashboard'],
    'Producción' => [
        'plants'    => ['label' => 'Plantas',      'icon' => 'fas fa-leaf',        'url' => 'dashboard/plants'],
        'species'   => ['label' => 'Especies',     'icon' => 'fas fa-seedling',    'url' => 'dashboard/species'],
        'batches'   => ['label' => 'Lotes',        'icon' => 'fas fa-boxes',       'url' => 'dashboard/batches'],
        'prices'    => ['label' => 'Precios',      'icon' => 'fas fa-tag',         'url' => 'dashboard/prices'],
    ],
    'Inventario' => [
        'supplies'  => ['label' => 'Insumos',      'icon' => 'fas fa-toolbox',     'url' => 'dashboard/supplies'],
        'tools'     => ['label' => 'Herramientas', 'icon' => 'fas fa-wrench',      'url' => 'dashboard/tools'],
        'inventario'=> ['label' => 'Ajustes',      'icon' => 'fas fa-chart-simple','url' => 'dashboard/inventario'],
    ],
    'Comercial' => [
        'clients'   => ['label' => 'Clientes',     'icon' => 'fas fa-users',       'url' => 'dashboard/clients'],
        'suppliers' => ['label' => 'Proveedores',  'icon' => 'fas fa-truck',       'url' => 'dashboard/suppliers'],
        'ventas'    => ['label' => 'Ventas',       'icon' => 'fas fa-shopping-cart','url'=> 'dashboard/ventas'],
        'compras'   => ['label' => 'Compras',      'icon' => 'fas fa-file-invoice','url'=> 'dashboard/compras'],
    ],
    // ... más secciones
];
?>
```

---

## 8. Recursos CSS y JS: `app/views/common/links.php`

```php
<?php
// Variables $css_links y $scripts_links usadas en todas las vistas

$css_links = '
<link rel="icon" type="image/x-icon" href="' . BASE_URL . 'public/assets/images/favicon.ico">
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.datatables.net/1.13.6/css/jquery.dataTables.min.css">
<link rel="stylesheet" href="https://cdn.datatables.net/responsive/2.5.0/css/responsive.dataTables.min.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.2/css/all.min.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/sweetalert2@11/dist/sweetalert2.min.css">
<link rel="stylesheet" href="' . BASE_URL . 'public/assets/css/sidebar.css">
<link rel="stylesheet" href="' . BASE_URL . 'public/assets/css/styles.css">
';

$scripts_links = '
<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
<script src="https://cdn.datatables.net/1.13.6/js/jquery.dataTables.min.js"></script>
<script src="https://cdn.datatables.net/responsive/2.5.0/js/dataTables.responsive.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
';
?>
```

---

## 9. Recuperación de Contraseña — Flujo Completo

```php
// LoginController.php
function recuperar() {
    $email = $_POST['email'];
    // 1. Validar reCAPTCHA
    // 2. Buscar usuario por email en SysInescolara-Seguridad
    // 3. Generar token: bin2hex(random_bytes(32))
    // 4. Guardar en password_resets (token, email, expiry)
    // 5. Enviar email con PHPMailer (SMTP pendiente)
    // 6. Mostrar mensaje de éxito
}
```
