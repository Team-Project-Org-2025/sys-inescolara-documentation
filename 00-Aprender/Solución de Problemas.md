# Solución de Problemas Comunes

> Errores que aparecen en el proyecto, por qué ocurren y cómo arreglarlos.

---

## 1. White Screen (Pantalla en Blanco)

**Síntoma:** La página carga pero no se ve nada.

**Causas posibles:**
| Causa | Cómo diagnosticar | Solución |
|-------|------------------|----------|
| Error PHP silencioso | Revisar logs de Apache (`error.log`) | Temporalmente poner `APP_ENV=development` y `APP_DEBUG=true` |
| require_once falla | El archivo no existe o ruta incorrecta | Verificar que el archivo de vista existe en `app/views/dashboard/` |
| Error en constructor de modelo | La conexión a BD falla en el constructor de `Database` | Verificar credenciales en `.env` |

**Diagnóstico rápido:**
```php
// Temporalmente en index.php, después de definir constantes:
ini_set('display_errors', 1);
error_reporting(E_ALL);
```

---

## 2. Error 404 en Módulos

**Síntoma:** Al navegar a `/plantas` o `/compras` aparece "Página no encontrada".

**Causas:**
```
✔ .htaccess existe y mod_rewrite está habilitado
✔ config.php define BASE_URL correctamente
✔ El archivo del controlador existe con el nombre exacto (case-sensitive)
✔ El controlador tiene una función index()
```

**Problema común en Linux (Render):**
```
URL: /unidades-medida
sanitize('unidades-medida') → 'unidadesmedida'
ucfirst('unidadesmedida') → 'Unidadesmedida'

El archivo debe llamarse EXACTAMENTE: UnitmeasuresController.php
```

**Verificar:**
```bash
# Windows: verificar que el nombre del archivo coincida
dir app\controllers\*Controller.php

# El nombre DEBE ser: UnidadesmedidaController.php
```

---

## 3. DataTable no Carga / Tabla Vacía

**Síntoma:** La tabla se ve pero sin datos, o muestra "Loading..." indefinidamente.

**Causas frecuentes:**

### a) Petición AJAX no llega al controlador
```
Abrir F12 → Network → Recargar
Buscar la petición a ?action=get_plants
Verificar:
  - Status 200? → El servidor respondió
  - Response JSON? → Tiene la estructura {success: true, plantas: [...]}
  - X-Requested-With header presente? → Sin este header, isAjaxRequest falla
```

### b) Error en console.log()
```
SyntaxError: JSON.parse: unexpected character
→ El servidor devolvió HTML en vez de JSON (probablemente error PHP)
→ Revisar Network → Response para ver el HTML
```

### c) response.success es false
```
→ El controlador devolvió un error
→ Buscar en console.log el mensaje de error
```

### d) La columna render espera datos que no existen
```
→ Los datos están en response.data.plantas pero el JS espera response.plantas
→ Verificar la propiedad dataSrc en la configuración de DataTable
```

### e) SQL retorna vacío (BD sin datos)
```sql
-- Probar la consulta directamente en MySQL:
SELECT p.*, e.nombre_comun
FROM plantas p
LEFT JOIN especie e ON p.id_especie = e.id
WHERE p.activo = 1;
```

---

## 4. Error de Conexión a Base de Datos

**Síntoma:** "Error de conexión a la base de datos"

**Verificar:**
```bash
# 1. ¿MySQL está corriendo?
net start MySQL80  # Windows
# o
systemctl status mysql  # Linux

# 2. ¿Las credenciales en .env son correctas?
DB_HOST=localhost
DB_NAME=sysinescolara
DB_USER=root
DB_PASSWORD=

# 3. Probar conexión manual:
mysql -u root -p
```

**En Render (Aiven MySQL):**
- Verificar variables de entorno en Dashboard de Render
- Añadir `DB_SSL=true` en Render
- Configurar `DB_CA_CERT` si es necesario
- Verificar que la IP de Render esté en allowlist de Aiven

---

## 5. Password Recovery — Link "Expirado"

**Síntoma:** El correo de recuperación se envía, pero al hacer clic en el link aparece "Link expirado".

**Causa (probable):** Desfase horario entre MySQL y PHP en Render.

**Diagnóstico:**
```php
// En PasswordReset.php, validateToken() ya incluye debugToken().
// Ver los logs de Render para mensajes como:
// "PasswordReset DEBUG: token encontrado pero NO pasó validación"
```

**Lo que se comparaba antes:**
```
createToken: expira_en = TIMESTAMPADD(HOUR, 1, NOW())  ← hora de MySQL
validateToken: WHERE expira_en > NOW()                  ← hora de MySQL
```
Si MySQL y PHP están en servidores distintos, `NOW()` de MySQL puede diferir de la hora real.

**Fix aplicado (rama `fix/mailer-smtp-error`):**
```php
// validateToken ahora recibe hora de PHP como parámetro
$stmt = $this->db()->prepare(
    "SELECT * FROM password_resets
     WHERE token = :token
       AND usado = 0
       AND expira_en > :now    ← :now = date('Y-m-d H:i:s') de PHP
     LIMIT 1"
);
```

