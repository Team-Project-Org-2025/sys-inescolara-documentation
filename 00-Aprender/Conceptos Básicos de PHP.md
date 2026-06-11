# Conceptos Básicos de PHP (con código real de SYSINECOLARA)

> **Objetivo:** Aprender PHP desde cero usando el código real del proyecto. Cada concepto tiene un ejemplo que puedes buscar en `C:\xampp\htdocs\sys-inescolara`.

---

## 1. Variables y Tipos de Datos

Las variables en PHP empiezan con `$`. No necesitas declarar el tipo — PHP lo deduce solo.

### Código real de `controller_helpers.php`:
```php
<?php
// Variables: $nombre = valor;
$data = ['success' => true, 'message' => 'Todo bien'];
$statusCode = 200;       // integer (número entero)
$esAdmin = true;         // boolean (verdadero/falso)
$nombre = "Juan";        // string (texto)
$precio = 99.99;         // float (número decimal)
```

> **Busca en el código:** `controller_helpers.php` línea 33 — la función `jsonResponse` usa `$data` (array) y `$statusCode` (int).

### Tipos que verás en el proyecto:
| Tipo | Ejemplo real | ¿Dónde? |
|------|-------------|---------|
| `int` | `$id = 5` | `Plant.php:getById(int $id)` |
| `string` | `$nombre = "Rosa"` | `Plant.php:add(string $nombreComun)` |
| `float` | `$precio = 150.00` | `Purchase.php:agregar(float $total)` |
| `bool` | `$success = true` | `controller_helpers.php:jsonResponse` |
| `array` | `$data = ['id' => 1, 'nombre' => 'Rosa']` | TODOS los modelos en `getAll()` |
| `?array` | `$data = null` (puede ser array o null) | `Plant.php:getById(): ?array` |
| `void` | No retorna nada | `controller_helpers.php:checkModuleAuth(): void` |

> **Nota:** El `?` antes del tipo significa "o null". `?array` = `array` o `null`.

---

## 2. Arrays (Arreglos)

Los arrays son como listas o diccionarios. En PHP hay dos tipos:

### Array indexado (lista):
```php
// Así se ve en DashboardData.php:
$stats = [
    'total_especies',
    'total_plantas',
    'total_clientes',
];
echo $stats[0]; // Imprime: "total_especies"
```

### Array asociativo (diccionario clave → valor):
```php
// Así se ve en controller_helpers.php:
$response = [
    'success' => true,
    'message' => 'Planta creada exitosamente',
];
echo $response['message']; // Imprime: "Planta creada exitosamente"
```

### Array multidimensional (array dentro de array):
```php
// Así se ve en DashboardData.php:getPlantsBySpecies()
$plantas = [
    ['label' => 'Rosa', 'value' => 5],
    ['label' => 'Cactus', 'value' => 3],
    ['label' => 'Orquídea', 'value' => 8],
];
echo $plantas[0]['label']; // Imprime: "Rosa"
```

> **Busca en el código:** `DashboardData.php:getStats()` — 20 consultas que llenan un array asociativo gigante con todos los KPIs del dashboard.

---

## 3. Condicionales (if / else / match)

### if / else — El clásico:
```php
// Código real de LoginController.php (línea ~87):
if ($identificador === '' || $password === '') {
    // Si está vacío, mostrar error
    renderLoginView("Por favor, complete todos los campos.");
} else {
    // Si no, continuar con el login
    $user = $userModel->authenticate($identificador, $password);
}
```

### match — Como switch pero mejor (PHP 8+):
```php
// Código real de AuditlogController.php:
match ($_SERVER['REQUEST_METHOD'] . '_' . $action) {
    'GET_get_auditlogs' => auditlog_getAuditLogsAjax(),
    default => jsonResponse(['success' => false, 'message' => 'Acción inválida'], 400),
};
// Esto es equivalente a:
// if (REQUEST_METHOD == 'GET' && action == 'get_auditlogs') { ... }
// else { ... }
```

