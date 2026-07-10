# Arquitectura del Sistema

> 🎓 **Lo que aprenderás aquí:** Patrón MVC, cómo funciona un FrontController, por qué se usan funciones globales, cómo se conectan 2 bases de datos, soft delete, y las decisiones de arquitectura más importantes. Si eres estudiante de informática, este documento es tu examen práctico.

## Patrón MVC (Modelo-Vista-Controlador)

El sistema implementa un patrón **MVC nativo** sin frameworks externos. Cada módulo tiene tres componentes:

```
[Modelo] ───→ [Controlador] ───→ [Vista]
    │                │
    ↓                ↓
  (BD)        (JSON/HTML)
```

### Flujo de una petición

```
1. Navegador solicita: /plantas/editar/5
                        ↓
2. Apache mod_rewrite → index.php
                        ↓
3. FrontController.php
   - Detecta subcarpeta base (/sys-inescolara/)
   - parseUrl(): ["plantas", "editar", "5"]
   - sanitize(): "plantas" (limpia guiones)
   - Busca: ucfirst("plantas") . "Controller.php" = "PlantasController.php"
                        ↓
4. Carga PlantasController.php
   - Busca clase PlantasController (namespace)
   - Si no existe → función global "editar"
                        ↓
5. Ejecuta PlantasController::editar() o función editar()
                        ↓
6. Modelo: Plant::getById(5)
                        ↓
7. Vista: app/views/dashboard/plants.php o jsonResponse()
```

## FrontController (`app/controllers/FrontController.php`)

### Componentes clave

```php
class FrontController {
    private $routes = [
        'catalogo'  => ['controller' => 'public', 'action' => 'catalogo'],
        'servicios' => ['controller' => 'public', 'action' => 'servicios'],
        'nosotros'  => ['controller' => 'public', 'action' => 'nosotros'],
        'contacto'  => ['controller' => 'public', 'action' => 'contacto'],
    ];
    
    // Método parseUrl()
    // 1. Obtiene REQUEST_URI
    // 2. Detecta subcarpeta base dinámicamente
    // 3. Filtra segmentos de URL
    // 4. Asigna controllerName, action, params
    
    // Método loadController()
    // 1. Busca archivo: ucfirst(name) + "Controller.php"
    // 2. Intenta clase con namespace
    // 3. Fallback: función global
    // 4. Ejecuta con call_user_func_array()
    
    // Método sanitize()
    // Elimina caracteres no alfanuméricos (excepto _)
    // Importante: convierte "unit-measures" → "unitmeasures"
}
```

### Resolución de rutas

| URL | Controller | Action | Archivo Buscado |
|-----|-----------|--------|----------------|
| `/` | public | home | PublicController.php |
| `/plantas` | plantas | index | PlantasController.php |
| `/plantas/add` | plantas | add_ajax | PlantasController.php |
| `/auditlog` | auditlog | index | AuditlogController.php |
| `/unit-measures` | unitmeasures | index | UnitmeasuresController.php |

### Reglas de nombrado (Importante para Linux)

```php
// sanitize() elimina guiones
"unit-measures" → sanitize() → "unitmeasures"
// ucfirst() capitaliza
"unitmeasures" → ucfirst() → "Unitmeasures"
// Busca archivo
"UnitmeasuresController.php"
```

> ⚠️ **Linux (Render)**: El sistema de archivos es **case-sensitive**. El nombre del archivo DEBE coincidir exactamente con `ucfirst(sanitize(url_segmento)) + "Controller.php"`.

---

## Controladores: Funciones Globales

A diferencia de la mayoría de proyectos MVC que usan clases, **todos los controladores en SYSINECOLARA usan funciones globales**. Esta fue una decisión de diseño deliberada.

### ¿Por qué funciones globales?

```php
// En vez de:
class PlantasController {
    public function index() { ... }
    public function add_ajax() { ... }
}

// Usamos:
function index() { ... }
function add_ajax() { ... }
```

