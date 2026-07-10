# Frontend: HTML, CSS, JavaScript y AJAX (con SYSINECOLARA)

> **Objetivo:** Aprender cómo funciona el frontend del proyecto: Bootstrap, DataTables, jQuery, AJAX y Chart.js, usando el código real de plants.js y plants.php.

---

## 1. HTML: La Estructura de una Página

Cada vista en SYSINECOLARA sigue esta estructura (de `plants.php`):

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Plantas - INECOLARA</title>
    <!-- CSS cargado desde links.php -->
    <style>
        /* Estilos específicos de esta página */
    </style>
</head>
<body>
    <!-- Sidebar (navegación) -->
    <?php include_once __DIR__ . '/../partials/sidebar.php'; ?>

    <!-- Contenido principal -->
    <main class="main-content">
        <!-- Header con título y botón -->
        <div class="d-flex justify-content-between align-items-center mb-4">
            <h1>Catálogo de Plantas</h1>
            <button class="btn btn-primary" id="btnAddPlant">
                <i class="fas fa-plus"></i> Nueva Planta
            </button>
        </div>

        <!-- Tabla (viene vacía, JS la llena) -->
        <table id="plantsTable">
            <thead>
                <tr>
                    <th>Imagen</th>
                    <th>Nombre Común</th>
                    <th>Acciones</th>
                </tr>
            </thead>
            <tbody></tbody>  <!-- JS llena esto -->
        </table>
    </main>

    <!-- Modal (ventana emergente) -->
    <div class="modal fade" id="addPlantModal">
        <form id="addPlantForm">
            <input type="text" name="nombre_comun" required>
            <button type="submit">Guardar</button>
        </form>
    </div>

    <!-- JavaScript -->
    <script type="module" src="plants.js"></script>
