# 📖 Guía de Estudio para la Defensa

---

## 1. 🏗️ Arquitectura

### ¿Por qué MVC sin frameworks?

| ✅ A favor | ❌ En contra |
|------------|-------------|
| Control total del código | Routing manual |
| Aprendes cómo funciona realmente una web | Sin ORM (SQL directo) |
| Sin dependencias externas | Sin herramientas mágicas |
| Fácil de entender para proyecto escolar | Más código boilerplate |

> **Respuesta para la defensa:**
> *"Elegimos MVC sin framework porque queríamos demostrar que entendemos los fundamentos. Usar Laravel o Symfony ocultaría la lógica real del enrutamiento, la gestión de sesiones y la seguridad. Además, para un sistema de tamaño medio como este, un framework completo es sobredimensionado."*

### ¿Cómo funciona el FrontController?

```text
1. Apache recibe la request
2. .htaccess redirige todo a index.php
3. FrontController::__construct() inicia sesión y llama parseUrl()
4. parseUrl() extrae segmentos, sanitiza, determina controlador/acción/params
5. loadController() busca el archivo y lo ejecuta
6. El controlador decide: JSON (AJAX) o HTML (vista)
```

> ⚠️ **Clave:** `ucfirst(sanitize($url))` determina el nombre del archivo. Por eso en Linux hay que respetar mayúsculas/minúsculas. Ej: `unidades-medida` → `UnidadesmedidaController.php`.

### ¿Por qué dos bases de datos?

| Base de datos | Contenido | Tablas |
|--------------|-----------|--------|
| `sysinescolara` | Datos operativos (plantas, ventas, compras) | ~23 |
| `SysInescolara-Seguridad` | Seguridad (usuarios, roles, permisos, auditoría) | 8 |

> **Razón:** Separación de responsabilidades. Los datos de seguridad son críticos y conviene aislarlos. Permite backups independientes y posible escalado a servidores diferentes.

### ¿Cómo se manejan las transacciones?

```php
$this->beginTransaction();
try {
    $this->insertCompra($data);
    $compraId = $this->lastInsertId(); // ⚠️ ANTES del commit
    $this->insertDetalle($compraId, $items);
    $this->commit();
    return $compraId;
} catch (Exception $e) {
    $this->rollback(); // Deshacer TODO si algo falla
    return false;
}
```

> ⚠️ **Bug conocido:** No llamar a `lastInsertId()` **después** del `commit()` — el ID se pierde.

---

## 2. 🔐 Seguridad

### ¿Cómo se protege la contraseña?

```php
// Guardar:
password_hash($pass, PASSWORD_DEFAULT)  // → hash bcrypt de 60 caracteres

// Verificar:
password_verify($pass, $hash)           // → true/false
```

> **Nunca** se guarda la contraseña en texto plano.

### ¿Qué es `session_regenerate_id()`?

Previene **session fixation**: si un atacante obtiene el ID de sesión de la víctima antes del login, regenerar el ID después del login invalida ese ID robado.

```php
// Después de autenticar:
session_regenerate_id(true); // true = eliminar sesión vieja
```

### ¿Cómo funciona el RBAC?

| Nivel | Función | Qué hace |
|-------|---------|----------|
| 1 | `checkModuleAuth($module)` | Verifica que el usuario exista, esté activo y tenga acceso al módulo |
| 2 | `checkPermisoOrFail($permiso)` | Verifica un permiso específico (47 códigos). Si no lo tiene → 403 |
| 3 | `dashboardCheckPermiso($permiso)` | Versión suave para vistas, solo oculta elementos |

```php
// Flujo interno de checkPermisoOrFail('ver_plantas'):
Auth::isAdmin() ?: Auth::hasPermiso('ver_plantas') ?: jsonResponse(error, 403);
//                     ↑                         ↑
//           rol_id === 1?         in_array('ver_plantas', $_SESSION['user_permisos'])?
```

### Protecciones adicionales

| Amenaza | Protección | Ubicación |
|---------|-----------|-----------|
| SQL Injection | Prepared statements (`:param`) | Todos los modelos |
| XSS | `htmlspecialchars()` PHP + `escapeHtml()` JS | Todas las vistas |
| CSRF | `Csrf::generate()` + `Csrf::validate()` | Formularios no-AJAX |
| Session Fixation | `session_regenerate_id()` | LoginController |
| Fuerza Bruta | reCAPTCHA v2 | LoginController |

---

## 3. 🗄️ Base de Datos

### INNER JOIN vs LEFT JOIN

```sql
-- INNER JOIN: Solo registros que existen en AMBAS tablas
SELECT * FROM plantas p
INNER JOIN especie e ON p.id_especie = e.id
-- Si una especie fue eliminada, la planta NO aparece

-- LEFT JOIN: TODOS los registros de la izquierda
SELECT * FROM plantas p
LEFT JOIN especie e ON p.id_especie = e.id
-- Si una especie fue eliminada, la planta SÍ aparece (especie = NULL)
```

> 💡 En el proyecto se usa **LEFT JOIN** porque las especies pueden desactivarse (soft delete) pero las plantas deben seguir apareciendo.

### ¿Qué es y para qué sirve el Soft Delete?

| Operación | SQL |
|-----------|-----|
| Eliminar | `UPDATE tabla SET activo = 0 WHERE id = :id` |
| Listar | `SELECT ... WHERE activo = 1` |
| Restaurar | `UPDATE tabla SET activo = 1 WHERE id = :id` |
| Verificar | `SELECT id FROM tabla WHERE id = :id AND activo = 0` |

