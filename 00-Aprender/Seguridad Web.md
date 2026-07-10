# Seguridad Web (con SYSINECOLARA)

> **Objetivo:** Aprender los fundamentos de seguridad web usando el LoginController y el sistema de permisos del proyecto. Esto cubre autenticación, autorización, protección contra ataques y buenas prácticas.

---

## 1. Autenticación vs Autorización

Son dos conceptos distintos que se confunden frecuentemente:

| Concepto | Pregunta | En SYSINECOLARA |
|----------|----------|-----------------|
| **Autenticación** | ¿QUIÉN eres? | `LoginController::login()` — verifica usuario + contraseña |
| **Autorización** | ¿QUÉ puedes hacer? | `checkPermisoOrFail('PLANTAS_CREATE')` — verifica permiso |

```
Usuario → [AUTENTICACIÓN] → ¿Eres admin@inescolara?
                            Sí → [AUTORIZACIÓN] → ¿Puedes crear plantas?
                                                   Sí → Ejecutar acción
                                                   No → Error 403
                            No → Error 401 (No autorizado)
```

---

## 2. Sistema de Autenticación (LoginController)

### El flujo completo (código real):

```php
function login() {
    // PASO 1: Validar que enviaron datos
    $identificador = trim($_POST['nombre_usuario'] ?? '');
    $password = $_POST['password'] ?? '';

    if ($identificador === '' || $password === '') {
        renderLoginView("Complete todos los campos.");
        return;
    }

    // PASO 2: Verificar reCAPTCHA (contra bots)
    $recaptchaToken = $_POST['g-recaptcha-response'] ?? '';
    // Llamada a Google para verificar que no es un bot
    $verifyResponse = file_get_contents(
        'https://www.google.com/recaptcha/api/siteverify', ...
    );
    $verifyData = json_decode($verifyResponse, true);
    if (!($verifyData['success'] ?? false)) {
        renderLoginView("Verificación de seguridad fallida.");
        return;
    }

    // PASO 3: Autenticar contra BD
    $user = $userModel->authenticate($identificador, $password);
    // authenticate() usa password_verify() internamente

    if ($user) {
        // PASO 4: Regenerar ID de sesión (ANTI session fixation)
        session_regenerate_id(true);

        // PASO 5: Guardar datos en sesión
        $_SESSION['user_id'] = $user['id'];
        $_SESSION['user_nombre'] = $user['nombre_usuario'];

        // PASO 6: Cargar permisos
        $_SESSION['user_permisos'] = $userModel->getRolePermissions(...);

        // PASO 7: Registrar en auditoría
        AuditLog::record('LOGIN', 'usuarios', $userId, null, [...]);

        // PASO 8: Redirect al dashboard
        header('Location: ' . BASE_URL . 'dashboard');
        exit();
    }

    renderLoginView("Usuario o contraseña incorrectos.");
}
```

**8 capas de seguridad en un solo flujo:**
1. Validación de campos vacíos
2. Google reCAPTCHA v2
3. `password_verify()` contra hash
4. `session_regenerate_id()` (anti session fixation)
5. Datos de sesión
6. Carga de permisos
7. Auditoría
8. Cookie "Remember Me" (opcional)

---

## 3. Password Hashing (NUNCA guardes contraseñas en texto plano)

### ❌ MAL (NUNCA hagas esto):
```php
// Guardar contraseña directamente:
$sql = "INSERT INTO usuarios (password) VALUES ('" . $_POST['password'] . "')";
// Si alguien roba la BD, tiene TODAS las contraseñas
```

### ✅ BIEN (cómo se hace en el proyecto):
```php
// Al crear usuario:
$hash = password_hash($password, PASSWORD_DEFAULT);
// $hash se ve así: $2y$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy

// Al hacer login:
if (password_verify($password, $hash)) {
    // Contraseña correcta
} else {
    // Contraseña incorrecta
}
```

**¿Qué hace `password_hash()`?**
- Aplica un algoritmo de hash (bcrypt por defecto)
- Agrega un "salt" aleatorio (cada hash es único aunque la password sea igual)
- Es LENTO a propósito (dificulta ataques de fuerza bruta)
- El `PASSWORD_DEFAULT` se actualiza solo con nuevas versiones de PHP

---

## 4. reCAPTCHA v2 (Protección contra Bots)

