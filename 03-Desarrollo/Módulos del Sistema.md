# Módulos del Sistema

> 🎓 **Lo que aprenderás aquí:** Cómo se organiza un sistema real en módulos funcionales. 34 módulos en 8 áreas de negocio. Cada ficha te muestra: URL, controlador, modelo, BD afectada y flujo de datos. Perfecto para entender cómo se estructura un proyecto grande.

## Visión General

SYSINECOLARA (Sistema Integral para la Evaluación y Control de Recursos Agrícolas) es una aplicación web MVC para la gestión integral de un vivero. Está compuesta por **34 módulos funcionales** agrupados en 8 áreas de negocio.

---

## 1. Dashboard

**URL:** `/dashboard`
**Controlador:** DashboardController (carga vistas) + DashboardData (KPIs)
**Vista:** `dashboard/index.php`
**JS:** `dashboard.js`

### Funcionalidad
Panel principal con indicadores clave organizados en secciones:

**KPIs (16 indicadores):**
- Producción: Plantas, Especies, Lotes, Tareas Pendientes
- Inventario: Insumos, Herramientas, Alertas de Stock
- Comercial: Clientes, Ventas (total + Bs.), Compras (total + Bs.), Cuentas por Cobrar
- Personal: Empleados, Proveedores, Precios Vigentes, Reportes

**Componentes visuales:**
- Welcome Banner con gradiente verde-dorado y avatar del usuario
- Quick Actions (7 accesos directos a funciones comunes)
- Gráficos Chart.js (Plantas por Especie — doughnut, Nivel de Inventario — bar)
- Actividad Reciente (feed con iconos por tipo de acción CREATE/UPDATE/DELETE/LOGIN)
- Tareas Pendientes (lista con badges de estado y fecha de vencimiento)
- Alertas de Stock (insumos y lotes por debajo del mínimo)

### Flujo de carga
```
DashboardController::index()
  → dashboardCheckPermiso('DASHBOARD_VIEW')
  → DashboardData::getStats()          → 12+ KPIs
  → DashboardData::getRecentActivity() → últimos 10 eventos
  → DashboardData::getLowStockLots()   → lotes con stock bajo
  → DashboardData::getLowStockSupplies() → insumos con stock bajo
  → DashboardData::getPlantsBySpecies() → datos para gráfico
  → DashboardData::getInventorySummary() → datos para gráfico
  → DashboardData::getPendingTasks()   → tareas no completadas
  → require index.php
```

**Nota:** DashboardController también funciona como **router secundario** cargando vistas de otros módulos (dashboard/plants, dashboard/compras, etc.) con verificación de permisos.

---

## 2. Producción

### 2.1 Plantas
**URL:** `/plantas` | **Controlador:** PlantasController | **Modelo:** Plant | **BD:** `plantas`

Catálogo base del vivero. Cada planta pertenece a una especie y puede tener múltiples lotes.
- CRUD completo con 7 columnas (imagen, nombre común, técnico, especie, stock, precio, acciones)
- Subida de imágenes con previsualización y lightbox
- Soft delete con verificación de FK constraint (no eliminar si tiene lotes)
- Exportable a DataTable

### 2.2 Especies
**URL:** `/especies` | **Controlador:** SpeciesController | **Modelo:** Species | **BD:** `especie`

Catálogo botánico. Las plantas se agrupan por especie.
- CRUD básico (2 campos: nombre, descripción)
- Selector en formulario de plantas

### 2.3 Lotes
**URL:** `/lotes` | **Controlador:** BatchesController | **Modelo:** Batch | **BD:** `lote`

Lotes de producción. Stock controlado por trigger `actualizar_stock_lote`.
- CRUD con selección de planta
- Stock actual automático (trigger en INSERT/UPDATE/DELETE de `movimiento_planta_detalle`)
- Alerta de stock bajo configurable por especie

### 2.4 Precios
**URL:** `/precios` | **Controlador:** PricesController | **Modelo:** PriceCalculation | **BD:** `calculo_precio`

Cálculo de precio sugerido por lote con histórico.
- Campos: costo mano de obra, costo total insumos, % ganancia, cantidad base
- Múltiples cálculos por lote (se removió validación `existsByBatch`)
- Captura de `lastInsertId()` **antes** de commit (fix importante)

### 2.5 Ampliación de Cultivo
**URL:** `/ampliacion` | **Controlador:** AmpliacionController | **Modelo:** Ampliacion | **BD:** `movimiento_planta`

Movimiento de plantas entre ubicaciones.
- Registra origen y destino
- Reduce stock de origen, aumenta de destino

### 2.6 Ornatos
**URL:** `/ornatos` | **Controlador:** OrnatosController | **Modelo:** Ornato | **BD:** `ornatos`

Gestión de plantas ornamentales. Submódulo especializado.

---

## 3. Inventario

