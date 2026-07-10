# 📋 Cheat Sheets — Referencia Rápida

> Para buscar rápido durante el estudio o la defensa.

---

## 1. 🧭 Todas las Rutas del Sistema

### CRUD Base (10 módulos)

| URL | Controlador | Modelo |
|-----|-------------|--------|
| `/plantas` | `PlantasController` | `Planta` |
| `/especies` | `EspeciesController` | `Especie` |
| `/lotes` | `LotesController` | `Lote` |
| `/insumos` | `InsumosController` | `Insumo` |
| `/herramientas` | `HerramientasController` | `Herramienta` |
| `/trabajadores` | `TrabajadoresController` | `Trabajador` |
| `/clientes` | `ClientesController` | `Cliente` |
| `/proveedores` | `ProveedoresController` | `Proveedor` |
| `/tareas` | `TareasController` | `Tarea` |
| `/unidades-medida` | `UnitMeasuresController` | `UnidadMedida` |

### Transaccionales (9 módulos)

| URL | Controlador | Modelos que usa |
|-----|-------------|-----------------|
| `/compras` | `ComprasController` | Compra, CompraDetalle, CuentasPagar |
| `/ventas` | `VentasController` | Venta, DetalleVenta |
| `/precios` | `PricesController` | CalculoPrecio, Lote, Planta |
| `/inventario` | `InventarioController` | MovimientoPlanta, AjusteInventario |
| `/ampliacion` | `AmpliacionController` | MovimientoPlanta |
| `/ornatos` | `OrnatosController` | MovimientoPlanta |
| `/trazabilidad` | `TrazabilidadController` | Trazabilidad |
| `/mermas` | `MermasController` | MermasHistorico |
| `/recoleccion` | `RecoleccionController` | RecoleccionSemillas |

### Seguridad (5 módulos)

| URL | Controlador | Función |
|-----|-------------|---------|
| `/usuarios` | `UsuariosController` | CRUD usuarios |
| `/roles` | `RolesController` | CRUD roles + asignación permisos |
| `/login` | `LoginController` | Autenticación |
| `/recuperar-password` | `RecuperarPasswordController` | Reset de contraseña |
| `/logout` | `LoginController` | Cerrar sesión |

### Sistema (8 módulos)

| URL | Controlador |
|-----|-------------|
| `/dashboard` | `DashboardController` |
| `/auditoria` | `AuditlogController` |
| `/respaldos` | `BackupsController` |
| `/notificaciones` | `NotificationsController` |
| `/reportes` | `ReportesController` |
| `/ubicaciones` | `LocationsController` |
| `/cuentas-cobrar` | `CuentasCobrarController` |
| `/cuentas-pagar` | `CuentasPagarController` |

### Públicos (3 módulos)

| URL | Controlador |
|-----|-------------|
| `/catalogo` | `CatalogoController` |
| `/servicios` | `ServiciosController` |
| `/contacto` | `ContactoController` |

---

## 2. 🔑 Los 47 Permisos

| Código | Descripción |
|--------|-------------|
| `ver_usuarios` | Ver listado de usuarios |
| `crear_usuarios` | Crear nuevos usuarios |
| `editar_usuarios` | Editar usuarios existentes |
| `eliminar_usuarios` | Eliminar/desactivar usuarios |
| `ver_roles` | Ver roles |
| `crear_roles` | Crear roles |
| `editar_roles` | Editar roles |
| `eliminar_roles` | Eliminar roles |
| `asignar_permisos` | Asignar permisos a roles |
| `ver_plantas` | Ver inventario de plantas |
| `crear_plantas` | Agregar plantas |
| `editar_plantas` | Editar plantas |
| `eliminar_plantas` | Eliminar plantas |
| `ver_especies` | Ver catálogo de especies |
| `crear_especies` | Agregar especies |
| `editar_especies` | Editar especies |
| `eliminar_especies` | Eliminar especies |
| `ver_lotes` | Ver lotes |
| `crear_lotes` | Crear lotes |
| `editar_lotes` | Editar lotes |
| `eliminar_lotes` | Eliminar lotes |
| `ver_insumos` | Ver inventario de insumos |
| `crear_insumos` | Agregar insumos |
| `editar_insumos` | Editar insumos |
| `eliminar_insumos` | Eliminar insumos |
| `ver_herramientas` | Ver herramientas |
| `crear_herramientas` | Agregar herramientas |
| `editar_herramientas` | Editar herramientas |
| `eliminar_herramientas` | Eliminar herramientas |
| `ver_trabajadores` | Ver empleados |
| `crear_trabajadores` | Agregar empleados |
| `editar_trabajadores` | Editar empleados |
| `eliminar_trabajadores` | Eliminar empleados |
| `ver_clientes` | Ver clientes |
| `crear_clientes` | Agregar clientes |
| `editar_clientes` | Editar clientes |
| `eliminar_clientes` | Eliminar clientes |
| `ver_tareas` | Ver tareas |
| `crear_tareas` | Crear tareas |
| `editar_tareas` | Editar tareas |
| `eliminar_tareas` | Eliminar tareas |
| `ver_ventas` | Ver ventas |
| `crear_ventas` | Realizar ventas |
| `ver_compras` | Ver compras |
| `crear_compras` | Crear compras |
| `ver_reportes` | Ver reportes y dashboard |