Google reCAPTCHA distingue humanos de bots:

```php
// En el formulario HTML:
<div class="g-recaptcha" data-sitekey="6LeIxAcTAAAAAJcZVRqyHh71U..."></div>

// En el servidor (LoginController.php):
$recaptchaToken = $_POST['g-recaptcha-response'] ?? '';
$secretKey = getenv('RECAPTCHA_SECRET_KEY');

// Verificar con Google:
$response = file_get_contents(
    'https://www.google.com/recaptcha/api/siteverify',
    false,
    stream_context_create([
        'http' => [
            'method' => 'POST',
            'content' => http_build_query([
                'secret' => $secretKey,
                'response' => $recaptchaToken,
                'remoteip' => $_SERVER['REMOTE_ADDR'],
            ]),
        ],
    ])
);

$data = json_decode($response, true);
if (!($data['success'] ?? false)) {
    // Es un bot o la verificación falló
}
```

> **¿Por qué es importante?** Sin reCAPTCHA, un atacante puede probar millones de contraseñas por segundo (fuerza bruta). Con reCAPTCHA, cada intento requiere interacción humana.

---

## 5. Session Fixation (y cómo evitarlo)

### El ataque:
1. Atacante obtiene un ID de sesión válido (ej: `PHPSESSID=ABC123`)
2. Atacante engaña a la víctima para que use ese ID
3. Víctima inicia sesión con el ID del atacante
4. Atacante usa el mismo ID y tiene acceso como la víctima

### La solución (`session_regenerate_id()`):
```php
// En LoginController.php, después de autenticar:
session_regenerate_id(true);
// Esto CAMBIA el ID de sesión después del login
// El ID viejo (que el atacante conoce) ya no sirve
```

---

## 6. Control de Acceso Basado en Roles (RBAC)

SYSINECOLARA tiene un sistema completo de permisos:

### 3 niveles de verificación:

```php
// NIVEL 1: ¿Hay sesión activa?
function checkModuleAuth(): void {
    if (!isset($_SESSION['user_id'])) {
        header('Location: ' . BASE_URL . 'login');
        exit();
    }
}

// NIVEL 2: ¿Tiene permiso específico?
function checkPermisoOrFail(string $codigo): void {
    $permisos = $_SESSION['user_permisos'] ?? [];
    if (!in_array($codigo, $permisos, true)) {
        jsonResponse([
            'success' => false,
            'message' => 'No tienes permiso para realizar esta acción.',
        ], 403);
    }
}

// NIVEL 3 (DashboardController): Recarga permisos en cada petición
function dashboardCheckPermiso(string $codigo): void {
    // Recarga permisos desde BD en CADA request
    // (así los cambios de rol se reflejan al instante)
    dashboardCheckAuth();
    $userModel = new User();
    $_SESSION['user_permisos'] = $userModel->getRolePermissions(...);
}
```

### Los 47 permisos del sistema:
```php
// Así se definen
'PLANTAS_VIEW'       → Solo ver el módulo
'PLANTAS_CREATE'     → Crear plantas
'PLANTAS_EDIT'       → Editar plantas
'PLANTAS_DELETE'     → Eliminar plantas
'COMPRAS_CREATE'     → Crear compras
'COMPRAS_COMPLETE'   → Recibir/Cancelar compras
'VENTAS_PDF'         → Descargar PDF
// ... y 40 más
```

### ¿Cómo se asignan?
```
Usuario → tiene_un → Rol → tiene_muchos → Permisos
                          → puede_tener → PermisosExtra (por usuario)
```

Las tablas en la BD `SysInescolara-Seguridad`:
```
roles              → id_rol, nombre_rol
roles_permisos     → id_rol, codigo_permiso
usuarios           → id_usuario, id_rol, ...
usuario_permisos   → id_usuario, codigo_permiso (permisos extra)
```

---

## 7. Protección contra SQL Injection

### ❌ VULNERABLE:
```php
$id = $_GET['id'];  // El usuario puede poner: 1; DROP TABLE plantas;
$sql = "SELECT * FROM plantas WHERE id = " . $id;
// El atacante ha borrado la tabla plantas
```