### 3.1 Insumos
**URL:** `/insumos` | **Controlador:** SuppliesController | **Modelo:** Supplies | **BD:** `insumo`

CRUD de insumos (fertilizantes, sustratos, químicos, etc.).
- Campos: nombre, tipo, unidad de medida, stock actual/stock mínimo
- Alerta visual cuando stock_actual < stock_minimo

### 3.2 Herramientas
**URL:** `/herramientas` | **Controlador:** ToolsController | **Modelo:** Tool | **BD:** `herramienta`

CRUD de herramientas y equipos.
- Estado (disponible/en_uso/mantenimiento)
- Registro de uso ligado a tareas

### 3.3 Ajustes de Inventario
**URL:** `/inventario` | **Controlador:** InventarioController | **Modelo:** Inventory | **BD:** `ajuste_inventario`

Ajustes manuales de stock de insumos y herramientas.
- Razón del ajuste (pérdida, error de conteo, etc.)
- Sin aprobación requerida (mejora pendiente)

---

## 4. Comercial

### 4.1 Clientes
**URL:** `/clientes` | **Controlador:** ClientsController | **Modelo:** Client | **BD:** `cliente`

CRUD con campos: nombre, teléfono, dirección, email, RFC, tipo (física/moral).

### 4.2 Proveedores
**URL:** `/proveedores` | **Controlador:** SuppliersController | **Modelo:** Supplier | **BD:** `proveedor`

CRUD con campos: nombre, teléfono, dirección, email, RFC.

### 4.3 Ventas (POS)
**URL:** `/ventas` | **Controlador:** VentasController | **Modelo:** Venta | **BD:** `venta` + `venta_detalle` + `pago_venta`

**Punto de Venta completo.**
- Búsqueda de lotes disponibles por nombre de planta (mín. 2 caracteres)
- Búsqueda de clientes
- Múltiples métodos de pago: efectivo, transferencia, pago_móvil, punto
- Validación de referencias: exactamente 6 dígitos numéricos
- Tipos de venta: contado o crédito (genera cuenta por cobrar)
- Desglose de IVA (divide entre 1.16)
- Generación de comprobante PDF descargable (Dompdf)

### 4.4 Compras
**URL:** `/compras` | **Controlador:** ComprasController | **Modelo:** Purchase | **BD:** `compra` + `compra_detalle`

Registro de compras con **FKs reales** a insumos, herramientas y plantas.
- Items dinámicos (agregar/quitar filas desde JS)
- Estados: pendiente, recibida, cancelada
- `fecha_recepcion` para control de entregas
- Aplicación de stock al marcar como recibida
- Creación automática de cuenta por pagar

### 4.5 Cuentas por Cobrar
**URL:** `/cuentas-cobrar` | **Controlador:** Cuentas_cobrarController | **Modelo:** CuentaCobrar | **BD:** `pago_venta`

Gestión de cuentas por cobrar generadas en ventas a crédito.
- Estados: pendiente, pagada, vencida
- Pagos parciales con 4 métodos
- Validación de referencia de 6 dígitos en transferencias/pago móvil
- DataTable server-side (draw, start, length, search)
- Estadísticos: total pendiente, total pagado, mora

### 4.6 Cuentas por Pagar
**URL:** `/cuentas-pagar` | **Controlador:** CuentasPagarController | **Modelo:** CuentaPagar | **BD:** `pago_compra`

Gestión de cuentas por pagar generadas en compras.
- Estados: pendiente, pagada
- Pagos parciales con validación de saldo
- Anulación de pagos

---

## 5. Operaciones

### 5.1 Trabajadores
**URL:** `/trabajadores` | **Controlador:** EmployeesController | **Modelo:** Employee | **BD:** `trabajadores`

CRUD de empleados. Campos: nombre, puesto, teléfono, email, fecha_ingreso, activo.

### 5.2 Tareas
**URL:** `/tareas` | **Controlador:** TasksController | **Modelo:** Task | **BD:** `asignar_tarea` + `consumo_insumos` + `uso_herramienta`

CRUD de tareas con asignación a trabajadores y consumos.
- Estados: pendiente, en_progreso, completada, cancelada
- Asignación con consumos de insumos (valida stock disponible)
- Registro de uso de herramientas (verifica estado "disponible")
- Actualización de estado de herramienta post-uso ("ok", "danada", "perdida")
- Vista kanban-light en dashboard

**Flujo transaccional:**
```
assignTaskWithConsumptions()
  → INSERT asignar_tarea
  → INSERT consumo_insumos (por cada insumo)
  → UPDATE insumo SET stock_actual = stock_actual - cantidad
  → INSERT uso_herramienta + UPDATE herramienta SET estado
  → commit / rollback
```

### 5.3 Ubicaciones
**URL:** `/ubicaciones` | **Controlador:** LocationsController | **Modelo:** Location | **BD:** `ubicacion`

