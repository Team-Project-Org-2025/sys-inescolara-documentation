# Aprende Programación Web con SYSINECOLARA

## ¿Qué vas a aprender?

Este vault de Obsidian NO es solo documentación de un sistema — es un **curso práctico de programación web** construido alrededor de un proyecto real: SYSINECOLARA, un sistema de gestión de vivero.

Cada archivo te enseña un área distinta de programación usando código real, no ejemplos inventados.

---

## Mapa de Aprendizaje

```
PRINCIPIANTE (nunca programaste)
   │
   ├── 1. PHP desde Cero
   │     ├── Variables, tipos de datos, strings
   │     ├── Arrays (indexados, asociativos, multidimensionales)
   │     ├── Condicionales (if, match, ternarios)
   │     ├── Bucles (foreach, while, for)
   │     └── Funciones (declaración, parámetros, retorno)
   │
   ├── 2. HTML y CSS Básico
   │     ├── Estructura de una página web
   │     ├── Formularios y sus elementos
   │     ├── Tablas y DataTables
   │     └── Bootstrap 5 (layout, cards, modales)
   │
   ├── 3. JavaScript Fundamentos
   │     ├── Variables y tipos
   │     ├── Eventos (click, submit, change)
   │     ├── jQuery (selectores, AJAX, manipulación DOM)
   │     └── Peticiones AJAX al servidor
   │
   └── 4. SQL y Bases de Datos
         ├── SELECT, INSERT, UPDATE, DELETE
         ├── JOINs (LEFT JOIN, INNER JOIN)
         ├── WHERE, ORDER BY, GROUP BY
         └── Llaves primarias y foráneas

INTERMEDIO (ya sabes lo básico)
   │
   ├── 5. Programación Orientada a Objetos
   │     ├── Clases y objetos
   │     ├── Herencia (extends)
   │     ├── Interfaces
   │     ├── Namespaces y autoloading
   │     └── PDO (PHP Data Objects)
   │
   ├── 6. Arquitectura MVC
   │     ├── ¿Qué es MVC y por qué usarlo?
   │     ├── FrontController (único punto de entrada)
   │     ├── Routing y sanitización de URLs
   │     ├── Separación de responsabilidades
   │     └── Funciones globales vs clases como controladores
   │
   ├── 7. Seguridad Web
   │     ├── Autenticación con password_hash/verify
   │     ├── reCAPTCHA contra bots
   │     ├── Sesiones PHP y session fixation
   │     ├── Control de acceso basado en roles (RBAC)
   │     └── Validación y sanitización de inputs
   │
   └── 8. JavaScript Avanzado
         ├── ES Modules (import/export)
         ├── DataTables (server-side processing)
         ├── SweetAlert2 (confirmaciones)
         ├── Chart.js (gráficos)
         └── Polling (notificaciones en tiempo real)

AVANZADO (quieres ser profesional)
   │
   ├── 9. Transacciones en Base de Datos
   │     ├── beginTransaction, commit, rollback
   │     ├── lastInsertId (y el bug de PDO)
   │     ├── Operaciones multi-tabla atómicas
   │     └── Manejo de stock bidireccional
   │
   ├── 10. Patrones de Diseño
   │      ├── Soft Delete (borrado lógico)
   │      ├── Singleton (conexión BD)
   │      ├── FrontController
   │      └── Repository (modelos)
   │
   ├── 11. APIs y AJAX
   │      ├── JSON Responses estandarizadas
   │      ├── Manejo de errores (try/catch, 500, 404)
   │      ├── CSRF y seguridad en peticiones
   │      └── Endpoints de autocompletado
   │
   └── 12. DevOps y Despliegue
         ├── Git (commits, branches, push)
         ├── Variables de entorno (.env)
         ├── Linux case-sensitive
         ├── mysqldump y backups
         └── Render.com deployment
```

---

## Relación Documento ↔ Habilidades

