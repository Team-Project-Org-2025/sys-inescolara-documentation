# Código Anotado — Fragmentos Clave Explicados

> Código real del proyecto con anotaciones línea por línea.

---

## 1. FrontController — parseUrl (cómo se enrutan las URLs)

```php
// Archivo: app/controllers/FrontController.php
// Línea 55-91 (simplificado)

private function parseUrl(): void
{
    // 1. Tomar la URL que el usuario escribió en el navegador
    // Ej: /sys-inescolara/plantas/editar/5
    $requestUri = $_SERVER['REQUEST_URI'] ?? '/';

    // 2. Limpiar: quitar query string (?id=5)
    // parse_url('/sys-inescolara/plantas/editar/5?id=5', PHP_URL_PATH)
    // → '/sys-inescolara/plantas/editar/5'
    $uri = parse_url($requestUri, PHP_URL_PATH);

    // 3. Detectar carpeta base dinámicamente
    // SCRIPT_NAME = /sys-inescolara/index.php → base = /sys-inescolara
    $basePath = str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME']));
    $basePath = rtrim($basePath, '/');

    // 4. Quitar el prefijo para quedarnos con /plantas/editar/5
    if ($basePath !== '' && strpos($uri, $basePath) === 0) {
        $uri = substr($uri, strlen($basePath));
    }

    // 5. Separar en segmentos: ['plantas', 'editar', '5']
    $segments = array_values(array_filter(explode('/', $uri)));

    if (empty($segments)) {
        // Si no hay segmentos → página de inicio
        $this->controllerName = 'public';
        $this->action = 'home';
    } else {
        $routeKey = $segments[0]; // 'plantas'

        // 6. ¿Es ruta pública? (catalogo, servicios, nosotros, contacto)
        if (isset($this->routes[$routeKey])) {
            $this->controllerName = $this->routes[$routeKey]['controller'];
            $this->action = $this->routes[$routeKey]['action'];
        } else {
            // 7. Construir nombre del controlador:
            //    'plantas' → sanitize → 'plantas' → ucfirst → 'Plantas'
            //    'unidades-medida' → sanitize → 'unidadesmedida' → ucfirst → 'Unidadesmedida'
            $parts = explode('-', $segments[0]);
            $parts = array_map(function ($p) { return ucfirst($this->sanitize($p)); }, $parts);
            $this->controllerName = implode('', $parts);

            // 8. Acción = segundo segmento (default: 'index')
            //    'editar' → sanitize → 'editar'
            $this->action = $this->sanitize($segments[1] ?? 'index');

            // 9. Parámetros = resto de segmentos
            $this->params = array_slice($segments, 2); // ['5']
        }
    }
}
```

**🔑 Clave para Linux:** En Linux, `BuscarController.php` ≠ `buscARController.php`. `ucfirst(sanitize('unidades-medida'))` produce `Unidadesmedida`, así que el archivo debe llamarse EXACTAMENTE `UnidadesmedidaController.php`. Por eso se renombraron `AuditlogController`, `UnitmeasuresController` y `LocationsController`.

---

## 2. Database.php — Conexión a Dos Bases de Datos

