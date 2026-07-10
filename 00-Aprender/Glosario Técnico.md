# Glosario Técnico

> Todos los términos que aparecen en el proyecto, explicados de forma simple.

---

## A

**AJAX** — Técnica que permite a JavaScript enviar/recibir datos del servidor sin recargar la página. En el proyecto: todas las operaciones CRUD (crear, editar, eliminar) usan AJAX con `$.ajax()`.

**Apache** — Servidor web que recibe las peticiones HTTP y ejecuta PHP. Usa `mod_rewrite` para redirigir todas las URLs al `index.php`.

**Auditoría (AuditLog)** — Registro de cada operación crítica en la BD (`auditoria_logs`). Cada CREATE, UPDATE, DELETE deja una traza con usuario, fecha, IP, datos viejos y nuevos.

**Autoloading** — Mecanismo para cargar clases automáticamente sin `require_once`. El proyecto usa Composer con PSR-4 para cargar clases con namespaces.

---

## B

**BASE_URL** — Constante que define la raíz del proyecto. Se usa en todas las URLs (CSS, JS, AJAX, redirecciones). Ej: `http://localhost/sys-inescolara/`.

**Bootstrap 5** — Framework CSS para interfaces responsive. Usa sistema de rejilla (grid) de 12 columnas, componentes como modales, botones, tarjetas.

**Bcrypt** — Algoritmo de hash para contraseñas. Genera strings de 60 caracteres. Resistente a ataques de fuerza bruta porque es deliberadamente lento.

---

## C

**Chart.js** — Librería JavaScript para gráficos (doughnut, bar, line). En el dashboard: gráfico de plantas por especie y resumen de inventario.

**checkModuleAuth()** — Helper que verifica que el usuario tenga sesión activa. Si no, redirige al login (o devuelve 401 JSON si es AJAX).

**checkPermisoOrFail()** — Helper que verifica un permiso específico. Si el usuario no tiene el permiso o no es admin, devuelve 403.

**Composer** — Gestor de dependencias de PHP. El proyecto usa `dompdf` y `phpmailer`. El autoloading PSR-4 se configura en `composer.json`.

**commit()** — Confirma una transacción en MySQL. Hace permanentes todos los cambios desde el último `beginTransaction()`.

**Controller** — Capa que recibe la petición, orquesta la lógica (validar, llamar al modelo, preparar la vista). En el proyecto: funciones globales en archivos como `PlantasController.php`.

**CRUD** — Create, Read, Update, Delete. Las 4 operaciones básicas de cualquier módulo. El proyecto estandarizó: `add()`, `getAll()`, `getById()`, `update()`, `delete()`.

**CSRF (Cross-Site Request Forgery)** — Ataque donde un sitio malicioso envía peticiones falsas a otro sitio donde la víctima está autenticada. El proyecto implementa protección parcial con `Csrf.php` (genera token en sesión, lo valida en POST no-AJAX).

---

## D

**Dashboard** — Página principal del sistema con 16 KPIs, 2 gráficos, feed de actividad y alertas de stock. También funciona como router para 22+ vistas de módulos.

**DataTables** — Plugin jQuery que convierte tablas HTML en tablas interactivas con búsqueda, ordenamiento, paginación y carga AJAX.

**DeletableInterface** — Interfaz que define `delete()`, `exists()`, `restore()`. La implementan los 11 modelos con soft delete.

**Docker** — Plataforma de contenedores. El proyecto incluye `docker-compose.yml` con PHP 8.2 Apache + MySQL 8.0 + phpMyAdmin.

**DSN (Data Source Name)** — String de conexión PDO: `mysql:host=localhost;port=3306;dbname=sysinescolara;charset=utf8mb4`.

---

## E

**env_loader.php** — Carga las variables del archivo `.env` usando `putenv()`, `$_ENV` y `$_SERVER`. Lee línea por línea, ignora comentarios (`#`) y líneas vacías.

**EsModule (ES Modules)** — Sistema de módulos de JavaScript moderno. El proyecto estructura el JS en módulos con import/export.

---

## F

