# ✅ Checklist de Defensa — Último Repaso

---

## 🎯 Conocimientos Obligatorios

### Arquitectura
- [ ] **MVC nativo**: Explicar cómo fluye una petición
  ```text
  Browser → Apache → index.php → FrontController → Controller → Model → MySQL → View
  ```
- [ ] **FrontController**: parseUrl → sanitize → ucfirst → `{Nombre}Controller.php`
- [ ] **Dos BD**: `sysinescolara` (operativa) + `SysInescolara-Seguridad` (seguridad)
- [ ] **Dual DB**: `new Database('default')` vs `new Database('security')`
- [ ] **PDO**: prepared statements con parámetros nombrados (`:id`)
- [ ] **Transacciones**: `beginTransaction()` → operaciones → `commit()` / `rollback()`

### Seguridad
- [ ] **Login 8 capas**: validación → reCAPTCHA → buscar usuario → password_verify → session_regenerate_id → cargar sesión → auditoría → remember me
- [ ] **RBAC 3 niveles**: `checkModuleAuth` → `checkPermisoOrFail` → `dashboardCheckPermiso`
- [ ] **47 permisos**: `ver_plantas`, `crear_plantas`, etc.
- [ ] **SQL Injection**: prepared statements (nunca concatenar)
- [ ] **XSS**: `htmlspecialchars()` en PHP, `escapeHtml()` en JS
- [ ] **CSRF**: `Csrf::generate()`, `Csrf::validate()`, `checkCsrf()`

### Base de Datos
- [ ] **Soft Delete** (11 modelos): UPDATE `activo=0` en vez de DELETE
- [ ] **FKs reales**: `compra_detalle.compra_id → compra(id)`
- [ ] **lastInsertId**: ⚠️ llamar antes de `commit()`
- [ ] **31 tablas**: ~23 operativas + ~8 seguridad

### Implementación
- [ ] **35 controladores**: 10 CRUD + 9 transaccionales + 5 seguridad + 8 sistema + 3 públicos
- [ ] **33 modelos**: todos extienden `Database`, implementan `ReadableInterface`
- [ ] **Auth helper**: `Auth::check()`, `Auth::hasPermiso()`, `Auth::isAdmin()`
- [ ] **DataTables**: inicialización AJAX, `columns.render`, `ajax.reload()`
- [ ] **PHPMailer**: Resend API, timeout 15s, sin SMTP_HOST

---

## 🎤 Explicaciones de 1 Minuto

### 1. ¿Cómo funciona el sistema?
> *"SYSINECOLARA es un MVC nativo en PHP 8.2. El FrontController recibe todas las peticiones, parsea la URL y carga el controlador correspondiente. El controlador verifica permisos, llama al modelo que ejecuta SQL con prepared statements, y devuelve JSON si es AJAX o HTML si es una vista. Usamos dos bases de datos: una operativa con 23 tablas y otra de seguridad con 8 tablas, conectadas por PDO con soporte SSL."*

### 2. ¿Cómo manejan la seguridad?
> *"Ocho capas en login: validación de campos, reCAPTCHA v2, búsqueda de usuario, password_verify con bcrypt, regeneración de sesión para prevenir session fixation, carga de permisos en sesión, registro en auditoría y cookie remember me. Para autorización usamos RBAC con 47 permisos en tres niveles de verificación. Las consultas SQL usan prepared statements contra inyección, y las vistas escapan output con htmlspecialchars contra XSS."*

### 3. ¿Cuál fue el mayor desafío técnico?
> *"El case-sensitive de Linux: los nombres de archivo tenían que coincidir exactamente con lo que produce ucfirst(sanitize(url)). Por ejemplo, 'unidades-medida' se convierte en 'Unidadesmedida', así que el archivo debe llamarse UnitmeasuresController.php exactamente. También el soporte de dos bases de datos sin ORM, y las transacciones atómicas en compras donde una operación afecta 4-5 tablas (cabecera, detalle, stock, cuenta por pagar)."*

---

## ❓ Posibles Preguntas y Respuestas

### Arquitectura

| Pregunta | Respuesta |
|----------|-----------|
| ¿Por qué MVC sin framework? | Para demostrar que entendemos los fundamentos; un framework ocultaría el enrutamiento, la gestión de sesiones y la seguridad. Para un sistema de tamaño medio, un framework como Laravel es sobredimensionado. |
| ¿Cuántas BD y por qué? | Dos: `sysinescolara` (operativa) y `SysInescolara-Seguridad` (seguridad). Aislamiento de responsabilidades, backups independientes, posible escalado a servidores distintos. |
| ¿Cómo evitan SQL injection? | Prepared statements con parámetros nombrados (`:id`). Los datos nunca se concatenan en el SQL. |
| ¿Qué pasa si el controlador no existe? | FrontController devuelve 404: página HTML para navegación normal, JSON `{success:false}` para peticiones AJAX. |

### FrontController

| Pregunta | Respuesta |
|----------|-----------|
| ¿Qué hace sanitize()? | Elimina todo excepto `[a-zA-Z0-9_]`. Ej: `unidades-medida` → `unidadesmedida`. |
| ¿Cómo maneja los guiones? | Separa por `-`, aplica `ucfirst` a cada parte y concatena: `unidades-medida` → `['unidades', 'medida']` → `['Unidades', 'Medida']` → `'Unidadesmedida'`. |
| ¿Por qué se renombraron archivos? | Linux es case-sensitive. `ucfirst('auditoria')` = `'Auditoria'`, pero el archivo se llamaba `AuditlogController.php`. Hubo que renombrar 3 archivos. |