### Operador ternario:
```php
// Código real de FrontController.php:
$this->action = $this->sanitize($segments[1] ?? 'index');
// Si $segments[1] existe, úsalo; si no, usa 'index'
```

> **Ejercicio:** Busca `??` en el código — es el "null coalescing operator". Significa "usa esto, o si es null, usa esto otro".

---

## 4. Bucles (foreach / while)

### foreach — El más usado en PHP:
```php
// Código real de DashboardData.php:getLowStockLots()
$lotes = $stmt->fetchAll();  // Esto es un array de arrays
foreach ($lotes as $lote) {
    echo $lote['planta_nombre'] . ' tiene stock: ' . $lote['cantidad_actual'];
    // Cada $lote es un array como:
    // ['id_lote' => 1, 'cantidad_actual' => 5, 'planta_nombre' => 'Rosa']
}
```

### while — Para BD:
```php
// Patrón común en modelos:
while ($row = $stmt->fetch(PDO::FETCH_ASSOC)) {
    $results[] = $row; // Añade cada fila al array
}
// El bucle se ejecuta mientras $stmt->fetch() devuelva algo
```

---

## 5. Funciones

Las funciones son bloques de código reutilizables. En SYSINECOLARA, los controladores son funciones globales.

### Sintaxis básica:
```php
// Código real de controller_helpers.php:
function jsonResponse(array $data, int $statusCode = 200): void
{
    // cuerpo de la función
    // array $data → parámetro obligatorio, debe ser array
    // int $statusCode = 200 → parámetro opcional, por defecto es 200
    // : void → la función no retorna nada
}
```

### Función con retorno:
```php
// De Plant.php:
public function getById(int $id): ?array
{
    // int $id → recibe un entero
    // : ?array → retorna un array O null
    $stmt = $this->db->prepare("SELECT * FROM plantas WHERE id_planta = :id");
    $stmt->execute([':id' => $id]);
    return $stmt->fetch(PDO::FETCH_ASSOC) ?: null;
    // Si fetch() encuentra algo, lo retorna. Si no, retorna null.
}
```

### Función con efectos secundarios (no retorna):
```php
// De controller_helpers.php:
function checkModuleAuth(): void
{
    if (!isset($_SESSION['user_id'])) {
        header('Location: ' . BASE_URL . 'login');
        exit(); // ← ¡termina el programa aquí!
    }
    // Si la sesión existe, la función termina silenciosamente
    // No retorna nada, solo "hace" algo
}
```

---

## 6. Strings (Cadenas de texto)

### Concatenación con `.`:
```php
$nombre = "Rosa";
echo "La planta se llama " . $nombre;  // Con punto
echo "La planta se llama $nombre";     // Con comillas dobles (interpolación)
// Ambos imprimen: "La planta se llama Rosa"
```

### Ejemplos reales:
```php
// En el FrontController:
$this->renderNotFound("El controlador '{$this->controllerName}' no existe.");
// Las {} dentro de comillas dobles permiten poner variables complejas

// En jsonResponse:
echo json_encode($data, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES);
// json_encode convierte un array a texto JSON
```

---

## 7. Include y Require

Para usar código de otros archivos:
```php
// Código real de AuditlogController.php (línea 1):
require_once __DIR__ . '/controller_helpers.php';
// __DIR__ es la carpeta del archivo actual
// Esto es como "copiar y pegar" el contenido de controller_helpers.php aquí

// Otro ejemplo en FrontController.php:
require_once $controllerFile;  // Carga el controlador dinámicamente
```

| Comando | Diferencia |
|---------|------------|
| `include` | Si el archivo no existe, sigue ejecutando (warning) |
| `require` | Si el archivo no existe, se detiene (error fatal) |
| `include_once` / `require_once` | Solo incluye UNA vez, evita duplicados |

---