### ✅ SEGURO (como se hace en el proyecto):
```php
// Consultas preparadas con parámetros NOMBRADOS:
$stmt = $db->prepare("SELECT * FROM plantas WHERE id_planta = :id");
$stmt->execute([':id' => $id]);
// :id SIEMPRE será tratado como DATO, no como SQL

// O con parámetros POSICIONALES:
$stmt = $db->prepare("SELECT * FROM plantas WHERE id_planta = ?");
$stmt->execute([$id]);
```

> **Regla de oro:** NUNCA concatenes variables en SQL. Siempre usa `prepare()` + `execute()`.

---

## 8. Protección contra XSS (Cross-Site Scripting)

### ¿Qué es XSS?
Un atacante escribe código JavaScript en un campo de texto. Cuando otro usuario ve ese texto, el JS se ejecuta.

### ❌ VULNERABLE:
```php
echo "<h1>" . $_POST['nombre'] . "</h1>";
// Si el usuario escribe: <script>alert('hackeado')</script>
// Se ejecuta el script
```

### ✅ SEGURO:
```php
// En las vistas de SYSINECOLARA:
<?= htmlspecialchars($plant['nombre_comun']) ?>
<!-- htmlspecialchars convierte:
     < → &lt;
     > → &gt;
     " → &quot;
     & → &amp;
     El script ya no se ejecuta -->
```

### En JavaScript:
```javascript
// helpers.js:
function escapeHtml(text) {
    const div = document.createElement('div');
    div.textContent = text;  // ← Esto escapa automáticamente
    return div.innerHTML;
}
```

---

## 9. Protección contra CSRF (Cross-Site Request Forgery)

Aunque SYSINECOLARA no implementa tokens CSRF explícitos, usa medidas mitigantes:

1. **Verificación de AJAX**: `isAjaxRequest()` verifica `X-Requested-With`
2. **Sesión requerida**: Sin sesión, cualquier acción es redirigida al login
3. **Permisos verificados**: Aunque alguien haga una petición POST falsa, necesita tener el permiso

Para implementar tokens CSRF (mejora pendiente):
```php
// Generar token:
$_SESSION['csrf_token'] = bin2hex(random_bytes(32));

// En formularios:
<input type="hidden" name="csrf_token" value="<?= $_SESSION['csrf_token'] ?>">

// Verificar:
if ($_POST['csrf_token'] !== $_SESSION['csrf_token']) {
    die("Token CSRF inválido");
}
```

---

## 10. Auditoría (Registro de Actividades)

Cada acción importante queda registrada:

```php
// En cualquier controlador:
AuditLog::record(
    'CREATE',       // ¿Qué pasó? (CREATE, UPDATE, DELETE, LOGIN, LOGOUT)
    'plantas',      // ¿En qué tabla?
    $newId,         // ¿Qué registro?
    null,           // ¿Valor anterior?
    $data           // ¿Valor nuevo?
);
```

**Lo que guarda la tabla `auditoria_logs`:**
```
┌──────────┬───────────┬────────┬──────────────────┐
│ usuario  │ acción    │ tabla  │ fecha            │
├──────────┼───────────┼────────┼──────────────────┤
│ Admin    │ CREATE    │ plantas│ 2024-01-15 10:30 │
│ Admin    │ LOGIN     │ usuarios│ 2024-01-15 09:00│
│ Juan     │ UPDATE    │ compra │ 2024-01-14 15:20 │
└──────────┴───────────┴────────┴──────────────────┘
```

**¿Por qué es importante?**
- Saber QUIÉN hizo QUÉ y CUÁNDO
- Detectar accesos no autorizados
- Poder revertir cambios (el `valor_anterior` es un JSON con los datos viejos)

---

## 11. Variables de Entorno (.env)

Las credenciales NUNCA van en el código. Se cargan desde `.env`:

```env
# .env (NUNCA se sube a GitHub)
DB_HOST=localhost
DB_NAME=sysinescolara
DB_USER=root
DB_PASSWORD=secreto123

RECAPTCHA_SITE_KEY=6LeIxAcTAAAAAJcZVRqyHh71U...
RECAPTCHA_SECRET_KEY=6LeIxAcTAAAAAGG-vFI1TnRWxMZNF...
```

```php
// Database.php:
$host = getenv('DB_HOST') ?: 'localhost';
$password = getenv('DB_PASSWORD') ?: '';
// getenv() lee variables de entorno
// Si no existe, usa el valor por defecto después de ?:
```