```php
// Archivo: app/core/Database.php (líneas 1-65, simplificado)
namespace SysInescolara\core;

use PDO;

abstract class Database
{
    private PDO $pdo;

    // $connection = 'default' → BD1: sysinescolara
    // $connection = 'security' → BD2: SysInescolara-Seguridad
    public function __construct($connection = 'default')
    {
        try {
            $this->loadEnv();

            if ($connection === 'security') {
                // Conectar a la BD de seguridad
                // Usa DB_SEC_* variables, o DB_* como fallback
                $host = getenv('DB_SEC_HOST') ?: (getenv('DB_HOST') ?: 'localhost');
                $dbname = getenv('DB_SEC_NAME') ?: (getenv('DB_NAME') ?: 'SysInescolara-Seguridad');
                $username = getenv('DB_SEC_USER') ?: (getenv('DB_USER') ?: 'root');
            } else {
                // Conectar a la BD operativa
                $host = getenv('DB_HOST') ?: 'localhost';
                $dbname = getenv('DB_NAME') ?: 'sysinescolara';
                $username = getenv('DB_USER') ?: 'root';
            }

            // DSN: mysql:host=localhost;port=3306;dbname=sysinescolara;charset=utf8mb4
            $dsn = sprintf('mysql:host=%s;port=%s;dbname=%s;charset=utf8mb4',
                $host, $port, $dbname
            );

            // Opciones PDO importantes:
            $options = [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,    // Lanza excepciones en errores SQL
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC, // fetch() devuelve array asociativo
                PDO::ATTR_EMULATE_PREPARES => false,             // Prepared statements reales (no emulados)
            ];

            $this->pdo = new PDO($dsn, $username, $password, $options);
        } catch (PDOException $e) {
            // Error controlado: no mostrar detalles al usuario en producción
            error_log("Database connection error: " . $e->getMessage());
            http_response_code(500);
            echo "Error de conexión a la base de datos.";
            exit();
        }
    }

    // Método protegido para que los modelos accedan al objeto PDO
    protected function db(): PDO
    {
        return $this->pdo;
    }
}
```

**🔑 Clave:** Todo modelo extiende `Database`, que extiende... ¡nada! `Database` es una clase abstracta con composición (tiene un `PDO $pdo` privado). No hereda de PDO, sino que lo envuelve. Los modelos acceden a PDO mediante `$this->db()`.

**Modelos que usan `new Database('security')`:** Usuario, Role, AuditLog, Notification, PasswordReset.
**Todos los demás modelos:** Usan la BD operativa (por defecto).

---

## 3. controller_helpers.php — Funciones Globales

```php
// Archivo: app/controllers/controller_helpers.php

// Devuelve JSON + código HTTP. Se usa en TODAS las respuestas AJAX.
function jsonResponse(array $data, int $statusCode = 200): void
{
    if (!headers_sent()) {
        header('Content-Type: application/json; charset=utf-8');
    }
    http_response_code($statusCode);
    echo json_encode($data, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
    exit();
}

// Detecta si la petición viene de JavaScript (AJAX)
function isAjaxRequest(): bool
{
    // Busca el header X-Requested-With: XMLHttpRequest
    // jQuery lo añade automáticamente con $.ajax()
    // PERO NO con $.get() o fetch() nativo
    return !empty($_SERVER['HTTP_X_REQUESTED_WITH'])
        && strtolower($_SERVER['HTTP_X_REQUESTED_WITH']) === 'xmlhttprequest';
}

// Verifica que el usuario tenga sesión activa
function checkModuleAuth(): void
{
    if (!\SysInescolara\helpers\Auth::check()) {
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

// Verifica un permiso específico
function checkPermisoOrFail(string $codigo): void
{
    // Admin tiene todos los permisos, salta la verificación
    if (\SysInescolara\helpers\Auth::isAdmin()) return;

    // Busca $codigo en $_SESSION['permisos']
    if (!\SysInescolara\helpers\Auth::hasPermiso($codigo)) {
        jsonResponse([
            'success' => false,
            'message' => 'No tienes permiso para realizar esta acción.'
        ], 403);
    }
}

// Obtiene datos de la petición (POST, JSON o GET)
function getRequestData(): array
{
    // Si el Content-Type es JSON, decodificar
    $contentType = $_SERVER['CONTENT_TYPE'] ?? '';
    if (strpos($contentType, 'application/json') !== false) {
        $raw = file_get_contents('php://input');
        return json_decode($raw, true) ?? [];
    }
    // Si es GET
    if ($_SERVER['REQUEST_METHOD'] === 'GET') {
        return $_GET;
    }
    // Por defecto: POST
    return $_POST;
}
```

---

## 4. Planta.php — Modelo CRUD con Validación y Auditoría