CRUD de ubicaciones físicas (invernaderos, almacenes, áreas de cultivo).

---

## 6. Calidad

### 6.1 Trazabilidad
**URL:** `/trazabilidad` | **Controlador:** TrazabilidadController | **Modelo:** Trazabilidad | **BD:** `trazabilidad`

Historial fitosanitario de plantas y lotes. Registro de tratamientos, plagas, enfermedades.

### 6.2 Mermas
**URL:** `/mermas` | **Controlador:** MermasController | **Modelo:** Merma | **BD:** `mermas_historico`

Registro de pérdidas de plantas con causa, cantidad, fecha y lote afectado.

### 6.3 Recolección de Semillas
**URL:** `/recoleccion` | **Controlador:** RecoleccionController | **Modelo:** SeedCollection | **BD:** `recoleccion_semillas`

Registro de recolección de semillas con campo `activo` (soft delete).

---

## 7. Administración

### 7.1 Usuarios
**URL:** `/usuarios` | **Controlador:** UserController | **Modelo:** User | **BD:** `SysInescolara-Seguridad.usuarios`

CRUD de usuarios con asignación de rol.

### 7.2 Roles
**URL:** `/roles` | **Controlador:** RolesController | **Modelo:** Role | **BD:** `SysInescolara-Seguridad.roles`

CRUD de roles con permisos granulares. Los códigos de permiso se asignan como checkboxes.

### 7.3 Unidades de Medida
**URL:** `/unidades-medida` | **Controlador:** UnitmeasuresController | **Modelo:** UnidadMedida | **BD:** `unidad_medida`

CRUD de unidades (kg, g, l, ml, pieza, etc.)

### 7.4 Auditoría
**URL:** `/auditoria` | **Controlador:** AuditlogController | **Modelo:** AuditLog | **BD:** `SysInescolara-Seguridad.auditoria_logs`

Bitácora de todas las operaciones del sistema.
- Registro automático en CREATE, UPDATE, DELETE, LOGIN, LOGOUT
- Campos: usuario, acción, tabla, id_registro, fecha, detalle (JSON)

### 7.5 Backups
**URL:** `/backups` | **Controlador:** BackupsController | **Modelo:** — | **BD:** —

Gestión de respaldos. Exportación manual + descarga.

### 7.6 Notificaciones
**URL:** `/notificaciones` | **Controlador:** NotificationsController | **Modelo:** Notification | **BD:** `SysInescolara-Seguridad.notificaciones`

Sistema de polling cada 5 segundos. Alertas de stock bajo, tareas pendientes, cuentas vencidas.

### 7.7 Reportes
**URL:** `/reportes` | **Controlador:** ReportsController | **Modelo:** Reports | **BD:** 34 módulos

Reportes dinámicos con filtro de tiempo y exportación PDF.
- Selector de módulo entre 34 tablas
- Presets de tiempo: Todo, Hoy, 7d, 30d, Año, Personalizado
- Mapeo de campo de fecha según módulo
- Tabla dinámica + gráfico Chart.js

---

## 8. Seguridad

### 8.1 Login
**URL:** `/login` | **Controlador:** LoginController | **Modelo:** User | **BD:** SysInescolara-Seguridad

Autenticación con:
- reCAPTCHA v2 (Google)
- `password_verify()` contra hash en BD
- `session_regenerate_id()` post-login
- Carga de permisos del rol en `$_SESSION['user_permisos']`

### 8.2 Verificación de Sesión
**URL:** `/auth` | **Controlador:** AuthController

Endpoint AJAX que verifica si la sesión está activa. Usado por JS para redirigir a login si expiró.

### 8.3 Recuperación de Contraseña
**URL:** `/recuperar-password` | **Controlador:** RecuperarpasswordController | **Modelo:** PasswordReset | **BD:** SysInescolara-Seguridad

Flujo implementado:
1. Usuario ingresa email
2. Se genera token con `bin2hex(random_bytes(32))`
3. Se guarda en `password_resets` con expiry
4. **SMTP pendiente de configurar** para envío de email

---

## Tabla Resumen

| Área | Módulos | Tipo |
|------|---------|------|
| Dashboard | Dashboard | Sistema |
| Producción | Plantas, Especies, Lotes, Precios, Ampliación, Ornatos | CRUD + Transaccional |
| Inventario | Insumos, Herramientas, Ajustes | CRUD + Transaccional |
| Comercial | Clientes, Proveedores, Ventas, Compras, Ctas Cobrar, Ctas Pagar | CRUD + Transaccional |
| Operaciones | Trabajadores, Tareas, Ubicaciones | CRUD |
| Calidad | Trazabilidad, Mermas, Recolección | Transaccional |
| Administración | Usuarios, Roles, Unidades, Auditoría, Backups, Notificaciones, Reportes | CRUD + Sistema |
| Seguridad | Login, Auth, Recuperar Password | Seguridad |