</body>
</html>
```

---

## 2. CSS: Bootstrap 5

El proyecto usa **Bootstrap 5** para el diseño. No escribe CSS desde cero.

```html
<!-- Clases de Bootstrap que verás siempre: -->
<div class="container">        <!-- Contenedor con márgenes -->
<div class="row">              <!-- Fila (grid de 12 columnas) -->
<div class="col-md-6">         <!-- Columna que ocupa la mitad -->
<button class="btn btn-primary">  <!-- Botón azul -->
<button class="btn btn-danger">   <!-- Botón rojo -->
<table class="table table-striped">  <!-- Tabla con franjas -->
<div class="card shadow-sm">    <!-- Tarjeta con sombra -->
<span class="badge bg-success"> <!-- Etiqueta verde -->
```

**Ejemplo real** (de compras.php):
```html
<div class="row g-3">  <!-- g-3 = gap (espacio) de 3 entre columnas -->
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
</div>
```

---

## 3. JavaScript y jQuery

### ¿Qué es jQuery?
Es una librería que simplifica JavaScript. Donde JS puro haría:
```javascript
document.getElementById('btnAddPlant')
```
jQuery hace:
```javascript
$('#btnAddPlant')
```

### El "document ready" (esperar a que la página cargue):
```javascript
// Código real de plants.js:
$(document).ready(function () {
    // Todo lo que está aquí se ejecuta DESPUÉS
    // de que la página HTML terminó de cargar
    initDataTable();
    initFormEvents();
});
```

---

## 4. DataTables (Tablas Poderosas)

DataTables convierte una tabla HTML simple en una tabla con búsqueda, ordenamiento, paginación.

### Inicialización (de `plants.js`):
```javascript
plantsTable = $('#plantsTable').DataTable({
    ajax: {
        url: `${baseUrl}?action=get_plants`,
        method: 'GET',
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        dataSrc: 'plants',  // Los datos vienen de response.plants
    },
    columns: [
        { 
            data: 'imagen',
            render: function(data) {
                // render: personaliza cómo se muestra la celda
                return `<img src="${url}" class="plant-thumb">`;
            }
        },
        { data: 'nombre_comun' },  // Columna directa
        {
            data: 'precio_vigente',
            render: data => data 
                ? `Bs. ${parseFloat(data).toFixed(2)}` 
                : '<span class="text-muted">—</span>'
        },
        {
            data: null,  // null = usa toda la fila
            render: function(data) {
                return `
                    <button class="btn-edit" data-id="${data.id}">Editar</button>
                    <button class="btn-delete" data-id="${data.id}">Eliminar</button>
                `;
            }
        },
    ],
    pageLength: 10,
    language: {
        url: '//cdn.datatables.net/plug-ins/1.13.6/i18n/es-ES.json'
        // Traduce DataTable al español
    },
});
```

### El flujo completo de DataTable:
```
1. PHP: Plant::getAll() → SELECT ... FROM plantas
2. PHP: jsonResponse(['plants' => $data])
3. JS: DataTable recibe el JSON
4. JS: Para cada fila, ejecuta render() en cada columna
5. JS: Dibuja la tabla en el HTML
```

---

## 5. AJAX — Comunicación sin Recargar

AJAX permite enviar datos al servidor SIN recargar la página.

### Enviar formulario (de `plants.js`):
```javascript
$('#addPlantForm').on('submit', function (e) {
    e.preventDefault();  // ← Evita que el formulario recargue la página

    const formData = new FormData(this);  // Toma todos los campos del form

    $.ajax({
        url: `${baseUrl}?action=add_ajax`,  // ¿A dónde?
        method: 'POST',                      // ¿Cómo?
        data: formData,                      // ¿Qué datos?
        processData: false,   // ← Importante para FormData
        contentType: false,   // ← Importante para FormData
        headers: { 
            'X-Requested-With': 'XMLHttpRequest'  // ← Esto dice "soy AJAX"
        },
        dataType: 'json',
    })
    .done(function(response) {
        if (response.success) {
            Helpers.toast('success', 'Planta agregada');
            $('#addPlantModal').modal('hide');  // Cerrar modal
            plantsTable.ajax.reload();           // Recargar tabla
        } else {
            Helpers.toast('error', response.message);
        }
    })
    .fail(function(err) {
        Helpers.toast('error', 'Error de conexión');
    });
});
```

### Cómo se recibe del lado del servidor (PHP):
```php
// En PlantasController.php:
function add_ajax(): void {
    checkModuleAuth();
    checkPermisoOrFail('PLANTAS_CREATE');

    try {
        $data = validateAndSanitize([...]);
        $plant = new Plant();
        $plant->add($data['nombre_comun'], ...);
        
        AuditLog::record('CREATE', 'plantas', $newId, null, $data);

        jsonResponse(['success' => true, 'message' => 'Planta creada']);
        //       ↑ Esto es lo que .done() recibe como response
    } catch (\Exception $e) {
        handleError($e, true);
    }
}
```

### Diagrama del viaje de datos:
```
NAVEGADOR                          SERVIDOR (PHP)
   │                                    │
   │── $.ajax({url, data}) ──────────→  │
   │                                    │── checkModuleAuth()
   │                                    │── checkPermisoOrFail()
   │                                    │── $plant->add(...)
   │                                    │── AuditLog::record(...)
   │                                    │── jsonResponse([...])
   │                                    │
   │←── {success: true, message: "..."} │
   │                                    │
   │── .done() → mostrar toast           │
   │── .reload() → recargar tabla        │
```

---

## 6. Eventos en JavaScript

### Click en botones dinámicos:
```javascript
// Así se manejan clicks en botones que fueron creados
// DINÁMICAMENTE (por DataTable en este caso):
$(document).on('click', '.btn-edit', function () {
    const id = $(this).data('id');
    const nombre = $(this).data('nombre_comun');

    $('#editPlantId').val(id);
    $('#editPlantName').val(nombre);
    // data-* se lee con .data('nombre')
});
```

### Eventos de formularios:
```javascript
$('#addPlantForm').on('submit', function(e) {
    e.preventDefault();  // ← EVITA RECARGAR LA PAGINA
    // ... ajax call ...
});