---

## 3. 🛠️ Helpers Globales

### controller_helpers.php

| Función | Firma | Qué hace |
|---------|-------|----------|
| `jsonResponse` | `(array $data, int $code = 200): void` | Devuelve JSON + código HTTP |
| `handleError` | `(\Exception $e, bool $isAjax): void` | Error JSON o HTML según contexto |
| `isAjaxRequest` | `(): bool` | Detecta `X-Requested-With: XMLHttpRequest` |
| `checkModuleAuth` | `(): void` | Verifica sesión activa, redirige a login si no |
| `checkPermisoOrFail` | `(string $codigo): void` | Verifica permiso específico o 403 |
| `checkModuleAccess` | `(string $mod, string $acc): void` | Verifica permiso módulo:acción |
| `checkCsrf` | `(): void` | Valida token CSRF en POST no-AJAX |
| `getRequestData` | `(): array` | Obtiene datos POST/JSON/GET sanitizados |

### Auth.php — `SysInescolara\helpers\Auth`

| Método | Retorno | Qué hace |
|--------|---------|----------|
| `Auth::check()` | `bool` | ¿Hay sesión activa? (`$_SESSION['user_id']` existe) |
| `Auth::id()` | `int` | ID del usuario logueado |
| `Auth::name()` | `string` | Nombre del usuario |
| `Auth::email()` | `?string` | Email del usuario |
| `Auth::roleId()` | `int` | ID del rol |
| `Auth::isAdmin()` | `bool` | `roleId() === 1` |
| `Auth::permisos()` | `array` | Array de códigos de permiso |
| `Auth::hasPermiso($c)` | `bool` | `in_array($codigo, self::permisos())` |
| `Auth::attempt($u, $p)` | `bool` | Login: autentica y carga sesión |
| `Auth::logout()` | `void` | Destruye sesión y cookie |

### Csrf.php — `SysInescolara\helpers\Csrf`

| Método | Retorno | Qué hace |
|--------|---------|----------|
| `Csrf::generate()` | `string` | Crea token de 64 caracteres en `$_SESSION` |
| `Csrf::validate($t)` | `void` | Compara con `hash_equals()`; 419 si inválido |
| `Csrf::render()` | `string` | HTML: `<input type="hidden" name="_csrf_token">` |

---

## 4. 📐 Interfaces de Modelos

### `ReadableInterface` — Todos los modelos (33)

```php
interface ReadableInterface {
    public function getAll();           // SELECT WHERE activo=1
    public function getById($id);      // SELECT por PK
    public function getLastInsertId(); // Último ID AUTO_INCREMENT
}
```

### `DeletableInterface` — 11 modelos con soft delete

```php
interface DeletableInterface {
    public function delete($id);       // UPDATE activo=0
    public function exists($id);      // ¿Existe con activo=0?
    public function restore($id);     // UPDATE activo=1
}
```

### Métodos CRUD estándar

```php
getAll()      → SELECT ... WHERE activo = 1
getById($id)  → SELECT ... WHERE id = :id
add($data)    → INSERT preparado
update($id, $data) → UPDATE preparado
delete($id)   → UPDATE activo = 0  (o DELETE en transaccionales)
exists($id)   → SELECT id WHERE id = :id AND activo = 0
restore($id)  → UPDATE activo = 1
```

---

## 5. 🏷️ Modelos por Tipo de Operación

| Tipo | Modelos | Característica |
|------|---------|---------------|
| **CRUD simple** | Especie, Ubicacion, UnidadMedida, Cliente, Proveedor | Solo `ReadableInterface` |
| **CRUD + Soft Delete** | Planta, Lote, Insumo, Herramienta, Trabajador, Tarea | `ReadableInterface` + `DeletableInterface` |
| **Transaccional** | Compra, Venta, MovimientoPlanta, Trazabilidad | `beginTransaction` / `commit` / `rollback` |
| **Seguridad (BD2)** | Usuario, Role, AuditLog, PasswordReset | `new Database('security')` |
| **Estadísticas** | DashboardData, Reports | JOINs complejos, GROUP BY, KPIs |
| **Helper** | PasswordReset | Solo métodos específicos (createToken, validateToken) |

---

## 6. 🗄️ Tablas de BD — Referencia Rápida