## 8. Arrays y Strings: Funciones Útiles

Estas funciones aparecen CONSTANTEMENTE en el proyecto:

```php
// De controller_helpers.php:
$permisos = $_SESSION['user_permisos'] ?? [];
if (!in_array($codigo, $permisos, true)) {
    // in_array() pregunta: ¿$codigo está dentro del array $permisos?
    // true = comparación estricta (tipo y valor)
}

// De FrontController.php:
$segments = array_values(array_filter(explode('/', $uri)));
// explode()      → convierte string "a/b/c" en array ['a','b','c']
// array_filter() → elimina elementos vacíos
// array_values() → re-indexa el array (0,1,2...)

// De config.php o similar:
$requestUri = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
// parse_url() separa una URL en partes (ruta, query, etc.)
```

---

## 9. $_GET, $_POST, $_SESSION

PHP tiene variables "superglobales" — están disponibles en TODAS partes.

### $_GET — Datos de la URL:
```php
// URL: /plantas?action=get_plants
$action = $_GET['action'] ?? '';  // $action = 'get_plants'

// En plants.js se llama:
// url: `${baseUrl}?action=get_plants`
```

### $_POST — Datos del formulario:
```php
// Código real de LoginController.php:
$identificador = trim($_POST['nombre_usuario'] ?? ($_POST['email'] ?? ''));
$password = $_POST['password'] ?? '';
// trim() elimina espacios al inicio y final
```

### $_SESSION — Datos del usuario (persisten entre páginas):
```php
// Código real de LoginController.php (después del login):
$_SESSION['user_id'] = $userId;
$_SESSION['user_nombre'] = $user['nombre_usuario'];

// Luego en cualquier página:
function checkModuleAuth(): void {
    if (!isset($_SESSION['user_id'])) {
        // Redirigir al login
    }
}
```

| Variable | Contiene |
|----------|----------|
| `$_GET` | Parámetros de la URL (`?clave=valor`) |
| `$_POST` | Datos enviados por formularios |
| `$_SESSION` | Datos que persisten entre páginas (inicio de sesión) |
| `$_SERVER` | Información del servidor (URL, IP, navegador) |
| `$_FILES` | Archivos subidos (imágenes, PDFs) |
| `$_COOKIE` | Cookies del navegador |

---

## 10. Type Hints y Declaraciones

PHP moderno (7+) permite declarar tipos. SYSINECOLARA usa PHP 8.2:

```php
// Sin type hint (PHP 5, no recomendado):
function getById($id) { ... }

// Con type hint (PHP 7+, así está el proyecto):
function getById(int $id): ?array { ... }
//                  ^^^       ^^^^^
//                  |         └── Retorna array O null
//                  └── $id debe ser integer
```

**Tipos que verás:**
| Declaración | Significado |
|-------------|-------------|
| `string` | Texto |
| `int` | Número entero |
| `float` | Número decimal |
| `bool` | Verdadero/falso |
| `array` | Arreglo |
| `void` | No retorna nada |
| `?string` | String o null |
| `?array` | Array o null |
| `mixed` | Cualquier tipo |

---

## Resumen: Lo que aprendiste

| Concepto | Línea de código para recordar |
|----------|------------------------------|
| Variables | `$nombre = 'Rosa';` |
| Arrays | `$planta = ['id' => 1, 'nombre' => 'Rosa'];` |
| Condicionales | `if ($user) { ... } else { ... }` |
| match | `match ($action) { 'x' => fn(), default => ... }` |
| foreach | `foreach ($items as $item) { ... }` |
| Funciones | `function getById(int $id): ?array { ... }` |
| Includes | `require_once __DIR__ . '/helper.php';` |
| Superglobales | `$_POST['email']`, `$_SESSION['user_id']` |

---

> **Siguiente paso:** [[Programación Orientada a Objetos en PHP]] — claes, herencia, interfaces, namespaces y PDO.