**fetch() vs fetchAll()** — Métodos de PDO: `fetch()` devuelve una sola fila, `fetchAll()` devuelve todas las filas. Ambos usan `PDO::FETCH_ASSOC` para obtener arrays asociativos.

**FK (Foreign Key)** — Clave foránea. Columna que referencia la PK de otra tabla. Ej: `planta.id_especie → especie.id`. Garantiza integridad referencial.

**Font Awesome 6** — Librería de iconos vectoriales. Se usa en botones, sidebar, indicadores visuales.

**FormData** — API de JavaScript para construir datos de formulario, incluyendo archivos. Se usa en las peticiones AJAX que envían imágenes.

**FrontController** — Clase que recibe TODAS las peticiones, parsea la URL y carga el controlador correcto. Es el punto de entrada único.

---

## H

**hash_equals()** — Función PHP para comparar strings de forma segura contra timing attacks. Se usa en `Csrf::validate()`.

**htmlspecialchars()** — Escapa caracteres HTML (`<`, `>`, `&`, `"`, `'`) para prevenir XSS. Se usa en las vistas PHP.

**HTTP Status Codes** — Códigos de respuesta HTTP:
- 200: OK
- 400: Bad Request (datos inválidos)
- 401: No autorizado (sin sesión)
- 403: Prohibido (sin permiso)
- 404: No encontrado
- 419: CSRF token inválido
- 500: Error interno

---

## I

**index.php** — Punto de entrada del proyecto. Apache redirige todas las peticiones aquí mediante `.htaccess`. Define constantes globales, carga Composer autoload, inicia el FrontController.

**isAjaxRequest()** — Helper que detecta si la petición viene de JavaScript. Busca el header `X-Requested-With: XMLHttpRequest`.

---

## J

**jQuery** — Librería JavaScript que simplifica la manipulación del DOM, eventos y AJAX. En el proyecto: `$.ajax()`, `$(selector)`, `$(document).ready()`.

**jsonResponse()** — Helper que devuelve JSON + código HTTP. Se usa en TODAS las respuestas AJAX del sistema.

---

## L

**lastInsertId()** — Método PDO que devuelve el último ID generado por `AUTO_INCREMENT`. ⚠️ Debe llamarse **antes** de `commit()` en transacciones.

**LEFT JOIN** — JOIN que devuelve TODOS los registros de la tabla izquierda, aunque no tengan correspondencia en la derecha. Ej: plantas LEFT JOIN especie (por si la especie fue eliminada).

---

## M

**Mermaid** — Lenguaje de diagramas en Markdown. Los archivos de documentación usan Mermaid para diagramas de flujo, secuencia y ER.

**Modelo** — Clase que extiende `Database` y encapsula la lógica de acceso a datos. 33 modelos en total, cada uno mapea una tabla de BD.

**MVC (Model-View-Controller)** — Patrón de arquitectura que separa la aplicación en 3 capas: Modelo (datos), Vista (interfaz), Controlador (lógica). El proyecto lo implementa sin framework.

---

## N

**Namespace** — Sistema de PHP para organizar clases en carpetas virtuales. El proyecto usa `SysInescolara\models`, `SysInescolara\controllers`, `SysInescolara\core`, `SysInescolara\helpers`, `SysInescolara\interfaces`.

**NOW()** — Función de MySQL que devuelve la fecha/hora actual del servidor de BD. En el password recovery, se reemplazó por la hora de PHP para evitar desfases.

---

## O

**ORM (Object-Relational Mapping)** — Técnica para mapear tablas de BD a objetos. El proyecto NO usa ORM — las consultas SQL se escriben directamente.

---

## P

**password_hash() / password_verify()** — Funciones PHP para hashear y verificar contraseñas. Usan bcrypt automáticamente. Generan hash de 60 caracteres.

**PDO (PHP Data Objects)** — Extensión de PHP para acceder a bases de datos de forma segura. Soporta prepared statements, múltiples drivers (MySQL, PostgreSQL), transacciones.