### `sysinescolara` (23 tablas operativas)

| Tabla | FK a | Soft Delete |
|-------|------|-------------|
| `especie` | — | ✅ |
| `ubicacion` | — | ✅ |
| `unidad_medida` | — | ✅ |
| `plantas` | especie, ubicacion, lote | ✅ |
| `lote` | — | ✅ |
| `calculo_precio` | planta | ❌ |
| `insumo` | unidad_medida | ✅ |
| `herramienta` | — | ✅ |
| `trabajadores` | — | ✅ |
| `cliente` | — | ✅ |
| `proveedores` | — | ✅ |
| `tareas` | ubicacion | ✅ |
| `asignar_tarea` | tarea, trabajador | ❌ |
| `consumo_insumos` | tarea, insumo | ❌ |
| `uso_herramienta` | tarea, herramienta | ❌ |
| `compra` | proveedor | ❌ |
| `compra_detalle` | compra (FK real), insumo (FK real) | ❌ |
| `cuentas_pagar` | compra | ❌ |
| `pago_compra` | cuentas_pagar | ❌ |
| `venta` | cliente | ❌ |
| `detalle_venta` | venta, planta | ❌ |
| `pago_venta` | venta | ❌ |
| `trazabilidad` | planta, lote, ubicacion | ❌ |
| `mermas_historico` | planta, lote | ❌ |
| `movimiento_planta` | lote, ubicacion | ❌ |
| `movimiento_planta_detalle` | movimiento_planta, planta | ❌ |
| `ajuste_inventario` | lote, insumo | ❌ |

### `SysInescolara-Seguridad` (8 tablas)

| Tabla | FK a | Notas |
|-------|------|-------|
| `usuarios` | trabajador_id (referencial) | `password_hash`, email único |
| `roles` | — | admin, supervisor, operario, etc. |
| `permisos` | — | 47 códigos predefinidos |
| `rol_permisos` | rol, permiso | Asignación masiva por rol |
| `usuario_permisos` | usuario, permiso | Excepciones individuales |
| `auditoria_logs` | usuario | 7 campos de registro |
| `notificaciones` | usuario | Polling cada 5s |
| `password_resets` | usuario | Token + expiración |

---

## 7. 📜 Archivos JS del Sistema (29)

| Archivo | Módulo |
|---------|--------|
| `plantas.js` | 🌱 Plantas |
| `especies.js` | 🏷️ Especies |
| `lotes.js` | 📦 Lotes |
| `insumos.js` | 📎 Insumos |
| `herramientas.js` | 🔧 Herramientas |
| `trabajadores.js` | 👷 Trabajadores |
| `clientes.js` | 🤝 Clientes |
| `proveedores.js` | 🚚 Proveedores |
| `tareas.js` | ✅ Tareas |
| `compras.js` | 🛒 Compras |
| `ventas.js` | 💵 Ventas |
| `usuarios.js` | 👤 Usuarios |
| `roles.js` | 🔑 Roles |
| `precios.js` | 💰 Precios |
| `inventario.js` | 📦 Inventario |
| `ampliacion.js` | 🌱 Ampliación |
| `ornatos.js` | 🌸 Ornatos |
| `trazabilidad.js` | 📋 Trazabilidad |
| `mermas.js` | ⚠️ Mermas |
| `recoleccion.js` | 🌾 Recolección |
| `ubicaciones.js` | 📍 Ubicaciones |
| `reportes.js` | 📊 Reportes |
| `unidad-medida.js` | 📐 Unidades Medida |
| `cuentas-cobrar.js` | 💳 Ctas Cobrar |
| `cuentas-pagar.js` | 💳 Ctas Pagar |
| `login.js` | 🔐 Login |
| `dashboard.js` | 📊 Dashboard |
| `ValidationHelper.js` | ✅ Validación cliente |
| `notificaciones.js` | 🔔 Notificaciones (polling) |

---

## 8. 💻 Comandos Útiles

```bash
# Git
git status                              # Ver estado actual
git log --oneline -10                   # Últimos 10 commits
git branch -a                           # Todas las ramas
git diff                                # Cambios sin staging
git push origin <rama>                  # Subir rama (HTTPS pide token)

# PHP
php -l archivo.php                      # Verificar sintaxis (lint)
php -r "echo time();"                   # Timestamp Unix actual
php -m | findstr PDO                    # Ver extensiones cargadas

# MySQL
mysql -u root -p -e "SHOW DATABASES;"   # Listar bases de datos
mysql -u root -p sysinescolara < dump.sql   # Importar BD
mysql -u root -p -e "SHOW TABLES FROM sysinescolara;"  # Listar tablas
mysql -u root -p -e "DESCRIBE sysinescolara.plantas;"  # Estructura tabla
```
