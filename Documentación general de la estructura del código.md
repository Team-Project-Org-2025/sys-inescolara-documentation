# 🌿 SYSINECOLARA — Centro de Estudio

> Sistema de gestión integral para el Vivero Institucional INESCOLARA (Lara, Venezuela).
> PHP 8.2 nativo · MVC · 2 bases de datos · 34 módulos

---

## 🧭 Navegación Rápida

| Carpeta | Contenido |
|---------|-----------|
| 📁 `00-Aprender/` | Tutoriales + material de estudio |
| 📁 `01-Estructura/` | Arquitectura del sistema y base de datos |
| 📁 `02-Implementacion/` | Código en detalle (controladores, modelos, vistas) |
| 📁 `03-Desarrollo/` | Gestión del proyecto (módulos, plan, despliegue) |

---

## 🗺️ Ruta de Estudio Recomendada

```
1. Mapa del Sistema ──→ 2. Diagramas de Flujo ──→ 3. Tutoriales (00-Aprender)
   (vista general)       (visualiza procesos)      (PHP → OOP → SQL → Frontend → Seguridad)
                                                         │
                                                         ↓
4. Estructura (01-Estructura) ──→ 5. Implementación ──→ 6. Código Anotado
   (Arquitectura + BD)            (Ctrl/Modelos/Vistas)  (ejemplos reales)
                                                         │
                                                         ↓
7. Cheat Sheets ──→ 8. Guía de Estudio ──→ 9. Checklist Defensa
   (referencia)       (preguntas examen)     (último repaso)
```

---

## 📚 Material de Estudio — 23 Documentos

### 🖼️ Visual — Para entender la arquitectura de un vistazo

| # | Archivo | Contenido |
|---|---------|-----------|
| 1 | [`Mapa del Sistema`](00-Aprender/Mapa del Sistema.md) | 5 diagramas Mermaid: arquitectura, módulos, BD, seguridad, flujo AJAX |
| 2 | [`Diagramas de Flujo`](00-Aprender/Diagramas de Flujo.md) | 11 diagramas: MVC, login, transacciones, permisos, DataTables, sesión |

### 🎓 Tutoriales — Aprende programación con código real

| # | Archivo | Aprenderás | Nivel |
|---|---------|-----------|-------|
| 3 | [`Aprende Programación con SYSINECOLARA`](00-Aprender/Aprende Programación con SYSINECOLARA.md) | Roadmap completo, qué aprender | ★☆☆ |
| 4 | [`Conceptos Básicos de PHP`](00-Aprender/Conceptos Básicos de PHP.md) | Variables, funciones, arrays, control flow | ★☆☆ |
| 5 | [`Programación Orientada a Objetos en PHP`](00-Aprender/Programación Orientada a Objetos en PHP.md) | Clases, herencia, interfaces, PDO | ★★☆ |
| 6 | [`Base de Datos y SQL`](00-Aprender/Base de Datos y SQL.md) | SELECT, JOINs, transacciones, soft delete | ★★☆ |
| 7 | [`Frontend HTML CSS JS AJAX`](00-Aprender/Frontend HTML CSS JS AJAX.md) | Bootstrap, DataTables, jQuery, AJAX, Chart.js | ★★☆ |
| 8 | [`Seguridad Web`](00-Aprender/Seguridad Web.md) | Autenticación, reCAPTCHA, permisos, sesiones | ★★☆ |
| 9 | [`Dashboard en Detalle`](00-Aprender/Dashboard en Detalle.md) | KPIs, Chart.js, router de vistas, permisos | ★★☆ |

### 🏗️ Estructura — Cómo está construido el sistema

| # | Archivo | Descripción |
|---|---------|-------------|
| 10 | [`Arquitectura del Sistema`](01-Estructura/Arquitectura del Sistema.md) | MVC sin frameworks, FrontController, dual DB, file tree |
| 11 | [`Base de Datos`](01-Estructura/Base de Datos.md) | Esquema completo de ambas BD, tablas, relaciones, FKs |

### ⚙️ Implementación — El código en detalle

| # | Archivo | Descripción |
|---|---------|-------------|
| 12 | [`FrontController y Routing`](02-Implementacion/FrontController y Routing.md) | parseUrl, loadController, sanitize, 30+ rutas |
| 13 | [`Controladores`](02-Implementacion/Controladores.md) | Todos los controladores, helpers, permisos (1324 líneas) |
| 14 | [`Modelos`](02-Implementacion/Modelos.md) | 33 modelos, CRUD, interfaces, transacciones |
| 15 | [`Vistas y JavaScript`](02-Implementacion/Vistas y JavaScript.md) | Dashboard, DataTables, validación, 28 JS files |

### 🚀 Desarrollo — Gestión del proyecto

