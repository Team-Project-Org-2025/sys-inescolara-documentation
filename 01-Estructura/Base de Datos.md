# Base de Datos - Esquema Completo

> 🎓 **Lo que aprenderás aquí:** Diseño de bases de datos relacionales, normalización, llaves foráneas, por qué separar seguridad de datos operativos, y cómo se estructuran 30+ tablas en un sistema real. Todo explicado con el esquema de SYSINECOLARA.

## Visión General

El sistema usa **dos bases de datos independientes**:

1. **`sysinescolara`** → Datos operativos del vivero
2. **`SysInescolara-Seguridad`** → Autenticación, permisos y logs

---

## Base de Datos: `sysinescolara`

### 1. Catálogos Base

#### `especie` - Catálogo botánico
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_especie | INT (PK) | Auto-increment |
| nombre_especie | VARCHAR(150) | Nombre de la especie |
| descripcion | TEXT | Descripción opcional |
| activo | TINYINT(1) | Soft delete |

#### `ubicacion` - Espacios físicos del vivero
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_ubicacion | INT (PK) | Auto-increment |
| nombre_ubicacion | VARCHAR(100) | Nombre del espacio |
| descripcion | VARCHAR(255) | Descripción opcional |
| zona | VARCHAR(50) | Zona del vivero |
| activo | TINYINT(1) | Soft delete |

#### `unidad_medida` - Unidades para insumos
| Campo | Tipo | Descripción |
|-------|------|-------------|
| id_unidad_medida | INT (PK) | Auto-increment |
| nombre_unidad_medida | VARCHAR(50) | Kg, L, Unidad, etc. |
| simbolo | VARCHAR(10) | Símbolo (kg, L, ud) |
| activo | TINYINT(1) | Soft delete |

### 2. Producción

#### `plantas` - Catálogo de plantas
| Campo | Tipo | Relación |
|-------|------|----------|
| id_planta | INT (PK) | Auto-increment |
| id_especie | INT (FK) | → especie.id_especie |
| nombre_tecnico | VARCHAR(150) | Nombre científico |
| nombre_comun | VARCHAR(150) | Nombre común |
| cantidad_total | INT | Total de plantas (calculado) |
| imagen | VARCHAR(255) | Ruta de imagen |
| activo | TINYINT(1) | Soft delete |

#### `lote` - Unidad de producción
| Campo | Tipo | Relación |
|-------|------|----------|
| id_lote | INT (PK) | Auto-increment |
| id_planta | INT (FK) | → plantas.id_planta |
| id_ubicacion | INT (FK) | → ubicacion.id_ubicacion |
| fecha_siembra | DATE | Fecha de siembra |
| cantidad_inicial | INT | Plantas sembradas |
| cantidad_actual | INT | Plantas vivas |
| costo_unitario | DECIMAL(10,2) | Costo por planta |
| estado | VARCHAR(50) | Activo, Agotado, etc. |
| categoria | VARCHAR(30) | Germinado, Crecimiento, etc. |
| origen | VARCHAR(30) | Semilla, Esqueje, etc. |
| activo | TINYINT(1) | Soft delete |

#### `calculo_precio` - Precios por lote
| Campo | Tipo | Relación |
|-------|------|----------|
| id_calculo | INT (PK) | Auto-increment |
| id_lote | INT (FK) | → lote.id_lote |
| costo_mano_obra | DECIMAL(10,2) | Costo de MO |
| costo_total_insumo | DECIMAL(10,2) | Insumos usados |
| costo_agua_lote | DECIMAL(10,2) | Costo de agua |
| porcentaje_ganancia | DECIMAL(5,2) | Margen % |
| cantidad_planta_base | INT | Base de cálculo |
| precio_final_sugerido | DECIMAL(10,2) | Precio calculado |
| fecha_calculo | DATE | Fecha del cálculo |
| vigente | TINYINT(1) | ¿Es el vigente? |

> **Nota:** La tabla `planta_precio_vigente` fue eliminada (era redundante). Ahora se obtiene el último precio de `calculo_precio` por subconsulta.

### 3. Recursos