### Seguridad

| Pregunta | Respuesta |
|----------|-----------|
| ¿Qué es session_regenerate_id? | Previene session fixation: después del login, cambia el ID de sesión para invalidar cualquier ID que un atacante haya podido obtener antes de la autenticación. |
| ¿Cómo se almacenan las contraseñas? | `password_hash($pass, PASSWORD_DEFAULT)` → hash bcrypt de 60 caracteres. Se verifican con `password_verify($pass, $hash)`. Nunca en texto plano. |
| ¿Cómo funciona reCAPTCHA? | Google genera un token en el cliente; el servidor lo envía a la API de Google junto con la secret key para validación. |
| ¿Cuántos permisos hay? | 47 códigos: `ver_plantas`, `crear_plantas`, `editar_plantas`, `eliminar_plantas`, etc. |
| ¿Qué hace checkPermisoOrFail? | Si el usuario no es admin (`rol_id !== 1`), busca el permiso en `$_SESSION['user_permisos']` con `in_array()`. Si no lo tiene, devuelve 403. |

### Base de Datos

| Pregunta | Respuesta |
|----------|-----------|
| ¿Cuántas tablas hay? | ~23 operativas + ~8 de seguridad = ~31 totales. |
| ¿Qué modelos usan soft delete? | 11: Plantas, Lotes, Especies, Insumos, Herramientas, Trabajadores, Clientes, Proveedores, Ubicaciones, UnidadMedida, Tareas. |
| ¿Qué es lastInsertId? | Devuelve el último ID generado por AUTO_INCREMENT. ⚠️ Debe llamarse **antes** de `commit()` porque después del commit el ID se pierde. |
| ¿Qué son las FKs reales? | Claves foráneas declaradas en SQL (`FOREIGN KEY (compra_id) REFERENCES compra(id)`) que garantizan integridad referencial a nivel de BD. |

### Implementación

| Pregunta | Respuesta |
|----------|-----------|
| ¿Cuántos controladores hay? | ~35: 10 CRUD base, 9 transaccionales, 5 seguridad, 8 sistema, 3 públicos. |
| ¿Cuántos modelos? | 33, cada uno extiende `Database` e implementa `ReadableInterface`. |
| ¿Qué hace DashboardController? | 667 líneas, dos funciones: mostrar KPIs (16 indicadores, 2 gráficos) y servir como router para 22+ vistas de módulos. |
| ¿Cómo funciona DataTables? | Se inicializa con `ajax: {url}`, el servidor devuelve JSON, DataTables renderiza las filas con `columns.render`. |
| ¿Cómo se envía el correo? | PHPMailer configurado con Resend API (Render bloquea SMTP 587). Timeout 15s, instancia se resetea si falla. |

---

## ⚠️ Bugs Conocidos (Si preguntan)

| Bug | Causa | Estado |
|-----|-------|--------|
| 🐛 Password recovery "expirado" | `validateToken` usaba `NOW()` de MySQL; desfase con PHP en Render | Fix aplicado (PHP time), sin probar |
| 🐛 Usuarios vacío en Render | JOIN hardcodeado a `sysinescolara.trabajadores` | Revertido a hardcodeado |
| 🐛 DataTables sin datos | Schema mismatch entre BD local y Render | Sin resolver |

---

## 💡 Tips para la Defensa

| Consejo | Explicación |
|---------|-------------|
| 🖼️ **Muestra diagramas** | Lleva impreso o preparado el diagrama de arquitectura — es visual y demuestra que entiendes el flujo completo |
| 🤔 **Habla de decisiones** | "Elegimos X porque..." muestra pensamiento crítico, no solo implementación técnica |
| 🐛 **Reconoce bugs** | Mencionar las limitaciones y cómo las resolverías es mejor que pretender que no existen |
| 🗣️ **Usa terminología precisa** | prepared statements, session fixation, RBAC, soft delete, PDO::FETCH_ASSOC |
| ❓ **Si no sabes algo** | Di "No lo recuerdo ahora, pero lo resolvería revisando los logs de Apache y la documentación técnica" |

---

## ⚡ Quick Reference

```text
FrontController → parseUrl → sanitize → ucfirst → {Nombre}Controller.php
                                                      ↓
                                              index() → checkModuleAuth()
                                                         ↓
                                              AJAX? → acción específica
                                              HTML? → require vista
                                                         ↓
                                              Modelo → SQL preparado
                                                         ↓
                                              jsonResponse() o vista

$_SESSION después del login:
  user_id | user_email | user_nombre | user_rol_id | user_permisos: [...]

checkPermisoOrFail('codigo'):
  Auth::isAdmin()? → sí: ok
  Auth::hasPermiso(codigo)? → sí: ok | no: HTTP 403

Conexión BD:
  new Database('default')  = sysinescolara (datos operativos)
  new Database('security') = SysInescolara-Seguridad (seguridad)
```

---

## 📦 Lo que NO debes olvidar

- `index.php` define `BASE_URL`, `APP_ENV`, timezone, carga autoload y ejecuta FrontController
- `.htaccess` redirige TODAS las rutas a `index.php`
- `config.php` define constantes desde `getenv()` (`.env` o variables de entorno)
- `Database.php` construye DSN, conecta PDO, soporta SSL
- `FrontController.php` parsea URL, sanitiza segmentos, carga controlador
- `Auth.php` maneja sesión: `check()`, `hasPermiso()`, `isAdmin()`, `attempt()`, `logout()`
- `controller_helpers.php`: `jsonResponse()`, `checkPermisoOrFail()`, `isAjaxRequest()`, `getRequestData()`
