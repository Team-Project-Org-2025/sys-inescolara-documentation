# Plan de Mejoras

> 🎓 **Lo que aprenderás aquí:** Cómo se prioriza la deuda técnica en un proyecto real, qué significa "refactorizar", por qué hay cosas que se dejan para después, y cómo planificar 6 fases de mejora. Esto es lo que diferencia un proyecto escolar de uno profesional.

## Resumen de Estado Actual

El sistema SYSINECOLARA está **funcionalmente completo** con 34 módulos operativos. Este documento detalla las mejoras pendientes organizadas por prioridad y fase.

---

## Pendientes Críticos (Alta Prioridad)

### 0. Bugs Conocidos en Producción (Render)
Ver también `Documentación general de la estructura del código.md` → Bugs Conocidos.

- **🐛 Password Recovery** — Link expirado en Render. Fix aplicado (PHP time), pendiente de probar.
- **🐛 Tabla Usuarios vacía** — JOIN hardcodeado a `sysinescolara.trabajadores`. Si la BD de Render tiene otro nombre, no funciona.
- **🐛 DataTables sin datos** — Probable schema mismatch entre BD local y Render.

### 1. SMTP / Password Recovery en Render
**Estado:** Parcialmente resuelto.
**Archivo:** `.env`, `app/models/PasswordReset.php`
**Impacto:** El correo de recuperación se envía, pero el link aparece como "expirado" inmediatamente.
**Qué se hizo:**
- Mailer configurado con Resend API (`SMTP_USER=resend` + API key). Render bloquea SMTP 587.
- `validateToken()` y `deleteExpiredTokens()` cambiados de MySQL `NOW()` a parámetro `:now` con hora de PHP.
- Se agregó `debugToken()` para diagnosticar.
**Pendiente:** Probar en Render y revisar logs. Ver rama `fix/mailer-smtp-error`.

### 2. Migrar BD Definitiva
**Archivos:** `sysinescolara_definitiva.sql`
**Impacto:** BD local tiene tablas obsoletas; BD en Render inexistente
**Pasos:**
1. Realizar backup de BD actual
2. Ejecutar `sysinescolara_definitiva.sql` contra la BD
3. Verificar integridad de datos existentes
4. Probar módulos afectados (Compras con FKs, Recolección con activo, etc.)

### 3. Push a GitHub
**Estado:** Resuelto.
**Solución:** Se cambió el remote a HTTPS:
```bash
git remote set-url origin https://github.com/Team-Project-Org-2025/sys-inescolara.git
```
**Nota:** Cada push requiere usuario/contraseña (token de acceso personal de GitHub).
**Ramas:** `main`, `develop`, `fix/revert-dbname-trycatch`, `fix/mailer-smtp-error`.

---

## Mejoras Técnicas (Prioridad Media)

### 4. Manejo de Nulos en JavaScript
**Problema:** DataTable muestra "null", "undefined", "0000-00-00", "0" en celdas vacías
**Solución:** Crear helper global `formatCell` o usar columnDefs `render`:
```javascript
function formatCell(value, defaultValue = '—') {
    if (value === null || value === undefined) return defaultValue;
    if (value === '0000-00-00' || value === '0000-00-00 00:00:00') return defaultValue;
    if (value === '0' || value === 0) return defaultValue;
    return value;
}

// Uso en DataTable:
{
    data: 'descripcion',
    render: (data) => formatCell(data, 'Sin descripción')
}
```

**Archivos afectados:** Todos los JS de DataTable (>20 archivos)

### 5. Normalizar Fechas Vacías
**Problema:** La BD retorna `0000-00-00` para fechas no establecidas
**Solución:** En modelos, retornar `null` en vez de fecha cero:
```php
// En cada modelo, al obtener datos:
if ($row['fecha'] === '0000-00-00' || $row['fecha'] === null) {
    $row['fecha'] = null;
}
```

**Alternativa global:** En el controlador base o helper:
```php
function normalizeRowDates(array $row, array $dateFields): array {
    foreach ($dateFields as $field) {
        if (isset($row[$field]) && ($row[$field] === '0000-00-00' || $row[$field] === '0000-00-00 00:00:00')) {
            $row[$field] = null;
        }
    }
    return $row;
}
```

### 6. Manejo Consistente de AJAX
**Problema:** Algunas vistas usan `$.get()` en vez de `$.ajax()`, lo que no envía `X-Requested-With`
**Riesgo:** `isAjaxRequest()` falla y el controlador trata la petición como HTML
**Solución:**
- Revisar todos los `$.get()` y convertirlos a `$.ajax()` con header
- O eliminar la dependencia de `X-Requested-With` en `handleError()` y `checkModuleAuth()`

### 7. Soft Delete Global
**Problema:** Algunos módulos eliminan físicamente registros; otros usan soft delete con campo `activo`
**Por estandarizar:**
- Tablas con soft delete: plantas, lotes, especies, insumos, herramientas
- Tablas sin soft delete: ventas, compras, cálculos de precio

**Propuesta:** Agregar campo `activo` (TINYINT DEFAULT 1) a todas las tablas principales para mantener historial.

### 8. Auditoría Faltante
**Problema:** La bitácora de auditoría solo registra CREATE, UPDATE, DELETE en ciertas tablas
**Propuesta:** Extender a todos los módulos CRUD y transaccionales

---

## Mejoras Funcionales (Prioridad Media)

### 9. Inventario con Aprobación
**Problema:** Los ajustes de inventario no requieren aprobación
**Propuesta:**
- Agregar estado `pendiente/aprobado/rechazado`
- Rol específico para aprobar ajustes
- Notificación al supervisor

### 10. POS Completo
**Problema:** El POS de ventas no imprime tickets físicos
**Propuesta:**
- Integrar impresora térmica (ESC/POS)
- Vista previa de ticket antes de imprimir
- Copia para el cliente + copia para el local

### 11. Dashboard Interactivo
**Propuesta:**
- KPIs clickeables que naveguen al módulo correspondiente
- Filtros de fecha en dashboard
- Exportar dashboard a PDF

### 12. Reportes Avanzados
**Propuesta:**
- Exportar a Excel (además de PDF)
- Reportes programados por email
- Gráficos comparativos (período vs período)

---

## Deuda Técnica (Prioridad Baja)

### 13. Namespaces y Autoloading
**Problema:** Las clases no usan namespaces; todo se carga con `require_once`
**Propuesta:** Migrar a PSR-4 con Composer, namespaces por carpeta (Models, Controllers, etc.)

### 14. Type Hinting y Strict Types
**Problema:** Las funciones no declaran tipos de parámetros ni retorno
**Propuesta:** Agregar `declare(strict_types=1);` y type hints gradualmente

### 15. Tests Automatizados
**Propuesta:** Implementar PHPUnit para modelos y controladores críticos

### 16. Frontend Moderno
**Propuesta:** Evaluar migrar de jQuery/DataTables a Vue/React o Alpine.js con Livewire
**Riesgo:** Alto esfuerzo de migración

---

## Resumen de Fases

| Fase | Prioridad | Esfuerzo | Dependencias |
|------|-----------|----------|--------------|
| 1. SMTP + BD Definitiva | Crítica | 2 horas | — |
| 2. Push GitHub | Crítica | 10 min | SSH key |
| 3. Nulos + AJAX | Alta | 4 horas | Fase 1 |
| 4. Soft Delete + Auditoría | Media | 8 horas | Fase 3 |
| 5. Funcionalidades nuevas | Media | 16 horas | Fase 4 |
| 6. Deuda técnica | Baja | 40 horas | Fase 5 |