#### `insumo` - Inventario de insumos
| Campo | Tipo | Relación |
|-------|------|----------|
| id_insumo | INT (PK) | Auto-increment |
| id_unidad_medida | INT (FK) | → unidad_medida.id_unidad_medida |
| nombre_insumo | VARCHAR(150) | Nombre |
| categoria | VARCHAR(50) | Tipo de insumo |
| stock_actual | DECIMAL(10,2) | Stock disponible |
| costo_unitario_actual | DECIMAL(10,2) | Último costo |
| activo | TINYINT(1) | Soft delete |

#### `herramienta` - Herramientas
| Campo | Tipo |
|-------|------|
| id_herramienta | INT (PK) |
| nombre_herramienta | VARCHAR(150) |
| tipo | VARCHAR(50) |
| estado | VARCHAR(30) | 'disponible', 'en mantenimiento' |
| fecha_adquisicion | DATE |
| fecha_ultimo_mantenimiento | DATE |
| activo | TINYINT(1) |

### 4. Personas

#### `trabajadores` - Personal
| Campo | Tipo |
|-------|------|
| id_trabajador | INT (PK) |
| nombre_trabajador | VARCHAR(100) |
| apellido_trabajador | VARCHAR(100) |
| cedula_trabajador | VARCHAR(20) (UNIQUE) |
| telefono_trabajador | VARCHAR(20) |
| cargo | VARCHAR(50) |
| activo | TINYINT(1) |

#### `cliente` - Clientes
| Campo | Tipo |
|-------|------|
| id_cliente | INT (PK) |
| nombre_cliente | VARCHAR(100) |
| contacto_cliente | VARCHAR(250) |
| activo | TINYINT(1) |

#### `proveedores` - Proveedores
| Campo | Tipo |
|-------|------|
| id_proveedor | INT (PK) |
| nombre_proveedor | VARCHAR(100) |
| rif_proveedor | VARCHAR(20) (UNIQUE) |
| contacto_vendedor | VARCHAR(100) |
| telefono_proveedor | VARCHAR(20) |
| activo | TINYINT(1) |

### 5. Tareas y Operaciones

#### `tareas` - Catálogo de tareas
| Campo | Tipo |
|-------|------|
| id_tarea | INT (PK) |
| nombre_tarea | VARCHAR(100) |
| descripcion | TEXT |
| activo | TINYINT(1) |
| categoria | VARCHAR(50) |

#### `asignar_tarea` - Nodo central (trabajador + tarea + lote)
| Campo | Tipo | Relación |
|-------|------|----------|
| id_asignacion | INT (PK) | Auto-increment |
| id_trabajador | INT (FK) | → trabajadores |
| id_tarea | INT (FK) | → tareas |
| id_lote | INT (FK) | → lote |
| fecha_asignacion | DATE | |
| fecha_cumplimiento | DATE | NULL si pendiente |
| estatus_tarea | VARCHAR(20) | 'pendiente', 'completada', 'cancelada' |
| horas_dedicadas | DECIMAL(5,2) | |

#### `consumo_insumos` - Insumos usados en tareas
| Campo | Tipo | Relación |
|-------|------|----------|
| id_consumo | INT (PK) | |
| id_asignacion | INT (FK) | → asignar_tarea |
| id_insumo | INT (FK) | → insumo |
| cantidad_usada | DECIMAL(10,2) | |
| costo_unitario | DECIMAL(10,2) | |
| stock_actual | DECIMAL(10,2) | Stock post-consumo |
| fecha_consumo | DATE | |

#### `uso_herramienta` - Herramientas usadas
| Campo | Tipo | Relación |
|-------|------|----------|
| id_uso | INT (PK) | |
| id_asignacion | INT (FK) | → asignar_tarea |
| id_herramienta | INT (FK) | → herramienta |
| fecha_uso | DATE | |
| observacion | TEXT | |
| estado_herramienta_post_uso | VARCHAR(30) | 'ok', 'en mantenimiento' |

### 6. Transacciones

#### `compra` - Cabecera de compra
| Campo | Tipo |
|-------|------|
| id_compra | INT (PK) |
| id_proveedor | INT (FK → proveedores) |
| fecha_compra | DATE |
| fecha_recepcion | DATE (NUEVA) |
| tipo_comprobante | VARCHAR(30) |
| numero_comprobante | VARCHAR(50) |
| subtotal | DECIMAL(10,2) |
| iva | DECIMAL(10,2) |
| total | DECIMAL(10,2) |
| estado | ENUM('pendiente','recibida','pagada','cancelada') |
| activo | TINYINT(1) |