| # | Archivo | Descripción |
|---|---------|-------------|
| 16 | [`Módulos del Sistema`](03-Desarrollo/Módulos del Sistema.md) | 34 módulos organizados en 8 áreas |
| 17 | [`Plan de Mejoras`](03-Desarrollo/Plan de Mejoras.md) | Roadmap, bugs conocidos, prioridades |
| 18 | [`Despliegue`](03-Desarrollo/Despliegue.md) | Instalación local, Render, variables de entorno, Resend |

### 📝 Preparación para la Defensa

| # | Archivo | Contenido |
|---|---------|-----------|
| 19 | [`Cheat Sheets`](00-Aprender/Cheat Sheets.md) | 35 rutas, 47 permisos, helpers, interfaces, tablas BD |
| 20 | [`Guía de Estudio`](00-Aprender/Guía de Estudio.md) | Preguntas y respuestas clave, explicaciones de 1 minuto |
| 21 | [`Código Anotado`](00-Aprender/Código Anotado.md) | 9 fragmentos reales explicados línea por línea (555 líneas) |
| 22 | [`Glosario Técnico`](00-Aprender/Glosario Técnico.md) | 80+ términos técnicos definidos de forma simple |
| 23 | [`Solución de Problemas`](00-Aprender/Solución de Problemas.md) | 12 problemas comunes con diagnóstico y solución |
| 24 | [`Checklist de Defensa`](00-Aprender/Checklist de Defensa.md) | Guía rápida de último minuto |

---

## 📋 Resumen del Proyecto

> **SYSINECOLARA** es un sistema de gestión integral para el **Vivero Institucional INESCOLARA** ubicado en Lara, Venezuela. Aplicación web **PHP 8.2 nativo** (sin frameworks) con arquitectura **MVC** y dos bases de datos independientes.

### Stack Tecnológico

| Componente | Tecnología |
|------------|-----------|
| 🔙 Backend | PHP 8.2 (PDO), Apache mod_rewrite |
| 🎨 Frontend | Bootstrap 5, jQuery 3, DataTables 1.13, SweetAlert2, Font Awesome 6 |
| 🗄️ Base de Datos | MySQL 8.0 / MariaDB (2 bases separadas) |
| 🔐 Seguridad | Google reCAPTCHA v2, `password_hash()`, sesiones PHP |
| 👤 Autenticación | RBAC con 47 permisos granulares |
| 📦 Librerías | Dompdf (PDF), PHPMailer (correo) |
| 🛠️ Dev | Composer (PSR-4), Docker |

### Arquitectura General

```text
Usuario → Navegador → Apache → index.php → FrontController
                                                ↓
                                        {Modulo}Controller.php
                                                ↓
                                          Función Global
                                                ↓
                                          Modelo (Database)
                                                ↓
                                          MySQL (dual DB)
```

### Bases de Datos

| Base | Propósito |
|------|-----------|
| `sysinescolara` | Datos operativos del vivero (23 tablas) |
| `SysInescolara-Seguridad` | Autenticación, roles, permisos, auditoría (8 tablas) |

> 💡 **Decisión de diseño:** Separar datos operativos de seguridad permite backups independientes, escalabilidad y mejor aislamiento de responsabilidades.

### Módulos del Sistema (17 principales)

| Módulo | Función Principal |
|--------|------------------|
| 🌱 **Plantas** | CRUD catálogo de plantas con imágenes |
| 📦 **Lotes** | Gestión de lotes de producción por planta |
| 🏷️ **Especies** | Catálogo botánico de especies |
| 📎 **Insumos** | Inventario de insumos con control de stock |
| 🔧 **Herramientas** | Gestión de herramientas con ciclo de vida |
| 👷 **Trabajadores** | Personal del vivero |
| ✅ **Tareas** | Asignación de tareas con consumos |
| 🤝 **Clientes** | Catálogo de clientes |
| 🚚 **Proveedores** | Catálogo de proveedores |
| 🛒 **Compras** | Gestión de compras + cuentas por pagar |
| 💵 **Ventas** | POS, ventas contado/crédito, cuentas por cobrar |
| 📍 **Ubicaciones** | Espacios físicos del vivero |
| 💰 **Precios** | Cálculo de precios por lote |
| 📋 **Auditoría** | Bitácora de todas las operaciones |
| 📊 **Reportes** | Dashboard con KPIs y reportes dinámicos |
| 💾 **Backups** | Respaldos de base de datos |
| 🔔 **Notificaciones** | Sistema de notificaciones por polling |

---

## 🐛 Bugs Conocidos (Julio 2026)

<details>
<summary><strong>🔴 Password Recovery</strong> — Link expirado en Render</summary>

