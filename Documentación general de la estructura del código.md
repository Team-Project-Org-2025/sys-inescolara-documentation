# SYSINECOLARA - Documentación General del Sistema

## 🎓 Guías de Aprendizaje (para aprender a programar)

| Documento | Aprenderás | Nivel |
|-----------|-----------|-------|
| [[Aprende Programación con SYSINECOLARA]] | Roadmap completo, qué aprender y por dónde empezar | ★☆☆ |
| [[Conceptos Básicos de PHP]] | Variables, funciones, arrays, control flow con código real | ★☆☆ |
| [[Programación Orientada a Objetos en PHP]] | Clases, herencia, interfaces, PDO, namespaces | ★★☆ |
| [[Base de Datos y SQL]] | SELECT, JOINs, transacciones, soft delete | ★★☆ |
| [[Frontend HTML CSS JS AJAX]] | Bootstrap, DataTables, jQuery, AJAX, Chart.js | ★★☆ |
| [[Seguridad Web]] | Autenticación, reCAPTCHA, permisos, sesiones | ★★☆ |
| [[Dashboard en Detalle]] | KPIs, Chart.js, router de vistas, permisos en tiempo real | ★★☆ |

## Índice de Documentos Técnicos

| Documento | Descripción |
|-----------|-------------|
| [[Arquitectura del Sistema]] | Arquitectura MVC, FrontController, dual DB |
| [[Base de Datos]] | Esquema completo de BD, tablas, relaciones |
| [[FrontController y Routing]] | Sistema de enrutamiento y carga de controladores |
| [[Módulos del Sistema]] | Cada módulo: controlador, modelo, vista, JS |
| [[Modelos]] | Todos los modelos, CRUD, transacciones |
| [[Controladores]] | Helpers, permisos, funciones globales |
| [[Vistas y JavaScript]] | Dashboard, DataTables, validación cliente |
| [[Plan de Mejoras]] | Roadmap de fases 1-6 completado/pendiente |
| [[Despliegue]] | Instalación local, Render, variables de entorno |

---

## Resumen del Proyecto

**SYSINECOLARA** es un sistema de gestión integral para el **Vivero Institucional INESCOLARA** ubicado en Lara, Venezuela. Es una aplicación web construida con **PHP 8.2 nativo** (sin frameworks) que implementa una arquitectura **MVC** con dos bases de datos independientes.

### Stack Tecnológico

| Componente | Tecnología |
|------------|------------|
| Backend | PHP 8.2 (PDO), Apache mod_rewrite |
| Frontend | Bootstrap 5, jQuery 3, DataTables 1.13, SweetAlert2, Font Awesome 6 |
| Base de Datos | MySQL 8.0/MariaDB (2 bases separadas) |
| Seguridad | Google reCAPTCHA v2, password_hash(), sesiones PHP |
| Autenticación | Sistema de roles y permisos granulares |
| Librerías | Dompdf (PDF), PHPMailer (envío de correos) |
| Dev | Composer (PSR-4 autoload), Docker (opcional) |

### Arquitectura General

```
Usuario → Navegador → Apache → index.php → FrontController
                                                    ↓
                                            {Modulo}Controller.php
                                                    ↓
                                              Función Global
                                                    ↓
                                              Modelo (extends PDO)
                                                    ↓
                                              MySQL (dual DB)
```

### Bases de Datos

1. **`sysinescolara`** - Datos operativos del vivero (plantas, lotes, insumos, compras, ventas, etc.)
2. **`SysInescolara-Seguridad`** - Autenticación y logs (usuarios, roles, permisos, auditoría)

> **Decisión de diseño:** Separar datos operativos de seguridad permite backups independientes, escalabilidad y mejor aislamiento de responsabilidades.

### ¿Qué hace el sistema?

| Módulo | Función Principal |
|--------|-------------------|
| **Plantas (Plants)** | CRUD catálogo de plantas con imágenes |
| **Lotes (Batches)** | Gestión de lotes de producción por planta |
| **Especies (Species)** | Catálogo botánico de especies |
| **Insumos (Supplies)** | Inventario de insumos con control de stock |
| **Herramientas (Tools)** | Gestión de herramientas con ciclo de vida |
| **Trabajadores (Employees)** | Personal del vivero |
| **Tareas (Tasks)** | Asignación de tareas con consumos e insumos |
| **Clientes (Clients)** | Catálogo de clientes |
| **Proveedores (Suppliers)** | Catálogo de proveedores |
| **Compras (Purchases)** | Gestión de compras + cuentas por pagar |
| **Ventas (Sales)** | POS, ventas contado/crédito, cuentas por cobrar |
| **Ubicaciones (Locations)** | Espacios físicos del vivero |
| **Precios (Prices)** | Cálculo de precios por lote |
| **Auditoría (AuditLog)** | Bitácora de todas las operaciones |
| **Reportes (Reports)** | Dashboard con KPIs y reportes dinámicos |
| **Backups** | Respaldos de la base de datos |
| **Notificaciones** | Sistema de notificaciones por polling |

---

## Novedades de la Versión 2.0 (Junio 2026)

### ✅ Completado
- **Fase 1.1** Validation Helper (servidor)
- **Fase 1.2** JS Validation Helper (cliente)
- **Fase 1.3** controller_helpers.php refactorizado
- **Fase 1.4** Transacciones en Tasks y Tools
- **Fase 2** Soft Deletes en 11 modelos
- **Fixes Linux** Renombrados 3 archivos para compatibilidad case-sensitive
- **BD** Eliminadas 5 tablas redundantes, FKs reales en `compra_detalle`

### ❌ Pendiente
- **Fase 3** Módulo Ventas/POS (completar integración)
- **Fase 4** Módulo Compras (pagos completos)
- **Fase 5** Exchange Rate / Tasa BCV
- **Fase 6** Mejoras transversales (auditoría, DeletableInterface)

> **Para la defensa:** Lo más importante es explicar por qué se tomaron estas decisiones de diseño, cómo funciona el FrontController, el patrón CRUD estandarizado, y la justificación de la arquitectura MVC sin frameworks.

---

## Enlaces Rápidos

- **Código fuente:** `C:\xampp\htdocs\sys-inescolara`
- **Admin local:** `admin@inecolara.gob.ve` / `Admin123!`
- **SPEC.md** (raíz del proyecto)
- **Esquema BD:** `sysinescolara_definitiva.sql`