$('#addPlantModal').on('hidden.bs.modal', function() {
    // Cuando se cierra el modal, limpiar el formulario
    Helpers.resetForm($(this).find('form'));
});
```

---

## 7. Modales de Bootstrap (Ventanas Emergentes)

Los modales son las ventanitas que aparecen encima de la página.

### HTML del modal (de `plants.php`):
```html
<div class="modal fade" id="addPlantModal">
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
                        <input type="text" class="form-control" name="nombre_comun" required>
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

### Cómo se abre/cierra con JS:
```javascript
// Abrir:
$('#addPlantModal').modal('show');

// Cerrar:
$('#addPlantModal').modal('hide');
```

---

## 8. SweetAlert2 — Confirmaciones Bonitas

```javascript
// Código real de plants.js (confirmación de eliminar):
Helpers.confirmDialog(
    '¿Eliminar planta?',           // Título
    '¿Deseas eliminar esta planta?', // Mensaje
    function() {
        // Si confirma, ejecutar AJAX
        $.ajax({ url: '...', method: 'POST', data: { id: id } });
    },
    'Sí, eliminar'  // Texto del botón de confirmación
);
```

Se ve así:
```
┌──────────────────────────────┐
│  🗑️  ¿Eliminar planta?       │
│                              │
│  ¿Deseas eliminar Rosa?      │
│                              │
│     [Cancelar]  [Sí, eliminar] │
└──────────────────────────────┘
```

---

## 9. Chart.js — Gráficos

El dashboard usa Chart.js para dos gráficos:

```javascript
// Gráfico de dona (plantas por especie):
new Chart(ctx, {
    type: 'doughnut',
    data: {
        labels: ['Rosáceas', 'Cactáceas', 'Orquídeas'],
        datasets: [{
            data: [12, 8, 5],  // Cantidades
            backgroundColor: ['#4CAF50', '#FF9800', '#9C27B0'],
        }]
    }
});
```

```
      ╭──────────╮
     ╱  Rosáceas  ╲     ← Porción más grande (12)
    │    (48%)      │
     ╲  Cactáceas  ╱
      ╰──────────╯
         └── Cada color es una especie
```

---

## 10. Polling de Notificaciones

El proyecto verifica notificaciones cada 5 segundos SIN recargar:

```javascript
// notifications.js:
function checkNotifications() {
    $.ajax({
        url: BASE_URL + 'notificaciones/get_unread',
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        success: function(response) {
            if (response.count > 0) {
                $('#notifBadge').text(response.count).show();
            }
        }
    });
}

// Se ejecuta cada 5 segundos:
setInterval(checkNotifications, 5000);
```

---

## 11. ES Modules (import/export)

El JS moderno del proyecto usa módulos:

```javascript
// plants.js:
import * as Helpers from '../utils/helpers.js';
import * as Ajax from '../utils/ajax-handler.js';

// helpers.js:
export function toast(type, message) { ... }
export function confirmDialog(title, msg, callback) { ... }
export function escapeHtml(text) { ... }
export function formatCurrencyBs(amount) { ... }
```

**¿Por qué módulos?** Organización: cada helpers.js exporta funciones que se reusan en 28 archivos JS.

---

## 12. Resumen: Cómo funciona una página

```
1. USUARIO escribe URL: /dashboard/plants

2. PHP (DashboardController::plantas())
   → Verifica sesión y permisos
   → Carga especies para el combo
   → require 'plants.php' (HTML)

3. HTML se envía al navegador
   → Incluye <script src="plants.js">

4. Navegador ejecuta plants.js
   → $(document).ready(function() {
   →   initDataTable();
   → });

5. DataTable hace AJAX a /plantas?action=get_plants
   → PHP devuelve JSON con todas las plantas
   → DataTable dibuja la tabla

6. USUARIO hace clic en "Nueva Planta"
   → Abre modal (Bootstrap)
   → Llena formulario
   → Submit → AJAX → PHP guarda → respuesta → toast
```

---

> **Siguiente paso:** [[Seguridad Web]] — autenticación, reCAPTCHA, permisos y sesiones.
