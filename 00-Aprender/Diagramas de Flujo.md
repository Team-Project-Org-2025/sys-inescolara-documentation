# Diagramas de Flujo

---

## 1. MVC — Request → Response

```
Browser ──GET /plantas──→ Apache
                            │
                        ┌───┴───┐
                        │ index │ ← .htaccess redirige todo aquí
                        └───┬───┘
                            │
                    FrontController
                        │
                    parseUrl()
                        │
                    ┌───┴───┐
                    │  ¿Existe   │
                    │ controlador?│
                    └───┬───┘
                   ┌────┴────┐
                   │         │
                  404       loadController()
                             │
                    ┌────────┴────────┐
                    │                 │
                 Es AJAX?          No AJAX
                    │                 │
              jsonResponse()    include(vista.php)
                    │                 │
                    └──────┬──────────┘
                           │
                     Browser renderiza
```

---

## 2. FrontController — parseUrl

```
URL: /sys-inescolara/plantas/editar/5
                        │
               Quitar prefijo BASE_URL
                        │
               Segmentos: ["plantas", "editar", "5"]
                        │
                    sanitize()
                  (solo a-zA-Z0-9_)
                        │
               ┌────────┼────────┐
               │        │        │
           1 segmento  2 segs   3+ segs
               │        │        │
          action=index  action  action + params
               │        │        │
               └────────┼────────┘
                        │
               ucfirst("plantas") = "Plantas"
                        │
               Buscar: PlantasController.php
               Si no existe: controllers/plantas.php
```

---

## 3. Login — 8 Capas

```
Usuario POST (email + pass + captcha)
                 │
┌─────────────────┴─────────────────┐
│ Capa 1: Validar campos vacíos     │ → Error si vacío
└─────────────────┬─────────────────┘
┌─────────────────┴─────────────────┐
│ Capa 2: reCAPTCHA v2              │ → Error si no pasa
└─────────────────┬─────────────────┘
┌─────────────────┴─────────────────┐
│ Capa 3: Buscar usuario en BD      │ → "Credenciales inválidas"
└─────────────────┬─────────────────┘
┌─────────────────┴─────────────────┐
│ Capa 4: password_verify(bcrypt)   │ → "Credenciales inválidas"
└─────────────────┬─────────────────┘
┌─────────────────┴─────────────────┐
│ Capa 5: session_regenerate_id()   │ ← Anti session fixation
└─────────────────┬─────────────────┘
┌─────────────────┴─────────────────┐
│ Capa 6: Cargar $_SESSION          │
│ user_id, user_email, user_rol,    │
│ user_permisos: [47 códigos]       │
└─────────────────┬─────────────────┘
┌─────────────────┴─────────────────┐
│ Capa 7: AuditLog::record('login') │
└─────────────────┬─────────────────┘
┌─────────────────┴─────────────────┐
│ Capa 8: Remember me cookie        │ → 30 días si marcó
└─────────────────┬─────────────────┘
                  │
          Redirigir a Dashboard
```

---

## 4. Transacción — Compras

```
beginTransaction()
      │
1. INSERT INTO compra (proveedor_id, fecha, total)
      │
2. ⚠️ lastInsertId() → $compraId  (antes de commit)
      │
3. Por cada item:
   INSERT INTO compra_detalle (compra_id, insumo_id, cant, precio)
   UPDATE insumo SET stock = stock + cantidad
      │
4. INSERT INTO cuentas_pagar (compra_id, monto, 'pendiente')
      │
   ┌───┴───┐
   │ ¿Todo │
   │  OK?  │
   └───┬───┘
   ┌───┴───┐      ┌──────┐
   │  Sí   │      │  No  │
   └───┬───┘      └──┬───┘
       ↓              ↓
   commit()      rollback()
       │              │
  AuditLog        Error al
       │          usuario
  jsonResponse(éxito)
```

---

## 5. Soft Delete vs Delete Físico

```
SOFT DELETE (11 modelos)              DELETE FÍSICO (transaccionales)
══════════════════════════            ════════════════════════════════

UPDATE tabla                      DELETE FROM tabla
SET activo = 0                    WHERE id = :id
WHERE id = :id
      │                                  │
  Se conserva                        No se recupera
  Se puede restaurar
  (UPDATE activo = 1)

Modelos: Plantas, Lotes, Especies,   Modelos: Compra, Venta,
         Insumos, Herramientas,               Trazabilidad, etc.
         Trabajadores, Clientes,
         Proveedores, Ubicaciones,
         UnidadMedida, Tareas
```