```php
// Archivo: app/models/Planta.php
namespace SysInescolara\models;

use SysInescolara\core\Database;
use SysInescolara\interfaces\ReadableInterface;
use SysInescolara\interfaces\DeletableInterface;
use SysInescolara\traits\ValidationTrait;

// extends Database → tiene acceso a $this->db() (la conexión PDO)
// implements ReadableInterface → debe tener getAll(), getById(), getLastInsertId()
// implements DeletableInterface → debe tener delete(), exists(), restore()
class Planta extends Database implements ReadableInterface, DeletableInterface
{
    use ValidationTrait; // Reutiliza métodos de validación

    // Propiedades privadas con typed properties (PHP 8.2)
    private ?int $id = null;
    private string $nombreComun = '';
    private ?string $nombreTecnico = null;

    // Reglas de validación automáticas
    protected array $validationRules = [
        'nombre_comun'   => ['type' => 'nombre',   'required' => true],
        'nombre_tecnico' => ['type' => 'nombre',   'required' => false],
        'id_especie'     => ['type' => 'cantidad', 'required' => true],
    ];

    // --- MÉTODO SAVE (crear y actualizar) ---
    public function save(): bool
    {
        $this->validate(); // Validar antes de guardar

        try {
            if ($this->id === null) {
                // === CREAR NUEVA ===
                $sql = "INSERT INTO plantas
                        (nombre_comun, nombre_tecnico, id_especie, imagen, cantidad_total, activo)
                        VALUES (:nombre_comun, :nombre_tecnico, :id_especie, :imagen, :cantidad_total, :activo)";
                $stmt = $this->db()->prepare($sql);
                $success = $stmt->execute([
                    ':nombre_comun'   => $this->nombreComun,
                    ':nombre_tecnico' => $this->nombreTecnico,
                    ':id_especie'     => $this->idEspecie,
                    ':imagen'         => $this->imagen,
                    ':cantidad_total' => $this->cantidadTotal,
                    ':activo'         => $this->activo,
                ]);

                if ($success) {
                    // Obtener el ID generado
                    $this->id = (int) $this->db()->lastInsertId();
                    // Registrar en auditoría
                    AuditLog::record('CREATE', 'plantas', $this->id, null, [...]);
                }
                return $success;
            } else {
                // === ACTUALIZAR EXISTENTE ===
                $oldData = $this->getById($this->id); // Guardar datos viejos para auditoría
                $sql = "UPDATE plantas SET nombre_comun = :nombre_comun, ...
                        WHERE id_planta = :id";
                $stmt = $this->db()->prepare($sql);
                $success = $stmt->execute([':id' => $this->id, ...]);
                if ($success) {
                    AuditLog::record('UPDATE', 'plantas', $this->id, $oldData, [...]);
                }
                return $success;
            }
        } catch (Throwable $e) {
            error_log('Error al guardar planta: ' . $e->getMessage());
            return false;
        }
    }

    // --- MÉTODO getAll (estático) ---
    public static function all(): array
    {
        $model = new self();
        $sql = "SELECT p.*, e.nombre_comun as especie_nombre
                FROM plantas p
                LEFT JOIN especie e ON p.id_especie = e.id
                WHERE p.activo = 1
                ORDER BY p.nombre_comun ASC";
        $stmt = $model->db()->prepare($sql);
        $stmt->execute();
        return $stmt->fetchAll();
    }
}
```

**🔑 Claves:**
1. Las consultas SQL se escriben directamente (no hay ORM)
2. Los nombres usan **parámetros nombrados** (`:nombre_comun`) para prevenir SQL injection
3. `AuditLog::record()` se llama después de cada operación exitosa
4. El método `validate()` se ejecuta antes de guardar
5. `lastInsertId()` se obtiene **después** de `execute()` pero **antes** de `commit()`

---

## 5. PasswordReset.php — Crear y Validar Token