**Ventajas:**
- Elimina overhead de inyección de dependencias
- Reduce indirection (no hay que crear instancias)
- Debugging más directo (la función está en el stack trace sin prefijos)
- Código más corto y legible
- Sin necesidad de autoloading complejo

**Desventajas (aceptadas):**
- Espacio de nombres global (posibles colisiones)
- Sin herencia entre controladores
- Sin tipado estricto de dependencias

### Patrón de una función controlador

```php
<?php
// app/controllers/PlantasController.php

function index() {
    checkModuleAuth();           // 1. Verificar autenticación
    checkPermisoOrFail('PLANTAS_VIEW'); // 2. Verificar permiso
    require 'app/views/dashboard/plants.php'; // 3. Cargar vista
}

function get_all_ajax() {
    checkModuleAuth();
    checkPermisoOrFail('PLANTAS_VIEW');
    
    try {
        $plant = new Plant();            // 4. Instanciar modelo
        $data = $plant->getAll();        // 5. Obtener datos
        jsonResponse(['data' => $data]); // 6. Responder JSON
    } catch (\Exception $e) {
        handleError($e, true);
    }
}

function add_ajax() {
    checkModuleAuth();
    checkPermisoOrFail('PLANTAS_CREATE');
    
    try {
        $data = validateAndSanitize([    // 7. Validar entrada
            'nombre_comun' => ['type' => 'nombre', 'required' => true],
            'nombre_tecnico' => ['type' => 'nombre', 'required' => false],
        ]);
        
        $plant = new Plant();
        $plant->add($data['nombre_comun'], $data['nombre_tecnico']);
        
        AuditLog::record([               // 8. Registrar auditoría
            'accion' => 'CREATE',
            'tabla_afectada' => 'plantas',
            'valor_nuevo' => json_encode($data),
        ]);
        
        jsonResponse(['success' => true, 'message' => 'Planta creada']);
    } catch (\Exception $e) {
        handleError($e, true);
    }
}
```

### Funciones helpers compartidas (`controller_helpers.php`)

| Función | Propósito |
|---------|-----------|
| `jsonResponse($data, $statusCode)` | Respuesta JSON con headers correctos |
| `handleError($e, $isAjax)` | Manejo centralizado de errores |
| `isAjaxRequest()` | Detecta peticiones AJAX por header |
| `checkModuleAuth()` | Verifica sesión activa |
| `checkPermisoOrFail($codigo)` | Verifica permiso específico |
| `getRequestData()` | Lee datos de POST/GET/JSON |
| `validateAndSanitize($rules)` | Valida + sanitiza en un paso |

---

## Sistema de Autenticación

### Flujo de Login

```
1. LoginController::login()
   - Verifica reCAPTCHA v2
   - Busca usuario por nombre/correo
   - password_verify()
   - Si ok: session_regenerate_id()
   - Guarda en sesión: user_id, user_permisos, user_modules, user_rol, user_nombre
```

### Sesión

```php
$_SESSION = [
    'user_id' => 1,
    'user_nombre' => 'Admin',
    'user_rol' => 'Administrador',
    'user_permisos' => ['PLANTAS_VIEW', 'PLANTAS_CREATE', 'COMPRAS_VIEW', ...],
    'user_modules' => ['plantas', 'compras', 'ventas', ...],
];
```

### Permisos

- **Constantes:** `MODULO_ACCION` (ej: `PLANTAS_VIEW`, `PLANTAS_CREATE`, `PLANTAS_DELETE`)
- **Asignación:** Por rol (rol_permisos) o por usuario (usuario_permisos)
- **Verificación:** `checkPermisoOrFail('PLANTAS_VIEW')` en cada acción del controlador

---

## Bases de Datos

### Conexión Dual

```php
// Database.php (componente core)
abstract class Database extends PDO {
    public function __construct($connection = 'default') {
        if ($connection === 'security') {
            // Conecta a SysInescolara-Seguridad
        } else {
            // Conecta a sysinescolara
        }
    }
}
```