---

## 6. Conexión a Dos Bases de Datos

```
Modelo extends Database
         │
    ┌────┴────┐
    │         │
 'default'  'security'
    │         │
    ↓         ↓
sysinescolara  SysInescolara-Seguridad
(datos ops)    (seguridad)
    │         │
    ↓         ↓
Planta::all()  Usuario::getByEmail()
Compra::add()  Role::getAll()
...            AuditLog::record()
```

---

## 7. Bug — Zona Horaria (Password Recovery)

```
LOCALHOST (Windows)              RENDER (Producción)
═══════════════════              ════════════════════

MySQL y PHP en la                MySQL (Aiven)
misma máquina                    y PHP (Render)
      │                          en servidores distintos
  NOW() = misma hora                   │
      │                          ┌─────┴─────┐
    ✅ Funciona                  │ Diferencia │
                                 │ > 1 hora?  │
                                 └─────┬─────┘
                                  ┌────┴────┐
                                  │         │
                                 Sí        No
                                  │         │
                              ❌ Link    ✅ Funciona
                              expirado

FIX: validateToken() ahora usa :now de PHP
     en vez de NOW() de MySQL
```

---

## 8. Permisos — Verificación en Tiempo Real

```
Vista (JS)                        Controlador (PHP)
                                        
dashboardCheckPermiso() ──────→ checkPermisoOrFail(codigo)
  (muestra/oculta botones)            │
                                  Auth::isAdmin()?
                                      │
                                 ┌────┴────┐
                                 │         │
                                Sí        No
                                 │         │
                              Permitido  Auth::hasPermiso(codigo)?
                                            │
                                       ┌────┴────┐
                                       │         │
                                      Sí        No
                                       │         │
                                    Permitido  HTTP 403
```

---

## 9. DataTables — Carga Server-Side

```
Al cargar página:
┌─────────────────────────────────────────────────────┐
│ $('#tabla').DataTable({ ajax: '/plantas/listar' })  │
└─────────────────────────┬───────────────────────────┘
                          │
                    GET /plantas?action=get_plants
                          │
                    ┌─────┴─────┐
                    │ Controlador│
                    └─────┬─────┘
                          │
                    Plant::getAll()
                          │
                    SELECT con LEFT JOIN
                    WHERE activo = 1
                          │
                    ┌─────┴─────┐
                    │  JSON     │ ← [{id, nombre, ...}, ...]
                    └─────┬─────┘
                          │
                    DataTable renderiza filas
                    (con columns.render para formato)

Acciones del usuario:
  "Nuevo"  → Formulario modal → POST → validate + add → reload
  "Editar" → GET datos → Modal relleno → POST update → reload
  "Eliminar" → SweetAlert2 confirm → POST delete → reload
```

---

## 10. Sesión PHP — Estructura

```
Login exitoso
      │
Auth::attempt() carga $_SESSION:
      │
┌─────────────────────────────────┐
│ $_SESSION = {                   │
│   user_id: 1,                   │
│   user_email: "admin@...",      │
│   user_nombre: "Admin",         │
│   user_rol_id: 1,               │
│   user_permisos: [              │
│     'ver_plantas',              │
│     'crear_plantas',            │
│     'editar_plantas',           │
│     ... +47 en total            │
│   ]                             │
│ }                               │
└─────────────────────────────────┘
      │
checkPermisoOrFail('crear_plantas'):
  ¿Auth::isAdmin()?     → sí = ✅ permitido
  ¿Auth::hasPermiso()?  → sí = ✅ permitido
                         → no = 🚫 403
```

---

## 11. Patrón CRUD Estandarizado

```
VISTA (JS)              CONTROLADOR (PHP)         MODELO (PHP/PDO)

DataTable ──→ listar() ──→ getAll() ──→ SELECT WHERE activo=1
                            │
Modal ──→ agregar() ──→ add() ──→ INSERT
Nuevo     validate()             audit
                            │
Modal ──→ editar($id) ──→ update() ──→ UPDATE
Editar    validate()             audit
                            │
Swal ──→ eliminar($id) ──→ delete() ──→ UPDATE activo=0
Confirmar                     audit
                            │
          restaurar($id) ──→ restore() ──→ UPDATE activo=1
                              audit
```