**PDO::ERRMODE_EXCEPTION** — Modo de error de PDO que lanza excepciones en vez de retornar false. Facilita el manejo de errores con try/catch.

**PDO::FETCH_ASSOC** — Modo de fetch que devuelve arrays asociativos (nombre_columna → valor).

**PHPMailer** — Librería para envío de correos. Configurada con timeout 15s y Resend API.

**Polling** — Técnica de consulta periódica. Las notificaciones se actualizan cada 5 segundos preguntando al servidor.

**Prepared Statement** — Consulta SQL donde los datos se pasan como parámetros separados. Previene SQL injection porque los valores nunca se concatenan en el SQL.

**PSR-4** — Estándar de PHP para autoloading. Mapea namespaces a directorios: `SysInescolara\models\Planta` → `app/models/Planta.php`.

---

## R

**RBAC (Role-Based Access Control)** — Control de acceso basado en roles. Usuarios tienen un rol, roles tienen permisos. 47 permisos en 3 niveles de verificación.

**ReadableInterface** — Interfaz que define `getAll()`, `getById()`, `getLastInsertId()`. Todos los modelos la implementan.

**reCAPTCHA v2** — Servicio de Google que distingue humanos de bots. Muestra un checkbox "No soy un robot". Se verifica en el servidor con la secret key.

**Render** — Plataforma cloud donde se despliega el proyecto. Usa Docker + Aiven MySQL.

**Resend** — API de envío de correos. Reemplaza a SMTP porque Render bloquea el puerto 587.

**rollback()** — Revierte una transacción. Deshace TODOS los cambios desde el último `beginTransaction()`.

**Router** — Mecanismo que determina qué código ejecutar según la URL. En el proyecto: el FrontController hace de router.

---

## S

**sanitize()** — Método del FrontController que elimina caracteres no alfanuméricos de los segmentos de URL. Convierte `unidades-medida` → `unidadesmedida`.

**session_regenerate_id()** — Cambia el ID de sesión después del login. Previene session fixation (ataque donde un atacante fuerza un ID de sesión conocido).

**session_destroy()** — Elimina la sesión actual. Se usa al cerrar sesión, junto con limpiar `$_SESSION` y eliminar la cookie.

**Session Fixation** — Ataque donde el atacante obtiene o fuerza un ID de sesión antes del login. La defensa es `session_regenerate_id()` después de autenticar.

**Soft Delete** — Borrado lógico: en vez de DELETE, se hace UPDATE `activo = 0`. Los datos se conservan para auditoría e historial. 11 modelos lo usan.

**SQL Injection** — Ataque donde se inserta código SQL malicioso en las entradas. Se previene con prepared statements.

**SweetAlert2** — Librería para modales JavaScript bonitos. Se usa para confirmaciones de eliminación y mensajes de éxito/error.

---

## T

**Transacción** — Conjunto de operaciones que se ejecutan como una sola unidad atómica. Si una falla, todas se revierten (rollback). Ej: registrar una compra afecta 4-5 tablas.

**Type Hint** — Declaración del tipo de una variable, parámetro o retorno. PHP 8.2 soporta tipos `int`, `string`, `array`, `?type` (nullable), etc.

---

## U

**ucfirst()** — Función PHP que pone en mayúscula la primera letra de un string. El FrontController la usa para construir nombres de controlador: `ucfirst('plantas')` = `'Plantas'`.

---

## V

**ValidationTrait** — Trait PHP que proporciona métodos de validación reutilizables (`validate()`, reglas por tipo). Los modelos la usan con `use ValidationTrait`.

**Vista** — Archivo PHP que genera HTML. Recibe datos del controlador y los pinta con Bootstrap. Las vistas del dashboard se cargan con `require`.

---

## X

**X-Requested-With** — Header HTTP que jQuery añade a las peticiones AJAX. El helper `isAjaxRequest()` lo detecta para diferenciar peticiones AJAX de HTML.

**XSS (Cross-Site Scripting)** — Ataque donde se inyectan scripts maliciosos en el navegador. Se previene escapando output con `htmlspecialchars()` en PHP y `escapeHtml()` en JavaScript.
