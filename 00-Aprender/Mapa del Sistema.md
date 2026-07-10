# Mapa del Sistema

## 1. Arquitectura General

```
Navegador ──HTTP──→ Apache ──.htaccess──→ index.php ──→ FrontController
                                                             │
                                                    ┌────────┴────────┐
                                                    │  Controlador    │
                                                    └────────┬────────┘
                                                             │
                                              ┌──────────────┴──────────────┐
                                              │        Modelo (PDO)         │
                                              └──────────────┬──────────────┘
                                                             │
                                      ┌──────────────────────┼──────────────────────┐
                                      │                      │                      │
                              sysinescolara          SysInescolara-Seguridad     Vista
                              (datos operativos)      (seguridad/roles)         (HTML)
```

---

## 2. Módulos por Área

```
┌─────────────┐
│  Dashboard  │──→ 16 KPIs + router de 22 vistas
└──────┬──────┘
       │
       ├── 🌱 Producción: Plantas, Especies, Lotes, Precios, Ampliación, Ornatos
       ├── 📦 Inventario: Insumos, Herramientas, Ajustes
       ├── 💰 Comercial: Clientes, Proveedores, Ventas, Compras, Ctas Cobrar/Pagar
       ├── 🔧 Operaciones: Trabajadores, Tareas, Ubicaciones
       ├── 📋 Calidad: Trazabilidad, Mermas, Recolección
       ├── ⚙️ Administración: Usuarios, Roles, U.Medida, Auditoría, Respaldos, Notif., Reportes
       └── 🔐 Seguridad: Login, Recuperar Pass
```

---

## 3. Bases de Datos

**`sysinescolara`** (datos operativos — ~23 tablas)

| Tipo | Tablas |
|------|--------|
| Catálogos | especie, ubicacion, unidad_medida |
| Producción | plantas, lote, calculo_precio |
| Recursos | insumo, herramienta |
| Personas | trabajadores, cliente, proveedores |
| Tareas | tareas, asignar_tarea, consumo_insumos, uso_herramienta |
| Compras | compra, compra_detalle, cuentas_pagar, pago_compra |
| Ventas | venta, detalle_venta, pago_venta |
| Trazabilidad | trazabilidad, mermas_historico, movimiento_planta, ajuste_inventario |

**`SysInescolara-Seguridad`** (seguridad — 8 tablas)

| Tabla | Función |
|-------|---------|
| usuarios | Credenciales + datos de usuario |
| roles | Roles del sistema (admin, supervisor, operario) |
| permisos | 47 códigos de permiso |
| rol_permisos | Asignación permiso → rol |
| usuario_permisos | Permisos extra por usuario |
| auditoria_logs | Bitácora de operaciones |
| notificaciones | Sistema de notificaciones |
| password_resets | Tokens de recuperación |

---

## 4. Seguridad

### Login (8 capas)

```
1. Validar campos vacíos
       ↓
2. reCAPTCHA v2
       ↓
3. Buscar usuario por email
       ↓
4. password_verify(bcrypt)
       ↓
5. session_regenerate_id (anti-fixation)
       ↓
6. Cargar datos + 47 permisos en $_SESSION
       ↓
7. Auditoría (AuditLog::record)
       ↓
8. Remember me cookie (30 días)
```

### RBAC — 3 niveles

| Nivel | Función | Qué hace |
|-------|---------|----------|
| 1 | `checkModuleAuth()` | ¿Sesión activa? → redirige a login |
| 2 | `checkPermisoOrFail()` | ¿Tiene el permiso? → 403 si no |
| 3 | `dashboardCheckPermiso()` | Muestra/oculta elementos en vista |

---

## 5. Flujo AJAX (CRUD típico)

```
Usuario → Vista(JS) → Controlador(PHP) → Modelo(PHP) → MySQL
   │          │              │               │            │
   │          │   1. isAjaxRequest()         │            │
   │          │   2. checkPermisoOrFail()    │            │
   │          │   3. validateAndSanitize()   │            │
   │          │                     4. SQL preparado ────→│
   │          │                             │←── resultado│
   │          │             5. AuditLog     │            │
   │          │←── jsonResponse ────────────│            │
   │←── toast ──│                                            │
```

---

## 6. Password Recovery

```
Usuario              Vista              Controlador            PasswordReset        MySQL
  │                    │                    │                      │                  │
  │── Email ──────────→│                    │                      │                  │
  │                    │── POST ───────────→│                      │                  │
  │                    │                    │── createToken() ────→│                  │
  │                    │                    │                      │── INSERT ───────→│
  │                    │                    │                      │←────── OK ───────│
  │                    │                    │←──── token ──────────│                  │
  │                    │                    │── Mailer enviar ─────→(PHPMailer)        │
  │← "Revisa tu email" │                    │                      │                  │
  │                    │                    │                      │                  │
  │── Click link ──────→│                    │                      │                  │
  │                    │── GET cambiar ────→│                      │                  │
  │                    │                    │── validateToken() ──→│                  │
  │                    │                    │                      │── SELECT ───────→│
  │                    │                    │                      │←── datos/null ───│
  │                    │                    │←── $tokenData/null ──│                  │
  │                    │                    │                      │                  │
  │← Formulario pass ──│ (si válido)        │                      │                  │
  │── Nueva pass ──────→│                    │                      │                  │
  │                    │── actualizar ──────→│                      │                  │
  │                    │                    │── markAsUsed() ─────→│                  │
  │                    │                    │                      │── UPDATE ───────→│
  │← "Contraseña OK" ──│                    │                      │                  │
```