| Documento | Lo que aprenderás | Nivel |
|-----------|-------------------|-------|
| [[Conceptos Básicos de PHP]] | Variables, funciones, arrays, control flow con código REAL del proyecto | ★☆☆ |
| [[Programación Orientada a Objetos en PHP]] | Clases, herencia, interfaces, PDO, namespaces | ★★☆ |
| [[Base de Datos y SQL]] | SELECT, JOINs, transacciones, soft delete, FKs | ★★☆ |
| [[Frontend HTML CSS JS AJAX]] | Bootstrap, DataTables, jQuery, AJAX, Chart.js | ★★☆ |
| [[Seguridad Web]] | Autenticación, reCAPTCHA, permisos, sesiones | ★★☆ |
| [[Arquitectura del Sistema]] | MVC, FrontController, routing, diseño de software | ★★☆ |
| [[Dashboard en Detalle]] | Dashboard completo: 19 KPIs, 2 gráficos, 22 vistas, permisos en tiempo real | ★★☆ |
| [[Controladores]] | Funciones globales, transacciones, permisos | ★★★ |
| [[Modelos]] | CRUD, interfaces, SQL preparado | ★★☆ |
| [[FrontController y Routing]] | Enrutamiento, sanitización, resolución de nombres | ★★☆ |
| [[Vistas y JavaScript]] | HTML real, DataTables, polling, modales | ★★☆ |
| [[Base de Datos]] | Diseño de BD, relaciones, normalización | ★★☆ |
| [[Módulos del Sistema]] | 34 módulos, flujo de datos, lógica de negocio | ★★★ |
| [[Despliegue]] | Git, hosting, Linux, variables de entorno | ★★★ |
| [[Plan de Mejoras]] | Deuda técnica, priorización, mejora continua | ★★★ |

---

## Cómo usar este vault para aprender

### Si NUNCA has programado:
1. Empieza por **[[Conceptos Básicos de PHP]]** — te enseña PHP desde cero usando el código real del proyecto
2. Luego ve a **[[Frontend HTML CSS JS AJAX]]** — entiende cómo se ve lo que programas
3. Después **[[Base de Datos y SQL]]** — aprende a guardar datos
4. Finalmente **[[Arquitectura del Sistema]]** — entiende cómo todo se conecta

### Si ya sabes programar pero no PHP:
1. Lee **[[Conceptos Básicos de PHP]]** rápido (enfócate en las funciones globales)
2. Ve directo a **[[Programación Orientada a Objetos en PHP]]**
3. Estudia **[[Controladores]]** y **[[Modelos]]**
4. Revisa **[[Arquitectura del Sistema]]** para el panorama general

### Si eres estudiante de informática:
1. Arquitectura: **[[Arquitectura del Sistema]]**
2. Patrones: **[[Programación Orientada a Objetos en PHP]]** (interfaces, herencia)
3. BD: **[[Base de Datos]]** + **[[Base de Datos y SQL]]**
4. Seguridad: **[[Seguridad Web]]**
5. Frontend: **[[Frontend HTML CSS JS AJAX]]**

---

## Proyecto Real: SYSINECOLARA

Es un sistema que realmente funciona. 34 módulos, 33 modelos, 30+ controladores, 28 archivos JS, 2 bases de datos. Creado para el **Vivero Institucional INECOLARA** en Venezuela.

**Stack completo que aprenderás:**
- PHP 8.2 (sin frameworks — código puro)
- MySQL/MariaDB (2 bases separadas)
- Bootstrap 5 + jQuery + DataTables
- Chart.js, SweetAlert2, Font Awesome
- Dompdf (generación de PDF)
- Apache mod_rewrite
- Git

---

## Leyenda

| Símbolo | Significado |
|---------|-------------|
| ★☆☆ | Principiante —概念os básicos |
| ★★☆ | Intermedio — necesitas fundamentos |
| ★★★ | Avanzado — para estudiantes/ profesionales |

> **Consejo:** No leas todo de golpe. Cada documento tiene ejemplos que puedes probar. Abre el código fuente (está en `C:\xampp\htdocs\sys-inescolara`) y sigue los ejemplos mientras lees.