#### `compra_detalle` - Items de compra (con FKs reales)
| Campo | Tipo | Relación |
|-------|------|----------|
| id_detalle | INT (PK) | |
| id_compra | INT (FK) | → compra (CASCADE) |
| id_insumo | INT (FK) | → insumo (NUEVO) |
| id_herramienta | INT (FK) | → herramienta (NUEVO) |
| id_planta | INT (FK) | → plantas (NUEVO) |
| categoria_lote | VARCHAR(30) | |
| id_ubicacion | INT (FK) | |
| cantidad | DECIMAL(10,2) | |
| costo_unitario | DECIMAL(10,2) | |
| subtotal | DECIMAL(10,2) | |
| activo | TINYINT(1) | |

> **Cambio importante:** Antes usaba `tipo_item` (ENUM) + `id_item` (polimórfico). Ahora usa 3 columnas FK separadas. Más eficiente, indexable, consultable.

#### `cuentas_pagar` - Cuentas por pagar
| Campo | Tipo |
|-------|------|
| id_cuenta_pagar | INT (PK) |
| id_compra | INT (FK → compra) |
| monto_total | DECIMAL(10,2) |
| saldo_pendiente | DECIMAL(10,2) |
| fecha_vencimiento | DATE |
| estado | ENUM('pendiente','parcial','pagada') |
| activo | TINYINT(1) |

#### `pago_compra` - Pagos realizados
| Campo | Tipo |
|-------|------|
| id_pago_compra | INT (PK) |
| id_cuenta_pagar | INT (FK) |
| monto | DECIMAL(10,2) |
| tipo_pago | VARCHAR(30) |
| referencia | VARCHAR(100) |
| fecha_pago | DATE |
| estado | ENUM('registrado','confirmado','anulado') |
| activo | TINYINT(1) |

### 7. Ventas y POS

#### `venta` - Cabecera de venta
| Campo | Tipo |
|-------|------|
| id_venta | INT (PK) |
| referencia | VARCHAR(30) (UNIQUE) |
| id_cliente | INT (FK → cliente) |
| id_trabajador | INT (FK → trabajadores) |
| tipo_venta | ENUM('contado','credito') |
| estado | ENUM('pendiente','completada','cancelada') |
| iva_porcentaje | DECIMAL(5,2) |
| fecha_venta | DATETIME |
| fecha_vencimiento | DATE |
| activo | TINYINT(1) |

#### `detalle_venta` - Items de venta
| Campo | Tipo |
|-------|------|
| id_detalle_venta | INT (PK) |
| id_venta | INT (FK → venta) |
| id_lote | INT (FK → lote) |
| cantidad | INT |
| precio_unitario | DECIMAL(10,2) |

#### `pago_venta` - Pagos recibidos
| Campo | Tipo |
|-------|------|
| id_pago | INT (PK) |
| id_venta | INT (FK → venta) |
| metodo | ENUM('efectivo','transferencia','punto','pago_movil','otro') |
| monto | DECIMAL(10,2) |
| referencia | VARCHAR(50) |
| fecha_pago | DATETIME |
| estado_pago | ENUM('registrado','confirmado','rechazado') |
| banco | VARCHAR(100) |
| id_trabajador | INT (FK → trabajadores) |

### 8. Trazabilidad y Mermas

#### `trazabilidad` - Historial fitosanitario
| Campo | Tipo |
|-------|------|
| id_trazabilidad | INT (PK) |
| id_lote | INT (FK → lote) |
| cantidad | INT |
| estado_salud | VARCHAR(30) |
| observacion | TEXT |
| activo | TINYINT(1) |
| fecha_registro | DATE |

#### `mermas_historico` - Pérdidas registradas
| Campo | Tipo |
|-------|------|
| id_merma | INT (PK) |
| id_trazabilidad | INT (FK → trazabilidad) |
| id_lote | INT (FK → lote) |
| cantidad | INT |
| motivo | ENUM('plaga','dano_mecanico','factor_climatico','enfermedad','otro') |
| impacto_economico | DECIMAL(10,2) |
| id_usuario_registra | INT (FK → seguridad.usuarios) |
| activo | TINYINT(1) |

### 9. Movimientos y Ajustes