**11 modelos** lo usan: Plantas, Lotes, Especies, Insumos, Herramientas, Trabajadores, Clientes, Proveedores, Ubicaciones, Unidad de Medida, Tareas.

**Ventajas:**
- Se conserva el historial (ventas, compras, trazabilidad)
- Se puede restaurar fácilmente
- Las consultas normales filtran por `WHERE activo = 1`

### ¿Qué son las FKs reales en `compra_detalle`?

**Antes:** `compra_detalle` tenía columnas con nombres relacionados pero sin constraint.

**Después:**
```sql
FOREIGN KEY (compra_id) REFERENCES compra(id) ON DELETE CASCADE
FOREIGN KEY (insumo_id) REFERENCES insumo(id)
```

> 💡 Garantiza **integridad referencial** a nivel de BD: no puedes tener un detalle que referencie una compra que no existe.

---

## 4. ❓ Preguntas Técnicas Frecuentes

| Pregunta | Respuesta |
|----------|-----------|
| ¿Qué hace el DashboardController? | 667 líneas. **Dos roles:** (1) Muestra 16 KPIs + 2 gráficos + feed de actividad + alertas de stock. (2) Router para 22+ vistas de módulos usando `dashboardCheckPermiso()`. |
| ¿Cómo funciona la recuperación de contraseña? | ① Usuario ingresa email → `createToken()` genera token + expiración 1h. ② Mailer envía link. ③ `validateToken()` verifica token, expiración y `usado`. ④ Si válido, formulario nueva pass. |
| ¿Qué tipo de JOIN se usa más? | LEFT JOIN, porque muchas tablas tienen soft delete y necesitamos mostrar registros aunque su relación esté desactivada. |
| ¿Qué hace `AuditLog::record()`? | Inserta en `auditoria_logs`: `usuario_id`, `accion`, `descripcion`, `tabla`, `registro_id`, `ip_address`, `user_agent`, `created_at`. |
| ¿Diferencia entre `fetch()` y `fetchAll()`? | `fetch()` = 1 fila, `fetchAll()` = todas las filas. Ambos con `PDO::FETCH_ASSOC` para arrays asociativos. |

---

## 5. 🎤 Explicaciones de 1 Minuto

### "Explique la arquitectura del sistema"

> *"SYSINECOLARA usa MVC nativo en PHP 8.2 sin frameworks. El FrontController recibe todas las peticiones a través de un .htaccess, parsea la URL para determinar qué controlador ejecutar, y cada controlador se apoya en modelos que extienden PDO para acceder a dos bases de datos MySQL: una operativa con 23 tablas y otra de seguridad con 8 tablas. Las vistas usan Bootstrap 5, jQuery y DataTables con carga AJAX. La seguridad incluye reCAPTCHA, password_hash con bcrypt, prepared statements, RBAC con 47 permisos y auditoría en toda operación crítica."*

### "¿Cuál fue el mayor desafío técnico?"

> *"El mayor desafío fue diseñar el FrontController para que funcionara tanto en Windows como Linux, porque Linux es case-sensitive y los nombres de archivo tenían que coincidir exactamente con los segmentos de URL procesados por ucfirst(sanitize()). También hubo que manejar la doble base de datos: conectar a la BD correcta según el modelo, y hacer transacciones atómicas en módulos como compras y ventas donde una operación afecta múltiples tablas. Por ejemplo, una compra inserta en 4 tablas: compra, compra_detalle, actualiza stock y crea cuenta por pagar."*

### "¿Qué harían diferente si empezaran de nuevo?"

> *"Usaríamos namespaces con PSR-4 y autoloading de Composer desde el inicio, para evitar los require_once manuales y tener un estándar de carga. También pondríamos type hints en todas las funciones y declararíamos strict_types=1 para evitar errores silenciosos. Y probablemente implementaríamos CSRF completo desde el principio en lugar de dejarlo para una fase posterior."*

---

## 6. 📋 Tabla de Conceptos Clave

| Concepto | Explicación corta |
|----------|------------------|
| **MVC** | Modelo (datos) - Vista (interfaz) - Controlador (lógica) |
| **FrontController** | Punto único de entrada que enruta todas las peticiones |
| **PDO** | PHP Data Objects — acceso seguro a BD con prepared statements |
| **ORM** | Mapeo Objeto-Relacional (no usado — SQL directo) |
| **Soft Delete** | Borrado lógico marcando `activo=0` en vez de DELETE |
| **RBAC** | Control de acceso basado en roles (47 permisos) |
| **reCAPTCHA** | Servicio de Google que detecta bots |
| **Session Fixation** | Ataque donde se fuerza un ID de sesión conocido |
| **XSS** | Cross-Site Scripting — inyección de scripts en el navegador |
| **SQL Injection** | Inyección de SQL malicioso en consultas |
| **CSRF** | Cross-Site Request Forgery — peticiones falsas de otros sitios |
| **Transacción** | Varias operaciones que se ejecutan como una sola unidad atómica |
| **FK** | Foreign Key — clave foránea que integra dos tablas |
| **lastInsertId** | Último ID generado por AUTO_INCREMENT (⚠️ antes de commit) |
| **DataTables** | Plugin jQuery para tablas interactivas con AJAX |
| **Composer** | Gestor de dependencias de PHP (autoload PSR-4) |
| **SweetAlert2** | Librería JS para modales bonitos |
| **Chart.js** | Librería JS para gráficos (doughnut, bar) |
| **Polling** | Consulta periódica al servidor (c/5s para notificaciones) |
| **Resend** | API de envío de correos (alternativa a SMTP para Render) |
| **DSN** | Data Source Name: string de conexión PDO |
| **PSR-4** | Estándar de autoloading: namespace → directorio |