```php
// Archivo: app/models/PasswordReset.php

// Crear un token para recuperación de contraseña
public function createToken(int $usuarioId, string $correo): string
{
    // Genera token criptográficamente seguro: 64 caracteres hex
    // random_bytes(32) = 32 bytes aleatorios → bin2hex = 64 caracteres
    $token = bin2hex(random_bytes(32));

    // Expira en 1 hora (hora de PHP, no MySQL)
    $expira = date('Y-m-d H:i:s', strtotime('+1 hour'));
    $now = date('Y-m-d H:i:s');

    // Limpiar tokens viejos
    $this->deleteExpiredTokens();

    // INSERT con prepared statement
    $stmt = $this->db()->prepare(
        "INSERT INTO password_resets (usuario_id, token, correo, expira_en)
         VALUES (:uid, :token, :correo, :expira)"
    );
    $stmt->execute([
        ':uid' => $usuarioId,
        ':token' => $token,
        ':correo' => $correo,
        ':expira' => $expira,
    ]);

    return $token;
}

// Validar token al hacer clic en el link
public function validateToken(string $token): ?array
{
    $stmt = $this->db()->prepare(
        "SELECT * FROM password_resets
         WHERE token = :token
           AND usado = 0
           AND expira_en > NOW()
         LIMIT 1"
    );
    $stmt->execute([':token' => $token]);
    $row = $stmt->fetch(PDO::FETCH_ASSOC);

    if (!$row) {
        // DEBUG: Buscar el token aunque esté expirado para diagnosticar
        $debug = $this->db()->prepare(
            "SELECT id, expira_en, usado, NOW() as db_now
             FROM password_resets WHERE token = :token LIMIT 1"
        );
        $debug->execute([':token' => $token]);
        $existing = $debug->fetch(PDO::FETCH_ASSOC);
        if ($existing) {
            // Token existe pero no pasó validación
            // Loggear datos para diagnóstico
            error_log("PasswordReset DEBUG: token encontrado pero NO pasó validación
                | expira_en={$existing['expira_en']}
                | usado={$existing['usado']}
                | db_now={$existing['db_now']}
                | php_now=" . date('Y-m-d H:i:s'));
        }
    }

    return $row ?: null; // null = token inválido
}
```

**🔑 Clave del bug en Render:** `validateToken()` comparaba `expira_en > NOW()` donde `NOW()` es la hora del servidor MySQL, NO la hora de PHP. Si MySQL y PHP están en servidores distintos (Render), puede haber desfase horario. El fix fue cambiar `NOW()` por un parámetro `:now` con la hora de PHP.

---

## 6. Controlador — PlantasController (Patrón CRUD)

```php
// Archivo: app/controllers/PlantasController.php

// index() = PUNTO DE ENTRADA (router)
// Recibe TODAS las peticiones a /plantas
function index(): void
{
    checkModuleAuth(); // 1. Verificar sesión activa

    $action = $_GET['action'] ?? '';

    if (isAjaxRequest() && $action !== '') {
        // 2. Si es AJAX, enrutar según método HTTP + acción
        try {
            match ($_SERVER['REQUEST_METHOD'] . '_' . $action) {
                'GET_get_plants'   => get_plants(),    // Listar
                'POST_add_ajax'    => add_ajax(),       // Crear
                'POST_edit_ajax'   => edit_ajax(),      // Editar
                'POST_delete_ajax' => delete_ajax(),    // Eliminar
                default => jsonResponse(['success' => false, 'message' => 'Acción inválida'], 400),
            };
        } catch (\Exception $e) {
            handleError($e, true);
        }
        return;
    }

    // 3. Si NO es AJAX: cargar la vista HTML
    $speciesModel = new Especie();
    $species = $speciesModel->getAll(); // Datos para selects
    $view = ROOT_PATH . 'app/views/dashboard/plantas.php';

    if (!is_file($view)) {
        http_response_code(500);
        echo 'Vista no encontrada.';
        return;
    }

    require $view; // Renderizar HTML
    // ↑ La vista incluye DataTable que luego hará peticiones AJAX
}

// AJAX: Listar todas las plantas
function plants_getPlantsAjax(): void
{
    $model = new Planta();
    $plantas = $model->getAll(); // Model::getAll() ejecuta SELECT

    jsonResponse([
        'success' => true,
        'plantas' => $plantas,
        'count'   => count($plantas)
    ]);
}
```

