# Despliegue

> 🎓 **Lo que aprenderás aquí:** Cómo llevar una aplicación web del código a Internet. Variables de entorno, diferencias entre Windows y Linux (case-sensitive), .htaccess, mysqldump, y despliegue en Render.com. Habilidades prácticas de DevOps.

## Arquitectura de Despliegue

```
[Usuario] → [Internet] → [Render (Web Service)] → [Render (PostgreSQL/MySQL)]
```

**Servidor:** Render.com (Web Service + Base de Datos)
**Entorno:** Linux (Debian/Ubuntu-based), Apache/Nginx
**PHP:** 8.x
**BD:** PostgreSQL (Render) / MySQL (local)

---

## Requisitos del Sistema

### Servidor Web
- PHP 8.0+
- Apache con `mod_rewrite` habilitado
- MySQL 8.0+ o MariaDB 10+
- Extensiones PHP: PDO, PDO_MySQL, mbstring, json, session, fileinfo

### Local (Desarrollo)
- XAMPP 8.x (Apache + PHP + MySQL)
- Git
- Navegador moderno (Chrome, Firefox, Edge)

---

## Estructura de Archivos para Despliegue

```
/
├── .htaccess              # Reglas de reescritura
├── index.php              # FrontController
├── app/                   # Código fuente
│   ├── config/
│   │   └── config.php     # Configuración (BD, URLs, app)
│   ├── controllers/       # 30+ controladores
│   ├── models/            # 33 modelos
│   ├── views/             # Vistas
│   │   ├── dashboard/     # Vistas del panel
│   │   ├── public/        # Páginas públicas
│   │   ├── partials/      # Sidebar, header, modales comunes
│   │   └── common/        # Links CSS/JS
│   └── config/
│       └── Database.php   # Conexión PDO Singleton
├── public/
│   └── assets/
│       ├── css/           # Estilos
│       ├── js/
│       │   └── dashboard/ # 28+ módulos JS
│       └── uploads/       # Archivos subidos
├── vendor/                # Librerías (PHPMailer, etc.)
├── sysinescolara_definitiva.sql  # Esquema completo BD
├── SPEC.md                # Especificación del proyecto
└── README.md              # Documentación básica
```

---

## Pasos de Despliegue

### 1. Preparar Archivos

```bash
# Clonar repositorio
git clone git@github.com:usuario/sys-inescolara.git
cd sys-inescolara

# Configurar .env (crear desde .env.example si existe)
# Configurar credenciales de BD y APP_URL
```

### 2. Configurar Base de Datos

**Opción A — BD desde cero:**
```sql
-- Ejecutar el esquema completo
source sysinescolara_definitiva.sql
```

**Opción B — Migrar BD existente:**
```sql
-- 1. Backup de BD actual
-- 2. Aplicar cambios estructurales manualmente:
--    - Agregar FKs a compra_detalle
--    - Agregar columna fecha_recepcion a compra
--    - Agregar columna activo a recoleccion_semillas
-- 3. Eliminar tablas obsoletas: asistencia, movimiento_insumo,
--    movimiento_insumo_detalle, planta_precio_vigente, sesiones_activas
```

### 3. Configurar `.htaccess`

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteBase /
    
    # Redirigir todo a index.php (FrontController)
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)$ index.php?url=$1 [QSA,L]
</IfModule>
```

### 4. Configurar `app/config/config.php`

```php
define('DB_HOST', getenv('DB_HOST') ?: 'localhost');
define('DB_NAME', getenv('DB_NAME') ?: 'sysinescolara');
define('DB_USER', getenv('DB_USER') ?: 'root');
define('DB_PASS', getenv('DB_PASS') ?: '');
define('DB_CHARSET', 'utf8mb4');

