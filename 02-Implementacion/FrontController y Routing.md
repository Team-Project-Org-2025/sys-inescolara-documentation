# FrontController y Sistema de Routing

> 🎓 **Lo que aprenderás aquí:** Cómo funciona el enrutamiento web (el "GPS" de la aplicación), cómo Apache redirige todo a un solo archivo, sanitización de URLs, y por qué Linux es más estricto que Windows con nombres de archivos.

## Archivo: `app/controllers/FrontController.php`

Clase con namespace `SysInescolara\controllers`. Es el **único punto de entrada** del sistema. Toda petición web pasa por él.

### Configuración Apache (.htaccess)

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ index.php [QSA,L]
```

Toda URL que no sea un archivo real se redirige a `index.php`. Allí `$fc = new FrontController()` inicia el proceso.

### Constructor — Punto de entrada

```php
public function __construct()
{
    if (session_status() === PHP_SESSION_NONE) {
        session_start();
    }

    if (!defined('ROOT_PATH')) {
        define('ROOT_PATH', dirname(__DIR__, 2) . '/');
    }

    $this->parseUrl();      // 1. Analizar URL
    $this->loadController(); // 2. Cargar y ejecutar controlador
}
```

### Rutas predefinidas (públicas)

```php
private array $routes = [
    'catalogo'  => ['controller' => 'public', 'action' => 'catalogo'],
    'servicios' => ['controller' => 'public', 'action' => 'servicios'],
    'nosotros'  => ['controller' => 'public', 'action' => 'nosotros'],
    'contacto'  => ['controller' => 'public', 'action' => 'contacto'],
];
```

### Flujo completo de parseUrl()

```php
private function parseUrl(): void
{
    $requestUri = $_SERVER['REQUEST_URI'] ?? '/';
    $uri = parse_url($requestUri, PHP_URL_PATH);

    // 1. Detectar subcarpeta base dinámicamente
    //    XAMPP: /sys-inescolara/  |  Render: /
    $basePath = str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME']));
    $basePath = rtrim($basePath, '/');

    // 2. Quitar el prefijo de subcarpeta del URI
    //    /sys-inescolara/plantas/editar/5 → /plantas/editar/5
    if ($basePath !== '' && strpos($uri, $basePath) === 0) {
        $uri = substr($uri, strlen($basePath));
    }

    // 3. Dividir en segmentos
    $segments = array_values(array_filter(explode('/', $uri)));
    // ['plantas', 'editar', '5']

    if (empty($segments)) {
        $this->controllerName = 'public';
        $this->action = 'home';
    } else {
        $routeKey = $segments[0];
        // ¿Es ruta pública predefinida?
        if (isset($this->routes[$routeKey])) {
            $this->controllerName = $this->routes[$routeKey]['controller'];
            $this->action = $this->routes[$routeKey]['action'];
            $this->params = array_slice($segments, 1);
        } else {
            $this->controllerName = $this->sanitize($segments[0]);
            $this->action = $this->sanitize($segments[1] ?? 'index');
            $this->params = array_slice($segments, 2);
        }
    }
}
```

### Flujo de loadController()

```php
private function loadController(): void
{
    // 1. Construye nombre de archivo
    $controllerFile = ROOT_PATH . "app/controllers/"
        . ucfirst($this->controllerName) . "Controller.php";
    // Ej: "app/controllers/PlantasController.php"

    // 2. Verifica que el archivo existe
    if (!file_exists($controllerFile)) {
        $this->renderNotFound("El controlador '{$this->controllerName}' no existe.");
        return;
    }

    require_once $controllerFile;

    // 3. Intenta como clase con namespace (FrontController y futuros)
    $className = "SysInescolara\\controllers\\" . ucfirst($this->controllerName) . "Controller";
    if (class_exists($className, false)) {
        $controller = new $className();
        if (!method_exists($controller, $this->action)) {
            $this->renderNotFound("El método '{$this->action}()' no existe en el controlador");
            return;
        }
        try {
            call_user_func_array([$controller, $this->action], $this->params);
        } catch (Exception $e) {
            $this->renderNotFound("Error interno: " . $e->getMessage());
        }
        return;
    }

    // 4. Fallback: función global (todos los controladores legacy)
    if (!function_exists($this->action)) {
        $this->renderNotFound(
            "La función '{$this->action}()' no existe en el controlador '{$this->controllerName}'"
        );
        return;
    }

    try {
        call_user_func_array($this->action, $this->params);
    } catch (Exception $e) {
        $this->renderNotFound("Error interno: " . $e->getMessage());
    }
}
```

### Resumen de resolución

```
URL: /unit-measures/add
  ↓
parseUrl(): controllerName = sanitize("unit-measures") = "unitmeasures"
            action = sanitize("add") = "add"
  ↓