| Campo | Detalle |
|-------|---------|
| **Síntoma** | El correo se envía, pero al hacer clic aparece "Link expirado" |
| **Causa** | `validateToken()` comparaba `expira_en > NOW()` (hora MySQL). Si MySQL y PHP tienen desfase horario en Render, el token parece expirado |
| **Fix** | `PasswordReset.php` ahora usa hora de PHP (`:now`) en vez de `NOW()` de MySQL |
| **Diagnóstico** | `debugToken()` logea `created_at`, `expiracion`, hora actual, hora PHP |
| **Estado** | ⏳ Pendiente de prueba en Render |
</details>

<details>
<summary><strong>🔴 Tabla Usuarios Vacía</strong> — JOIN hardcodeado en Render</summary>

| Campo | Detalle |
|-------|---------|
| **Síntoma** | Listado de usuarios vacío en producción |
| **Causa** | `Usuario.php` hace JOIN a `sysinescolara.trabajadores` con nombre de BD hardcodeado |
| **Fix** | Cambiado a `getenv('DB_NAME')` pero **revertido** por decisión del desarrollador |
| **Estado** | 🔶 Revertido — rama `fix/revert-dbname-trycatch` |
</details>

<details>
<summary><strong>🔴 DataTables sin Datos</strong> — Render</summary>

| Campo | Detalle |
|-------|---------|
| **Síntoma** | Tablas como `plantasTable` no cargan datos |
| **Causa probable** | Schema mismatch entre BD local y Render, o consultas SQL que retornan NULL no manejados en JS |
| **Estado** | 🔶 Sin resolver |
</details>

---

## 📧 Mailer / SMTP para Render

| Concepto | Detalle |
|----------|---------|
| ⚠️ **Problema** | Render bloquea SMTP tradicional (puerto 587) |
| ✅ **Solución** | Usar **Resend API** como relay |
| 🔑 **Config `.env`** | `SMTP_USER=resend` + `SMTP_PASS=re_...` |
| 📬 **From** | `sysinescolara@nokx1z.dev` (dominio verificado en Resend) |
| ⚙️ **Mailer** | Timeout 15s, Timelimit eliminado, instancia se resetea si falla |

```ini
SMTP_USER=resend
SMTP_PASS=re_dg8G7ZZF_KTK4ep1EpfErSnKxmgdXdwR4
SMTP_FROM=sysinescolara@nokx1z.dev
SMTP_FROM_NAME=SYSINECOLARA
```

> 💡 No se necesita `SMTP_HOST`, `SMTP_PORT` ni `SMTP_ENCRYPTION` — PHPMailer lo detecta automáticamente.

---

## 🌿 Ramas en Git

| Rama | Propósito |
|------|-----------|
| `main` | 🚀 Producción — desplegada en Render |
| `develop` | 🔀 Integración de cambios — alineada con `main` |
| `fix/revert-dbname-trycatch` | ⏪ Reversión de 3 cambios (DB_NAME dinámico, try/catch, timezone sync) |
| `fix/mailer-smtp-error` | ✅ Mailer fixes — ya mergeado a `main` y `develop` |

> 🔗 Remote: `https://github.com/Team-Project-Org-2025/sys-inescolara.git`

---

## 📦 Novedades — Versión 2.0 (Junio 2026)

### ✅ Completado

| Fase | Descripción |
|------|-------------|
| 1.1 | Validation Helper (servidor) |
| 1.2 | JS Validation Helper (cliente) |
| 1.3 | `controller_helpers.php` refactorizado |
| 1.4 | Transacciones en Tasks y Tools |
| 2 | Soft Deletes en 11 modelos |
| 🔧 | Fixes Linux: 3 archivos renombrados para case-sensitive |
| 🗄️ | BD: 5 tablas redundantes eliminadas, FKs reales en `compra_detalle` |
| 📧 | Mailer: timeout 15s, reset instance, Timelimit removal |
| 🔐 | Password Reset: token usa hora PHP en vez de MySQL `NOW()` |

### ❌ Pendiente

| Módulo | Prioridad |
|--------|-----------|
| Ventas/POS (completar integración) | Alta |
| Compras (pagos completos) | Alta |
| Exchange Rate / Tasa BCV | Media |
| Auditoría + DeletableInterface (Fase 6) | Media |
| Password Recovery funcional en Render | 🔴 Crítica |
| Cross-database JOIN en Usuario | 🔴 Crítica |
| DataTables en Render | 🔴 Crítica |

---

## 🔗 Enlaces Rápidos

| Recurso | Ubicación |
|---------|-----------|
| 📁 Código fuente | `C:\xampp\htdocs\sys-inescolara` |
| 📄 SPEC.md | Raíz del proyecto (estado actual detallado) |
| 👤 Admin local | `admin@inecolara.gob.ve` / `Admin123!` |
| ☁️ Admin Render | Mismo usuario, URL de producción |
| 🗄️ Esquema BD | `sysinescolara_definitiva.sql` |