> **Regla:** Si tiene una contraseña, API key, o secreto → va en `.env`, NO en el código.

---

## 12. Resumen de Seguridad en SYSINECOLARA

| Amenaza | Protección | Dónde |
|---------|------------|-------|
| Fuerza bruta | reCAPTCHA v2 | LoginController |
| Contraseñas robadas | `password_hash()` + bcrypt | User.php |
| Session fixation | `session_regenerate_id()` | LoginController |
| SQL injection | Prepared statements | TODOS los modelos |
| XSS | `htmlspecialchars()` | TODAS las vistas |
| Acceso no autorizado | `checkPermisoOrFail()` | Cada controlador |
| Robo de sesión | Verificación en cada request | controller_helpers |
| Pérdida de datos | Auditoría + Soft Delete | AuditLog + modelos |
| Exposición de secrets | `.env` + `getenv()` | Database.php |

---

## Bonus: La Clase Auth (app/helpers/Auth.php)

El helper `Auth` es la clase central de seguridad. Todos los controladores la usan indirectamente a través de `checkModuleAuth()` y `checkPermisoOrFail()`.

### Métodos estáticos de Auth

```php
Auth::check()           // ¿Hay sesión activa? (existe $_SESSION['user_id'])
Auth::id()              // ID del usuario logueado
Auth::name()            // Nombre del usuario
Auth::email()           // Email del usuario
Auth::roleId()          // ID del rol (1=admin)
Auth::isAdmin()         // ¿Es rol_id === 1?
Auth::permisos()        // Array de códigos de permiso
Auth::hasPermiso('codigo')  // ¿Tiene un permiso específico?
Auth::hasModuleAccess('modulo', 'accion')  // ¿Tiene acceso a módulo+acción?
Auth::attempt(email, pass)  // Intentar login (carga sesión si OK)
Auth::logout()          // Destruir sesión y cookie
```

### Cómo se cargan los permisos en sesión

```php
// En Auth::attempt() después de autenticar:
Auth::set([
    'user_id'       => $user['id'],
    'user_nombre'   => $user['nombre_usuario'],
    'user_email'    => $user['correo_electronico'],
    'user_avatar'   => $user['avatar'],
    'user_rol_id'   => $user['rol_id'],
    'user_permisos' => $userModel->getRolePermissions(rol_id, user_id),
    // ↑ Esto consulta rol_permisos + usuario_permisos
]);
```

### Cómo se verifica un permiso

```php
// checkPermisoOrFail('ver_plantas') internamente hace:
Auth::isAdmin()          // Admin pasa todo
    ?:                   // Si no es admin:
Auth::hasPermiso('ver_plantas')  // in_array('ver_plantas', $_SESSION['user_permisos'])
    ?:                   // Si no tiene el permiso:
jsonResponse(['success' => false, 'message' => 'No tienes permiso...'], 403);
```

---

## Bonus: La Clase Csrf (app/helpers/Csrf.php)

Protege contra **Cross-Site Request Forgery** (peticiones falsas de otros sitios).

```php
Csrf::generate()   // Crea un token aleatorio de 64 caracteres y lo guarda en $_SESSION
Csrf::validate(token)  // Compara el token recibido con el de sesión (timeout-attack safe)
Csrf::render()     // Genera: <input type="hidden" name="_csrf_token" value="...">
```

### ¿Dónde se usa?

```php
// En controller_helpers.php:
function checkCsrf(): void
{
    if ($_SERVER['REQUEST_METHOD'] !== 'POST') return;  // Solo en POST
    if (isAjaxRequest()) return;                         // No en AJAX (manejo manual)
    $data = getRequestData();
    $token = $data['_csrf_token'] ?? '';
    Csrf::validate($token);  // 419 si es inválido
}

// En el formulario HTML (si no es AJAX):
<form method="POST">
    <?= Csrf::render() ?>  <!-- Renderiza el hidden input -->
    ...
</form>
```

> ⚠️ **Estado actual:** `checkCsrf()` solo se aplica en formularios no-AJAX. Las peticiones AJAX aún no tienen CSRF protection integrada. Es una mejora pendiente (Fase 6).

---

> **Siguiente paso:** [[Arquitectura del Sistema]] — cómo todo esto se organiza en MVC.