#### `movimiento_planta` - Movimientos de plantas
| Campo | Tipo |
|-------|------|
| id_movimiento_planta | INT (PK) |
| tipo_movimiento | VARCHAR(30) | 'venta','ornato','donacion','intercambio' |
| id_cliente | INT (FK) |
| id_trabajador_gestor | INT (FK → trabajadores) |
| fecha_movimiento | DATE |
| activo | TINYINT(1) |

#### `movimiento_planta_detalle` - Detalle por lote
| Campo | Tipo |
|-------|------|
| id_detalle_mov_planta | INT (PK) |
| id_movimiento_planta | INT (FK) |
| id_lote | INT (FK → lote) |
| tipo | ENUM('entrada','salida') |
| cantidad | INT |
| precio_unitario | DECIMAL(10,2) |
| activo | TINYINT(1) |

#### `ajuste_inventario` - Correcciones de stock
| Campo | Tipo |
|-------|------|
| id_ajuste | INT (PK) |
| id_insumo | INT (FK → insumo) |
| id_trabajador | INT (FK → trabajadores) |
| tipo_ajuste | VARCHAR(30) |
| cantidad | INT |
| motivo | TEXT |
| fecha_ajuste | DATE |

---

## Base de Datos: `SysInescolara-Seguridad`

### `usuarios` - Autenticación
| Campo | Tipo |
|-------|------|
| id_usuario | INT (PK) |
| nombre_usuario | VARCHAR(50) (UNIQUE) |
| password_hash | VARCHAR(255) |
| correo_electronico | VARCHAR(100) (UNIQUE) |
| avatar | VARCHAR(255) |
| id_rol | INT (FK → roles) |
| id_trabajador_ref | INT (UNIQUE) |
| estatus | ENUM('Activo','Inactivo','Bloqueado') |
| intentos_fallidos | INT |
| ultimo_acceso | TIMESTAMP |

### `roles` - Roles de usuario
| Campo | Tipo |
|-------|------|
| id_rol | INT (PK) |
| nombre_rol | VARCHAR(30) |
| descripcion_rol | TEXT |

### `permisos` - Catálogo de permisos
| Campo | Tipo |
|-------|------|
| id_permiso | INT (PK) |
| codigo_permiso | VARCHAR(50) (UNIQUE) |
| descripcion_permiso | VARCHAR(150) |

### `rol_permisos` / `usuario_permisos` - Asignación de permisos
| Campo | Tipo |
|-------|------|
| id_rol / id_usuario | INT (PK compuesta) |
| id_permiso | INT (FK → permisos) |

### `auditoria_logs` - Bitácora
| Campo | Tipo |
|-------|------|
| id_log | INT (PK) |
| id_usuario | INT (FK) |
| accion | VARCHAR(50) | CREATE, UPDATE, DELETE, DEACTIVATE |
| tabla_afectada | VARCHAR(50) |
| id_registro_afectado | INT |
| valor_anterior | JSON |
| valor_nuevo | JSON |
| endpoint_solicitado | VARCHAR(255) |
| fecha_accion | TIMESTAMP |

### `notificaciones` - Sistema de notificaciones
| Campo | Tipo |
|-------|------|
| id_notificacion | INT (PK) |
| id_usuario | INT (FK) |
| titulo | VARCHAR(255) |
| mensaje | TEXT |
| tipo | VARCHAR(50) |
| leida | TINYINT(1) |
| link | VARCHAR(500) |
| fecha_creacion | TIMESTAMP |

### `password_resets` - Recuperación de contraseña
| Campo | Tipo |
|-------|------|
| id | INT (PK) |
| usuario_id | INT (FK) |
| token | VARCHAR(64) |
| correo | VARCHAR(100) |
| expira_en | DATETIME |
| usado | TINYINT(1) |

---

## Tablas Eliminadas (Redundantes/Sin uso)

| Tabla | Motivo de Eliminación |
|-------|-----------------------|
| `asistencia` (sysinescolara) | Reemplazada por lógica en asignar_tarea |
| `movimiento_insumo` + `movimiento_insumo_detalle` (sysinescolara) | Vacías, solapadas con compra + ajuste_inventario |
| `planta_precio_vigente` (sysinescolara) | Redundante con calculo_precio |
| `sesiones_activas` (seguridad) | Vacía, sin uso |

---

## Esquema SQL Completo

El archivo `sysinescolara_definitiva.sql` en la raíz del proyecto contiene el esquema **completo y definitivo** de ambas bases de datos, con todas las mejoras aplicadas.