define('BASE_URL', getenv('APP_URL') ?: 'http://localhost/sys-inescolara/');
define('APP_NAME', 'SYSINECOLARA');
define('APP_ENV', getenv('APP_ENV') ?: 'production'); // development | production
```

### 5. Configurar SMTP (en `.env` o `config.php`)

Render **bloquea** SMTP tradicional (puerto 587). Se usa **Resend API** como relay.

```php
define('SMTP_USER', getenv('SMTP_USER') ?: '');
define('SMTP_PASS', getenv('SMTP_PASS') ?: '');
define('SMTP_FROM', getenv('SMTP_FROM') ?: '');
define('SMTP_FROM_NAME', 'SYSINECOLARA');
```

No se necesita `SMTP_HOST` ni `SMTP_PORT` — PHPMailer detecta `SMTP_USER=resend` y configura automáticamente relay hacia Resend (host `smtp.resend.com`, puerto 465 SSL).

Valores para `.env` en Render:
```
SMTP_USER=resend
SMTP_PASS=re_dg8G7ZZF_KTK4ep1EpfErSnKxmgdXdwR4
SMTP_FROM=sysinescolara@nokx1z.dev
SMTP_FROM_NAME=SYSINECOLARA
```

### 6. Permisos de Archivos (Linux)

```bash
chmod -R 755 .
chmod -R 775 public/assets/uploads
chmod 644 index.php .htaccess app/config/config.php
```

---

## Despliegue en Render.com

### Web Service

1. Crear nuevo **Web Service** en Render
2. Conectar repositorio de GitHub
3. Configurar:
   - **Runtime:** PHP
   - **Build Command:** `composer install --no-dev`
   - **Start Command:** No aplica (Apache auto)
   - **Root Directory:** `/`
4. Variables de entorno necesarias:
   ```
    APP_ENV=production
    APP_URL=https://sys-inescolara.onrender.com
    DB_HOST=<render-db-host>
    DB_NAME=sysinescolara
    DB_USER=<db-user>
    DB_PASS=<db-password>
    SMTP_USER=resend
    SMTP_PASS=re_dg8G7ZZF_KTK4ep1EpfErSnKxmgdXdwR4
    SMTP_FROM=sysinescolara@nokx1z.dev
    SMTP_FROM_NAME=SYSINECOLARA
    # NOTA: No se necesita SMTP_HOST/SMTP_PORT/SMTP_ENCRYPTION
   ```

### PostgreSQL (Render)

Si Render usa PostgreSQL en vez de MySQL:
- Migrar el esquema MySQL → PostgreSQL
- Cambiar driver PDO de `mysql` a `pgsql`
- Ajustar tipos de datos:
  - `TINYINT` → `BOOLEAN` o `SMALLINT`
  - `INT AUTO_INCREMENT` → `SERIAL`
  - `VARCHAR` → `TEXT` o `VARCHAR`
  - `DATETIME` → `TIMESTAMP`
  - `LONGTEXT` → `TEXT`

---

## Consideraciones para Linux (Render)

### Case-Sensitive en URLs

⚠️ **CRÍTICO:** Linux tiene sistema de archivos case-sensitive.

**Regla:** El FrontController resuelve `{url}` → `ucfirst(sanitize({url}))` → `{nombre}Controller.php`.

**Ejemplos:**
| URL | sanitize() | ucfirst() | Archivo buscado |
|-----|-----------|-----------|-----------------|
| `auditoria` | `auditoria` | `Auditoria` | `AuditlogController.php` |
| `unidades-medida` | `unidadesmedida` | `Unidadesmedida` | `UnitmeasuresController.php` |

**Reglas de `sanitize()`:**
- Elimina guiones (`-`) y caracteres especiales
- Concatena palabras
- `ucfirst()` pone mayúscula a la primera letra

**Validación:** Verificar que el nombre del archivo del controlador coincida exactamente con lo que `ucfirst(sanitize($url))` produce.

### Base URL en Producción

En Render, la `BASE_URL` debe apuntar a la URL del servicio:
```php
define('BASE_URL', 'https://sys-inescolara.onrender.com/');
```

### Headers AJAX

En producción, verificar que `X-Requested-With` se envía correctamente. Si hay problemas, considerar eliminar la dependencia de este header en `isAjaxRequest()`.

---

## Troubleshooting

### 404 en producción
- Verificar `.htaccess` y `mod_rewrite` habilitado
- Verificar nombre de archivo del controlador (case-sensitive)
- Verificar `BASE_URL` en `config.php`
- Revisar logs de Apache (`/var/log/apache2/error.log`)

### Error de conexión BD
- Verificar variables de entorno
- Verificar que el host de BD permita conexiones externas
- Probar conexión manual con `mysql -h <host> -u <user> -p`

### White screen (PHP error)
- Verificar `APP_ENV=development` temporalmente para ver errores
- Revisar logs de PHP (`/var/log/apache2/error.log` o `php_error_log`)
- Verificar extensiones PHP requeridas

### DataTable no carga
- Abrir consola del navegador (F12)
- Verificar que `X-Requested-With` se envía en la petición AJAX
- Verificar que el controlador existe y la URL es correcta
- Probar la URL AJAX directamente en el navegador