---

## 7. JavaScript — plantas.js (DataTables + AJAX)

```javascript
// Archivo: public/assets/js/dashboard/plantas.js

// Inicializar DataTable con carga server-side (AJAX)
const initDataTable = () => {
    plantasTable = $('#plantasTable').DataTable({
        ajax: {
            url: `${baseUrl}?action=get_plants`,
            method: 'GET',
            dataType: 'json',
            headers: { 'X-Requested-With': 'XMLHttpRequest' }, // Necesario para isAjaxRequest()
            dataSrc: 'plantas', // Respuesta: { plantas: [...], count: N }
        },
        columns: [
            {
                data: 'imagen',
                render: (data) => {
                    // Si hay imagen → thumbnail clickeable
                    // Si no → placeholder con icono
                    const url = data ? `${BASE_URL}${data}` : null;
                    return url
                        ? `<img src="${url}" class="plant-thumb">`
                        : `<div class="plant-thumb-placeholder"><i class="fas fa-leaf"></i></div>`;
                },
                orderable: false, // No ordenable por imagen
            },
            { data: 'nombre_comun' },
            {
                data: 'nombre_tecnico',
                render: (data) => data || '<span class="text-muted">—</span>', // Manejar nulls
            },
            {
                data: null, // Columna de acciones (no corresponde a un campo)
                orderable: false,
                render: () => C.btnGroup(
                    C.btnView('btn-view'),
                    C.btnEdit('btn-edit'),
                    C.btnDelete('btn-delete'),
                ),
            },
        ],
        pageLength: 10,
        language: {
            url: 'https://cdn.datatables.net/plug-ins/1.13.4/i18n/es-ES.json',
        },
    });
};

// Enviar formulario de nueva planta vía AJAX
$('#addPlantForm').on('submit', function (e) {
    e.preventDefault();

    // Validación cliente
    if (!validateForm($(this), plantValidationRules)) {
        Helpers.toast('error', 'Por favor, verifique los campos marcados en rojo.');
        return;
    }

    const formData = new FormData(this); // Incluye archivos

    $.ajax({
        url: `${baseUrl}?action=add_ajax`,
        method: 'POST',
        data: formData,
        processData: false, // No convertir FormData a string
        contentType: false, // Dejar que el navegador setee multipart/form-data
        headers: { 'X-Requested-With': 'XMLHttpRequest' },
        dataType: 'json',
    })
    .done((response) => {
        if (response.success) {
            Helpers.toast('success', 'Planta agregada correctamente');
            $('#addPlantModal').modal('hide');
            plantasTable.ajax.reload(null, false); // Recargar tabla
        } else {
            Helpers.toast('error', response.message);
        }
    })
    .fail((err) => {
        Helpers.toast('error', err.responseJSON?.message || 'Error al agregar planta');
    });
});
```

**🔑 Claves:**
1. `X-Requested-With` se envía en cada petición AJAX para que PHP pueda llamar a `isAjaxRequest()`
2. `FormData` + `processData: false` permite subir archivos sin convertir a string
3. `plantasTable.ajax.reload()` recarga los datos del servidor sin recargar la página
4. `render` en columnas permite transformar datos (imagen → HTML, null → placeholder)

---

## 8. Flujo Completo: Usuario crea una planta