**Si el problema persiste:**
- Revisar que `date_default_timezone_set('America/Caracas')` esté en `index.php`
- Verificar que el token en el link URL coincida con el de la BD (problema de URL encoding)
- Verificar que `usado = 0` — si es 1, el token ya fue usado

---

## 6. Usuarios no Aparecen en Render

**Síntoma:** La tabla de usuarios está vacía en producción.

**Causa:** `Usuario.php`:
```php
// Código problemático (hardcodeado):
LEFT JOIN sysinescolara.trabajadores t ON u.trabajador_id = t.id
```
Si en Render la BD no se llama `sysinescolara` (ej: `sysinescolara_xxxxx`), el JOIN falla.

**Posibles soluciones:**
```php
// Opción 1: Usar variable de entorno (revertido por preferencia)
LEFT JOIN `{$dbName}`.`trabajadores` t ON u.trabajador_id = t.id

// Opción 2: Siempre usar el mismo nombre de BD en local y producción
// → Configurar DB_NAME=sysinescolara en Render también

// Opción 3: Quitar el prefijo de BD y usar solo el nombre de tabla
LEFT JOIN trabajadores t ON u.trabajador_id = t.id
// (Requiere que ambas tablas estén en la misma BD)
```

---

## 7. Error "No tienes permiso"

**Síntoma:** Aparece el mensaje aunque el usuario debería tener acceso.

**Verificar:**
```
1. ¿El usuario es admin? (rol_id = 1) → tiene todos los permisos
2. ¿El usuario tiene el permiso asignado?
   - Ver en tabla rol_permisos si el permiso está vinculado al rol
   - Ver en tabla usuario_permisos si hay excepción individual
3. Revisar el código del permiso que se está verificando:
   checkPermisoOrFail('ver_plantas') → debe coincidir exactamente
```

**Solución temporal:** Asignar rol de admin al usuario en BD:
```sql
UPDATE SysInescolara-Seguridad.usuarios SET rol_id = 1 WHERE email = 'usuario@ejemplo.com';
```

---

## 8. Error 500 — Internal Server Error

**Síntoma:** Error HTTP 500 sin mensaje.

**Causas comunes:**
| Causa | Cómo detectarlo |
|-------|----------------|
| Error de sintaxis PHP | `php -l archivo.php` |
| Clase no encontrada | Verificar namespace y autoloading |
| Error PDO en consulta | Revisar `error_log` |
| Extensión PHP faltante | Verificar `php -m` (PDO, mysql, gd, mbstring) |
| Permisos de archivo (Linux) | `chmod -R 755 .` |

**Debug:**
```php
// Temporalmente al inicio de index.php
error_reporting(E_ALL);
ini_set('display_errors', 1);
ini_set('log_errors', 1);
```

---

## 9. Git Push Pide Contraseña

**Síntoma:** Cada `git push` pide usuario y contraseña.

**Causa:** El remote usa HTTPS, no SSH.

**Solución:**
```bash
# Ver remote actual:
git remote -v

# Si es HTTPS, necesitas un token de acceso personal de GitHub:
# GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens
# Usar el token como contraseña al hacer push.

# Opcional: cambiar a SSH
git remote set-url origin git@github.com:Team-Project-Org-2025/sys-inescolara.git
```

---

## 10. Error de Mailer / PHPMailer

**Síntoma:** "No se pudo enviar el correo" o timeout.

**Verificar:**
```
1. En local: Usar Mailtrap.io
   SMTP_HOST=smtp.mailtrap.io
   SMTP_PORT=2525
   SMTP_USER=tu-user
   SMTP_PASS=tu-pass

2. En Render: Usar Resend API
   SMTP_USER=resend
   SMTP_PASS=re_... (API key)
   NO poner SMTP_HOST/SMTP_PORT

3. Timeout: Mailer configurado con 15 segundos
   Si el servidor SMTP es lento, aumentar

4. Verificar que el dominio esté verificado en Resend
```

---

## 11. La Imagen de Planta no se Sube/Muestra

**Causa posible:** La ruta de la imagen es relativa y no se resuelve en producción.

**Verificar:**
```javascript
// En plantas.js, la URL de la imagen se construye así:
const url = data ? `${BASE_URL}${data}` : null;

// Asegurar que BASE_URL esté definida como variable global en la vista
```

**Error común:** La carpeta `public/assets/uploads` no tiene permisos de escritura.
```bash
chmod -R 775 public/assets/uploads  # Linux
```

---

## 12. js/ts-6720 — Error de Mermaid en VS Code

**Síntoma:** En VS Code, los archivos `.md` muestran errores en los bloques Mermaid.

**Causa:** El plugin de Markdown de VS Code no reconoce Mermaid por defecto.

**Solución:**
```
Instalar extensión: "Markdown Preview Mermaid Support"
O usar: Ctrl+Shift+V → Previsualizar Markdown
```

---

## Checklist Rápido de Diagnóstico

```
🟢 Apache funciona? → http://localhost (debe mostrar algo)
🟢 PHP funciona?    → php -v en terminal
🟢 MySQL funciona?  → mysql -u root -p
🟢 .env existe?     → check en raíz del proyecto
🟢 Composer OK?     → vendor/ existe
🟢 Sin errores PHP? → php -l index.php  (y todos los controladores)
🟢 Logs visibles?   → Revisar error.log de Apache
```