loadController(): busca "app/controllers/UnitmeasuresController.php"
  ↓
require_once → busca función "add()" global
  ↓
Ejecuta add()
```

### Rutas predefinidas (públicas)

```php
$this->routes = [
    'catalogo'  => ['controller' => 'public', 'action' => 'catalogo'],
    'servicios' => ['controller' => 'public', 'action' => 'servicios'],
    'nosotros'  => ['controller' => 'public', 'action' => 'nosotros'],
    'contacto'  => ['controller' => 'public', 'action' => 'contacto'],
];
```

### Función sanitize()

```php
private function sanitize(string $input): string {
    return preg_replace('/[^a-zA-Z0-9_]/', '', $input);
}
```

**Comportamiento:**
| Entrada | Salida |
|---------|--------|
| `plantas` | `plantas` |
| `unit-measures` | `unitmeasures` |
| `cuentas-cobrar` | `cuentascobrar` |
| `auditlog` | `auditlog` |

### Función ucfirst()

```php
echo ucfirst("plantas");  // "Plantas"
echo ucfirst("unitmeasures"); // "Unitmeasures"
echo ucfirst("auditlog"); // "Auditlog"
```

### Nombrado de archivos resultante

| URL | Archivo a buscar |
|-----|-----------------|
| `/` | PublicController.php |
| `/plantas` | PlantasController.php |
| `/lotes` | BatchesController.php (lote → sanitize → lote → ucfirst → Lote → LoteController.php? ¡ERROR!) |

> **Nota importante:** La tabla de controladores usa nombres diferentes a las tablas. Ej: tabla `lote` → controlador `BatchesController`. Esto se debe a que los URLs se definieron en inglés mientras las tablas están en español. El mapeo es manual.

### Mapeo URL → Controlador

| URL | Controller | Nombre archivo |
|-----|-----------|---------------|
| plantas | Plants | PlantasController.php |
| lotes | Batches | BatchesController.php |
| insumos | Supplies | SuppliesController.php |
| herramientas | Tools | ToolsController.php |
| trabajadores | Employees | EmployeesController.php |
| tareas | Tasks | TasksController.php |
| proveedores | Suppliers | SuppliersController.php |
| clientes | Clients | ClientsController.php |
| compras | Compras | ComprasController.php |
| ventas | Ventas | VentasController.php |
| ubicaciones | Locations | LocationsController.php |
| especies | Species | SpeciesController.php |
| usuarios | Users | UserController.php |
| roles | Roles | RolesController.php |
| precios | Prices | PricesController.php |
| reportes | Reports | ReportsController.php |
| auditoria | Auditlog | AuditlogController.php |
| notificaciones | Notifications | NotificationsController.php |
| inventario | Inventario | InventarioController.php |
| backups | Backups | BackupsController.php |
| ornatos | Ornatos | OrnatosController.php |
| trazabilidad | Trazabilidad | TrazabilidadController.php |
| mermas | Mermas | MermasController.php |
| semillas | Recoleccion | RecoleccionController.php |
| ampliacion | Ampliacion | AmpliacionController.php |
| unit-measures | Unitmeasures | UnitmeasuresController.php |
| cuentas-pagar | CuentasPagar | CuentasPagarController.php |
| cuentas-cobrar | Cuentas_cobrar | Cuentas_cobrarController.php |

### Vista 404

Cuando no se encuentra un controlador o acción, el FrontController muestra una página 404 estilizada o respuesta JSON si es AJAX:

```php
private function renderNotFound(string $message, bool $isAjax = false): void {
    http_response_code(404);
    $isAjax = $isAjax || isAjaxRequest();
    
    if ($isAjax) {
        jsonResponse(['success' => false, 'message' => $message], 404);
    } else {
        // HTML con CSS inline, logo, botón de volver
        echo "<!DOCTYPE html><html>...página 404...</html>";
    }
    exit();
}
```

### Importante para Linux (Case-Sensitive)

**Problema:** En Windows, `AuditLogController.php` y `AuditlogController.php` son el mismo archivo. En Linux, son archivos diferentes.

**Fix aplicado:** Se renombraron 3 archivos:
- `AuditLogController.php` → `AuditlogController.php` (la URL es `/auditlog`, sanitize da `auditlog`, ucfirst da `Auditlog`)
- `UnitMeasuresController.php` → `UnitmeasuresController.php` (URL `/unit-measures` → sanitize `unitmeasures` → ucfirst `Unitmeasures`)
- `app/views/dashboard/Locations.php` → `locations.php` (minúscula, para coincidir con el código existente)

### RenderNotFound para AJAX

El FrontController detecta peticiones AJAX automáticamente:

```php
$isAjax = $isAjax || isAjaxRequest();
if ($isAjax) {
    jsonResponse(['success' => false, 'message' => $message], 404);
}
```