```
Usuario                  JS                        PHP                          MySQL
  │                       │                         │                             │
  │  Click "Nueva Planta" │                         │                             │
  │ ──────────────────────→                         │                             │
  │                       │  Abrir modal con form    │                             │
  │                       │ ←───────────────────────                             │
  │                       │                         │                             │
  │  Llena formulario     │                         │                             │
  │  y hace clic Guardar  │                         │                             │
  │ ──────────────────────→                         │                             │
  │                       │  validateForm()         │                             │
  │                       │  ¿Campos válidos?       │                             │
  │                       │  ─ Sí ─────────────────→┐                             │
  │                       │                         │ POST /plantas?action=add_ajax│
  │                       │                         │ Con FormData (imagen incluida)│
  │                       │                         │───────────────────────────────│
  │                       │                         │                             │
  │                       │                         │ checkModuleAuth()           │
  │                       │                         │ checkPermisoOrFail('crear_plantas')
  │                       │                         │ getRequestData()            │
  │                       │                         │ validateAndSanitize()       │
  │                       │                         │                             │
  │                       │                         │ Planta::save()              │
  │                       │                         │ → validate()                │
  │                       │                         │ → INSERT preparado ──────────→
  │                       │                         │ ← lastInsertId              │
  │                       │                         │ → AuditLog::record('CREATE') │
  │                       │                         │                             │
  │                       │  ← jsonResponse(success)│                             │
  │                       │  ───────────────────────←                            │
  │                       │                         │                             │
  │                       │  Helpers.toast('success')│                            │
  │                       │  Cerrar modal            │                            │
  │                       │  plantasTable.ajax.reload()                           │
  │                       │  ───── GET /plantas?action=get_plants ───────────────→│
  │                       │                         │ Plant::all() → SELECT       │
  │                       │  ← json con plantas      │                            │
  │                       │  ───────────────────────←                            │
  │                       │  DataTable renderiza     │                            │
  │  ← Ve la nueva planta  │                         │                            │
```

---

## 9. Transacción — ComprasController

```php
// Patrón de transacción típico en ComprasController
function agregar_compra(): void
{
    checkPermisoOrFail('crear_compras');
    $data = getRequestData();

    $compra = new Compra();
    $compra->beginTransaction(); // Iniciar transacción MySQL

    try {
        // Paso 1: Insertar cabecera de compra
        $compraId = $compra->add([
            'proveedor_id' => $data['proveedor_id'],
            'fecha'        => $data['fecha'],
            'total'        => $data['total'],
        ]);
        // ⚠️ lastInsertId() funciona aquí porque no hemos hecho commit

        // Paso 2: Insertar cada detalle
        foreach ($data['items'] as $item) {
            $detalle = new CompraDetalle();
            $detalle->add([
                'compra_id'  => $compraId,
                'insumo_id'  => $item['insumo_id'],
                'cantidad'   => $item['cantidad'],
                'precio'     => $item['precio'],
            ]);

            // Paso 3: Actualizar stock del insumo
            $insumo = new Insumo();
            $insumo->updateStock($item['insumo_id'], $item['cantidad']);
        }

        // Paso 4: Crear cuenta por pagar
        $cuenta = new CuentasPagar();
        $cuenta->add([
            'compra_id' => $compraId,
            'monto'     => $data['total'],
            'estado'    => 'pendiente',
        ]);

        $compra->commit(); // TODO OK → confirmar cambios
        AuditLog::record('CREATE', 'compra', $compraId, null, $data);
        jsonResponse(['success' => true, 'message' => 'Compra registrada']);

    } catch (Exception $e) {
        $compra->rollback(); // Error → deshacer TODO
        error_log("Error en compra: " . $e->getMessage());
        jsonResponse(['success' => false, 'message' => 'Error al registrar compra'], 500);
    }
}
```

**🔑 Regla de oro de transacciones:** Si cualquiera de los pasos falla (INSERT cabecera, INSERT detalle, UPDATE stock, INSERT cuenta_pagar), TODOS se deshacen con `rollback()`. La BD vuelve al estado anterior. Esto evita, por ejemplo, que se descuente stock sin registrar la compra.