**Configuración en .env:**
```env
# DB Principal
DB_HOST=localhost
DB_NAME=sysinescolara
DB_USER=root
DB_PASSWORD=

# DB Seguridad (usa mismos valores por defecto)
DB_SEC_NAME=SysInescolara-Seguridad
```

### Modelo base

Todos los modelos extienden `Database` que extiende `PDO`:

```php
class Plant extends Database implements ReadableInterface, DeletableInterface {
    public function getAll(): array { ... }   // SELECT WHERE activo = 1
    public function getById(int $id): ?array { ... }
    public function add(...) { ... }          // INSERT
    public function update(...) { ... }       // UPDATE
    public function delete(int $id): bool { ... } // UPDATE activo = 0 (soft delete)
    public function restore(int $id): bool { ... } // UPDATE activo = 1
    public function exists(int $id): bool { ... }
}
```

### Interfaces

```php
interface ReadableInterface {
    public function getAll(): array;
    public function getById(int $id): ?array;
    public function getLastInsertId(): ?int;
}

interface DeletableInterface {
    public function delete(int $id): bool;
    public function exists(int $id): bool;
    public function restore(int $id): bool;
}
```

---

## Soft Deletes (Borrado Lógico)

En lugar de eliminar registros físicamente, **se desactivan**:

```php
// Antes (hard delete)
public function delete(int $id): bool {
    $stmt = $this->db->prepare("DELETE FROM plantas WHERE id_planta = :id");
    return $stmt->execute([':id' => $id]);
}

// Después (soft delete)
public function delete(int $id): bool {
    $stmt = $this->db->prepare("UPDATE plantas SET activo = 0 WHERE id_planta = :id");
    return $stmt->execute([':id' => $id]);
}

public function restore(int $id): bool {
    $stmt = $this->db->prepare("UPDATE plantas SET activo = 1 WHERE id_planta = :id");
    return $stmt->execute([':id' => $id]);
}
```

**Modelos con soft delete (11):** Plant, Species, Supplies, Tool, Batch, Supplier, Employee, Client, Location, UnidadMedida, Task

**Consultas JOIN afectadas:**
```sql
-- Todos los JOIN agregan AND tabla.activo = 1
LEFT JOIN especie e ON p.id_especie = e.id_especie AND e.activo = 1
```

---

## Validación

### Servidor (PHP) - `app/helpers/Validation.php`

```php
class Validation {
    private static $patterns = [
        'cedula' => '/^\d{7,10}$/',
        'nombre' => '/^[A-Za-zÁÉÍÓÚáéíóúÑñ\s]{4,100}$/',
        'email' => '/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/',
        'telefono' => '/^\d{11}$/',
        'precio' => '/^(100(\.00?)?|[1-9]?\d(\.\d{1,2})?)$/',
        // ... más patrones
    ];
    
    public static function validate($data, $rules): array {
        // Valida cada campo según su regla
        // Retorna ['valid' => bool, 'errors' => ['campo' => 'mensaje']]
    }
    
    public static function sanitize($data): array {
        // Aplica htmlspecialchars + trim a cada valor string
    }
}
```

### Cliente (JavaScript) - `public/assets/js/utils/validation.js`

```javascript
class ValidationHelper {
    static patterns = { /* mismos patrones que PHP */ };
    
    static setupRealTimeValidation(form, rules) {
        // Vincula eventos input/blur para validación en tiempo real
    }
    
    static validateForm(form, rules) {
        // Valida todo el formulario antes de submit
    }
}
```

---

## Estructura Completa del Proyecto

```
sys-inescolara/
├── .env                     ← Variables de entorno (no se sube a git)
├── .env.example             ← Plantilla con valores por defecto
├── index.php                ← Punto de entrada (define constantes, carga autoload, inicia FrontController)
├── .htaccess                ← RewriteRule: todo a index.php
├── composer.json            ← Dependencias: dompdf, phpmailer
├── dockerfile               ← Imagen PHP 8.2 Apache para Render
├── docker-compose.yml       ← PHP + MySQL 8.0 + phpMyAdmin
│
├── app/
│   ├── config/
│   │   └── config.php       ← Constantes del sistema (BASE_URL, DB, SMTP)
│   ├── controllers/
│   │   ├── FrontController.php  ← Punto único de entrada, parsea URLs, carga controladores
│   │   ├── controller_helpers.php ← Funciones globales (jsonResponse, checkPermisoOrFail, etc.)
│   │   ├── PlantasController.php, ComprasController.php, ...  ← 35 controladores
│   ├── models/
│   │   ├── Planta.php, Compra.php, Usuario.php, ...  ← 33 modelos
│   ├── views/
│   │   └── dashboard/       ← Vistas de cada módulo
│   ├── core/
│   │   └── Database.php     ← Clase abstracta con conexión PDO a dual BD
│   ├── helpers/
│   │   ├── Auth.php         ← Clase Auth (check, permisos, login, logout)
│   │   ├── Csrf.php         ← Protección CSRF (generar, validar, render)
│   │   ├── env_loader.php   ← Carga .env a putenv/$_ENV/$_SERVER
│   ├── interfaces/
│   │   ├── ReadableInterface.php   ← getAll, getById, getLastInsertId
│   │   └── DeletableInterface.php  ← delete, exists, restore
│   ├── traits/
│   │   └── ValidationTrait.php     ← Validación reutilizable para modelos
│   └── services/            ← (Reservado para futura capa de servicios)
│
├── public/
│   └── assets/
│       ├── css/             ← Estilos personalizados
│       ├── js/
│       │   └── dashboard/   ← 28+ archivos JS (uno por módulo)
│       └── uploads/         ← Imágenes subidas (plantas, etc.)
│
├── vendor/                  ← Composer (dompdf, phpmailer)
└── sql/
    └── sysinescolara_definitiva.sql  ← Esquema completo de BD
```

### env_loader.php — Carga del .env

El archivo `.env` se carga al inicio para que Database.php pueda usar `getenv()`:

```php
// app/helpers/env_loader.php (31 líneas)
function loadEnvFile(string $envFile = null): void
{
    if ($envFile === null) {
        $envFile = dirname(__DIR__, 2) . '/.env'; // raíz del proyecto
    }

    if (!file_exists($envFile)) return;

    $lines = file($envFile, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);

    foreach ($lines as $line) {
        $line = trim($line);
        if ($line === '' || strpos($line, '#') === 0) continue; // ignorar comentarios
        if (strpos($line, '=') === false) continue;

        [$key, $value] = explode('=', $line, 2);
        $key = trim($key);
        $value = trim($value);
        $value = trim($value, '"\'');
        
        putenv("$key=$value");   // Accesible vía getenv()
        $_ENV[$key] = $value;    // Accesible vía $_ENV
        $_SERVER[$key] = $value; // Accesible vía $_SERVER
    }
}
```

> **Nota:** En Render no hay archivo `.env` — las variables se configuran en el Dashboard de Render (Environment Variables). `getenv()` funciona igual en ambos casos.

---

## Decisiones de Arquitectura (Para la Defensa)

| Decisión | Justificación |
|----------|---------------|
| **MVC sin framework** | Control total, rendimiento, curva de aprendizaje baja |
| **Funciones globales** | Menos overhead, debugging directo, código corto |
| **Dual DB** | Separar seguridad/datos operativos, backups independientes |
| **Soft Delete** | No perder datos, restauración posible, integridad referencial |
| **FKs reales en compra_detalle** | Más eficiente que polimórfico, consultable directamente |
| **Validación duplicada (PHP + JS)** | Seguridad en servidor + UX en cliente |
| **Transacciones atómicas** | Operaciones multi-tabla no dejan datos inconsistentes |
| **Case-sensitive aware** | Diseñado para Linux (Render) |
| **ES Modules en JS** | Organización modular, sin dependencias globals |
| **DataTables para listados** | Ordenamiento, búsqueda, paginación sin implementar desde 0 |
