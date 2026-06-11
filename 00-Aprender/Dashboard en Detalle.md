# Dashboard en Detalle — El Centro de Mando

> **Archivos reales:** `DashboardController.php` (667 líneas), `DashboardData.php` (321 líneas), `dashboard/index.php` (738 líneas), `dashboard.js`
>
> 🎓 **Lo que aprenderás aquí:** Cómo se construye un dashboard profesional desde cero. 16 KPIs, 2 gráficos Chart.js, feed de actividad en tiempo real, alertas de stock, sidebar con 7 secciones, y un sistema de permisos que se recarga en cada petición.

---

## 1. Arquitectura del Dashboard

El dashboard no es una página — es **dos cosas a la vez**:

### Rol 1: Página principal con KPIs
```
Usuario → /dashboard
           → DashboardController::index()
             → DashboardData::getStats()         → 19 KPIs (7 consultas SQL)
             → DashboardData::getRecentActivity() → feed actividad
             → DashboardData::getLowStockLots()   → alertas lotes
             → DashboardData::getLowStockSupplies() → alertas insumos
             → DashboardData::getPlantsBySpecies() → gráfico dona
             → DashboardData::getInventorySummary() → gráfico barra
             → DashboardData::getPendingTasks()   → widget tareas
             → require dashboard/index.php
```

### Rol 2: Router de 22+ vistas de módulos
```
Usuario → /dashboard/plants
           → DashboardController::plants()
             → Verifica permiso PLANTAS_VIEW
             → Carga especies para el combo
             → require dashboard/plants.php

Usuario → /dashboard/compras
           → DashboardController::compras()
             → Verifica permiso COMPRAS_VIEW
             → Carga proveedores + insumos + ubicaciones
             → require dashboard/compras.php

... y 20 más (ventas, lotes, insumos, usuarios, roles, etc.)
```

---

## 2. Sistema de Seguridad Propio

El DashboardController tiene su **propio sistema de autenticación** que es **más estricto** que el resto del sistema:

```php
function dashboardCheckAuth(): void
{
    // 1. Verificar sesión
    if (!isset($_SESSION['user_id'])) {
        header('Location: ' . BASE_URL . 'login');
        exit();
    }

    // 2. RECARGAR permisos DESDE LA BD en cada petición
    //    ¡Esto es clave! Los cambios de rol se reflejan al instante
    $userModel = new \SysInescolara\models\User();
    $_SESSION['user_permisos'] = $userModel->getRolePermissions(
        (int)($_SESSION['user_rol_id'] ?? 0),
        (int)($_SESSION['user_id'] ?? 0)
    );
}

function dashboardCheckPermiso(string $codigo): void
{
    dashboardCheckAuth();

    if (!in_array($codigo, $permisos, true)) {
        // Muestra página 403 con CSS inline (no hay vista para esto)
        echo '<!DOCTYPE html>...<h1>403</h1><p>No tienes permisos...</p>...';
        exit();
    }
}
```

**¿Por qué recargar permisos en cada petición del dashboard?**
Porque el dashboard es el punto de entrada a TODOS los módulos. Si un admin cambia los permisos de un rol, queremos que el cambio sea inmediato, no esperar a que el usuario cierre sesión.

**Diferencia con `checkModuleAuth()`:**
| Función | ¿Qué verifica? | ¿Recarga permisos? |
|---------|---------------|-------------------|
| `checkModuleAuth()` | Solo sesión activa | ❌ (usa los de la sesión) |
| `dashboardCheckPermiso()` | Sesión + permiso específico | ✅ (consulta BD cada vez) |

---

## 3. DashboardData — El Modelo de KPIs

`DashboardData.php` ejecuta **19 consultas SQL** distribuidas en 7 métodos. Es el modelo que más consultas hace.

### 3.1 Conexión a DOS bases de datos

```php
class DashboardData extends Database
{
    private PDO $secDb;  // Segunda conexión a BD Seguridad

    public function __construct()
    {
        parent::__construct('default');   // Conexión a sysinescolara
        $this->secDb = $this->createSecurityConnection(); // Conexión a SysInescolara-Seguridad
    }
}
```

**¿Por qué dos conexiones?**
- `$this->db` → consultas a `sysinescolara` (plantas, lotes, ventas...)
- `$this->secDb` → consultas a `SysInescolara-Seguridad` (auditoría, usuarios)

### 3.2 getStats() — 19 KPIs en un solo array

```php
public function getStats(): array
{
    $stats = [];

    // Cada KPI es un try/catch individual
    // Si una consulta falla, ese KPI es 0 pero el resto sigue funcionando
    try {
        $stats['total_especies'] = (int) $this->db->query(
            "SELECT COUNT(*) FROM especie WHERE activo = 1"
        )->fetchColumn();
    } catch (\Throwable $e) {
        $stats['total_especies'] = 0;
    }

    try {
        $stats['total_plantas'] = (int) $this->db->query(
            "SELECT COUNT(*) FROM plantas WHERE activo = 1"
        )->fetchColumn();
    } catch (\Throwable $e) {
        $stats['total_plantas'] = 0;
    }

    // ... 17 KPIs más ...
    return $stats;
}
```

**Los 19 KPIs:**
| KPI | SQL | Tipo |
|-----|-----|------|
| total_especies | `COUNT(*) FROM especie WHERE activo = 1` | Producción |
| total_plantas | `COUNT(*) FROM plantas WHERE activo = 1` | Producción |
| total_lotes | `COUNT(*) FROM lote WHERE activo = 1` | Producción |
| total_tareas_pendientes | `COUNT(*) FROM asignar_tarea WHERE estatus != completada` | Producción |
| total_insumos | `COUNT(*) FROM insumo WHERE activo = 1` | Inventario |
| total_herramientas | `COUNT(*) FROM herramienta WHERE activo = 1` | Inventario |
| total_ubicaciones | `COUNT(*) FROM ubicacion WHERE activo = 1` | Inventario |
| total_clientes | `COUNT(*) FROM cliente WHERE activo = 1` | Comercial |
| total_proveedores | `COUNT(*) FROM proveedores WHERE activo = 1` | Comercial |
| total_ventas | `COUNT(*) FROM movimiento_planta WHERE tipo = 'Venta'` | Comercial |
| total_ventas_bs | `COALESCE(SUM(total), 0) FROM venta` | Comercial |
| total_cobrado | `COALESCE(SUM(monto), 0) FROM pago_venta` | Comercial |
| total_compras | `COUNT(*) FROM compra WHERE activo = 1` | Comercial |
| total_compras_bs | `COALESCE(SUM(total), 0) FROM compra` | Comercial |
| total_cuentas_cobrar | `COUNT(*) FROM venta WHERE credito AND pendiente` | Comercial |
| total_trabajadores | `COUNT(*) FROM trabajadores WHERE activo = 1` | Personal |
| total_precios_vigentes | `COUNT(*) FROM calculo_precio` | Personal |
| total_ornatos | `COUNT(*) FROM ornatos WHERE activo = 1` | Personal |
| total_mermas | `COUNT(*) FROM mermas_historico WHERE activo = 1` | Personal |

> **Patrón de diseño importante:** Cada KPI tiene su propio `try/catch`. Esto asegura que si UNA consulta falla (ej: tabla no existe), las otras 18 siguen funcionando. El dashboard nunca se cae por un KPI.

### 3.3 getRecentActivity() — Consulta a la OTRA BD

```php
public function getRecentActivity(int $limit = 10): array
{
    // Usa $this->secDb (SysInescolara-Seguridad)
    $stmt = $this->secDb->prepare("
        SELECT a.accion, a.tabla_afectada, a.fecha_accion, u.nombre_usuario
        FROM auditoria_logs a
        LEFT JOIN usuarios u ON a.id_usuario = u.id_usuario
        ORDER BY a.fecha_accion DESC
        LIMIT :lim
    ");
    // bindValue con PARAM_INT (seguridad)
    $stmt->bindValue(':lim', $limit, PDO::PARAM_INT);
    $stmt->execute();
    return $stmt->fetchAll();
}
```

**¿Por qué usar `bindValue(':lim', $limit, PDO::PARAM_INT)` en vez de `LIMIT ?`?**
- Los placeholders (`:lim` o `?`) se pueden usar en SELECT, INSERT, UPDATE
- Pero en `LIMIT`, MySQL necesita un literal numérico
- `bindValue` con `PDO::PARAM_INT` le dice a PDO "esto es un número, no un string"
- Seguridad: evita SQL injection incluso en LIMIT

### 3.4 getLowStockLots() — Consulta con Parámetro

```php
public function getLowStockLots(int $threshold = 20): array
{
    $stmt = $this->db->prepare("
        SELECT l.id_lote, l.cantidad_actual, l.estado, 
               p.nombre_comun AS planta_nombre
        FROM lote l
        LEFT JOIN plantas p ON l.id_planta = p.id_planta AND p.activo = 1
        WHERE l.cantidad_actual < :threshold AND l.activo = 1
        ORDER BY l.cantidad_actual ASC
        LIMIT 10
    ");
    $stmt->bindValue(':threshold', $threshold, PDO::PARAM_INT);
    $stmt->execute();
    return $stmt->fetchAll();
}
```

**Concepto:** El `$threshold` se pasa como parámetro. En el dashboard se llama con `getLowStockLots(20)`. En otra parte podría ser `getLowStockLots(50)`.

### 3.5 getPlantsBySpecies() — GROUP BY para el gráfico

```sql
SELECT e.nombre_especie AS label, COUNT(p.id_planta) AS value
FROM especie e
LEFT JOIN plantas p ON p.id_especie = e.id_especie AND p.activo = 1
WHERE e.activo = 1
GROUP BY e.id_especie, e.nombre_especie
ORDER BY value DESC
LIMIT 10
```

**Resultado:** Un array así:
```php
[
    ['label' => 'Rosácea',  'value' => 12],
    ['label' => 'Cactácea', 'value' => 8],
    ['label' => 'Orquídea', 'value' => 5],
]
```

Este formato es IDEAL para Chart.js (lo veremos después).

### 3.6 getInventorySummary() — CASE WHEN para clasificar stock

```sql
SELECT
    CASE
        WHEN l.cantidad_actual <= 0 THEN 'Sin stock'
        WHEN l.cantidad_actual < 20 THEN 'Bajo'
        WHEN l.cantidad_actual < 50 THEN 'Medio'
        ELSE 'Alto'
    END AS label,
    COUNT(*) AS value
FROM lote l
WHERE l.activo = 1
GROUP BY label
ORDER BY FIELD(label, 'Alto', 'Medio', 'Bajo', 'Sin stock')
```

**¿Qué hace `FIELD(label, 'Alto', 'Medio', 'Bajo', 'Sin stock')`?**
Es una función de MySQL que ordena según la posición en la lista. `'Alto'` → posición 1, `'Medio'` → 2, etc. Así el orden no es alfabético (Alto, Bajo, Medio, Sin stock) sino lógico.

---

## 4. La Vista index.php (738 líneas)

### 4.1 Estructura general

```php
<?php
// 1. Incluir CSS/JS comunes
include_once __DIR__ . '/../common/links.php';

// 2. Valores por defecto (evitar errores si no llegan datos)
$stats = $stats ?? [];
$recentActivity = $recentActivity ?? [];
$lowStockLots = $lowStockLots ?? [];

// 3. Cálculos para la vista
$totalAlerts = count($lowStockLots) + count($lowStockSupplies);
$userName = $_SESSION['user_nombre'] ?? 'Usuario';
$userInitial = strtoupper(substr($userName, 0, 1));
```

**Patrón importante:** `$stats = $stats ?? [];` — el operador `??` (null coalescing) dice: "si $stats existe, úsalo; si no, usa un array vacío". Esto evita errores de "undefined variable" si el controlador no pasó los datos.

### 4.2 Welcome Banner

```php
<div class="welcome-banner">
    <div class="welcome-content">
        <div class="welcome-text">
            <h1>Bienvenido a SYSINECOLARA</h1>
            <p>Panel de control del Vivero Institucional INECOLARA</p>
            <div class="welcome-stats-row">
                <!-- Stats rápidos: fecha, registros totales, alertas -->
            </div>
        </div>
        <div class="welcome-avatar">
            <?php if ($userAvatar): ?>
                <img src="<?= BASE_URL . $userAvatar ?>">
            <?php else: ?>
                <?= $userInitial ?>  <!-- Primera letra del nombre -->
            <?php endif; ?>
        </div>
    </div>
</div>
```

**CSS del banner:**
```css
.welcome-banner {
    background: linear-gradient(135deg, #1b5e20 0%, #2e7d32 35%, #e5a835 100%);
    /* Gradiente: verde oscuro → verde → dorado */
    border-radius: var(--radius-xl);
    overflow: hidden;
}
.welcome-banner::before {
    /* Círculo decorativo semitransparente */
    content: '';
    position: absolute;
    top: -50%;
    right: -20%;
    width: 400px;
    height: 400px;
    border-radius: 50%;
    background: rgba(255,255,255,0.04);
}
```

### 4.3 Quick Actions — 7 botones de acceso rápido

```php
<div class="quick-actions">
    <a href="<?= BASE_URL ?>dashboard/plants" class="quick-action-btn">
        <i class="fas fa-plus-circle" style="color:var(--color-secondary);"></i> Nueva Planta
    </a>
    <a href="<?= BASE_URL ?>dashboard/batches" class="quick-action-btn">
        <i class="fas fa-plus-circle" style="color:#e5a835;"></i> Nuevo Lote
    </a>
    <!-- ... 5 más ... -->
</div>
```

Son enlaces a las rutas del DashboardController. Cada uno va a `/dashboard/{modulo}`.

### 4.4 KPI Cards — 16 indicadores

```php
<!-- Cada KPI es una tarjeta-link -->
<a href="<?= BASE_URL ?>dashboard/plants" class="text-decoration-none">
<div class="kpi-card">
    <div class="kpi-card-header">
        <span class="kpi-card-title">Plantas</span>
        <div class="kpi-card-icon primary">
            <i class="fas fa-leaf"></i>
        </div>
    </div>
    <div class="kpi-card-value">
        <?= number_format($stats['total_plantas'] ?? 0) ?>
    </div>
    <div class="kpi-card-change positive">
        <i class="fas fa-arrow-right"></i> Ver todas
    </div>
</div>
</a>
```

**Organización en el grid:**
```
┌────────────────────────────────────────────────┐
│  🌱  PRODUCCIÓN                                │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ │
│  │Plantas │ │Especies│ │ Lotes  │ │ Tareas │ │
│  │   42   │ │   12   │ │   18   │ │   3   │ │
│  └────────┘ └────────┘ └────────┘ └────────┘ │
│  📦  INVENTARIO                                │
│  ┌────────┐ ┌────────┐ ┌────────┐             │
│  │Insumos │ │Herram. │ │ Stock  │             │
│  │   28   │ │   15   │ │  18   │             │
│  └────────┘ └────────┘ └────────┘             │
│  🤝  COMERCIAL                                 │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ │
│  │Clientes│ │ Ventas │ │Compras │ │ Ctas x │ │
│  │   56   │ │  120   │ │   45   │ │ C 8   │ │
│  └────────┘ └────────┘ └────────┘ └────────┘ │
│  ⚙️  PERSONAL                                  │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ │
│  │Trabaj. │ │Precios │ │Ornatos │ │ Mermas │ │
│  │   20   │ │   30   │ │   5   │ │   2   │ │
│  └────────┘ └────────┘ └────────┘ └────────┘ │
└────────────────────────────────────────────────┘
```

**CSS de los KPIs:**
```css
.kpi-card {
    transition: transform var(--transition-normal), 
                box-shadow var(--transition-normal);
}
.kpi-card:hover {
    transform: translateY(-3px) !important;  /* Efecto flotante */
    box-shadow: var(--shadow-lg) !important;
}
```

---

## 5. JavaScript: dashboard.js — Gráficos Chart.js

### 5.1 Gráfico de Dona — Plantas por Especie

```javascript
// Los datos vienen de PHP en el HTML como JSON
const plantsBySpecies = <?= json_encode($plantsBySpecies) ?>;

new Chart(document.getElementById('chartPlantsBySpecies'), {
    type: 'doughnut',  // ← Tipo: dona (como una rosquilla)
    data: {
        labels: plantsBySpecies.map(item => item.label),  // Nombres de especies
        datasets: [{
            data: plantsBySpecies.map(item => item.value), // Cantidades
            backgroundColor: [
                '#4CAF50', '#FF9800', '#2196F3', 
                '#9C27B0', '#F44336', '#00BCD4'
            ],
            borderWidth: 0,
        }]
    },
    options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: {
            legend: {
                position: 'right',  // ← Leyenda a la derecha
                labels: { boxWidth: 12, padding: 12, font: { size: 11 } }
            }
        },
        cutout: '65%'  // ← Qué tan grande es el agujero central
    }
});
```

```
       ╭──────────────╮
      ╱  Rosácea 22%   ╲
     │   🟢             │
     │                  │ ← Agujero (cutout 65%)
     │   🟠  Cactácea  │
      ╲  🟣 Orquídea  ╱
       ╰──────────────╯
```

### 5.2 Gráfico de Barra — Nivel de Inventario

```javascript
const inventorySummary = <?= json_encode($inventorySummary) ?>;

new Chart(document.getElementById('chartInventorySummary'), {
    type: 'bar',
    data: {
        labels: inventorySummary.map(item => item.label),
        datasets: [{
            label: 'Lotes',
            data: inventorySummary.map(item => item.value),
            backgroundColor: ['#F44336', '#FF9800', '#FFC107', '#4CAF50'],
            // Rojo = Sin stock, Naranja = Bajo, Amarillo = Medio, Verde = Alto
            borderRadius: 6,  // ← Bordes redondeados en las barras
        }]
    },
    options: {
        indexAxis: 'y',  // ← Barras HORIZONTALES (no verticales)
        responsive: true,
        maintainAspectRatio: false,
        scales: {
            x: { grid: { display: false } },
            y: { grid: { display: false } }
        },
        plugins: { legend: { display: false } }
    }
});
```

```
Sin stock ████  2
Bajo     ██████████  5
Medio    ████████████████  8
Alto     ████████████████████████  12
         ← Cada █ es un lote
```

---

## 6. Componentes del Dashboard uno por uno

### 6.1 Welcome Banner (arriba de todo)
- Gradiente verde-dorado con fondo decorativo
- Avatar del usuario (imagen o inicial)
- Fecha actual
- Conteo total de registros en el sistema
- Contador de alertas (si hay)
- Contador de tareas pendientes (si hay)

### 6.2 Quick Actions (7 botones)
Accesos directos a: Nueva Planta, Nuevo Lote, Nuevo Insumo, Nuevo Cliente, Nueva Tarea, Nueva Venta, Reportes.

### 6.3 KPI Cards (16 tarjetas)
Organizadas en 4 secciones con divisores:
- **Producción**: Plantas, Especies, Lotes, Tareas Pendientes
- **Inventario**: Insumos, Herramientas, Stock General (con alertas)
- **Comercial**: Clientes, Ventas (cantidad + Bs.), Compras (cantidad + Bs.), Cuentas por Cobrar
- **Personal**: Trabajadores, Precios Vigentes, Ornatos, Mermas

### 6.4 Gráficos (2)
- **Dona**: Plantas por especie (top 10)
- **Barras horizontales**: Nivel de inventario (Sin stock, Bajo, Medio, Alto)

### 6.5 Actividad Reciente (feed)
```php
<?php foreach ($recentActivity as $activity): ?>
<div class="activity-item">
    <div class="activity-icon <?= getActivityClass($activity['accion']) ?>">
        <i class="<?= getActivityIcon($activity['accion']) ?>"></i>
    </div>
    <div class="activity-content">
        <strong><?= htmlspecialchars($activity['nombre_usuario']) ?></strong>
        <?= getActionLabel($activity['accion']) ?>
        en <?= $activity['tabla_afectada'] ?>
        <div class="activity-time"><?= timeAgo($activity['fecha_accion']) ?></div>
    </div>
</div>
<?php endforeach; ?>
```

**Colores por tipo de acción:**
| Acción | Icono | Color |
|--------|-------|-------|
| CREATE | `fa-plus-circle` | Verde |
| UPDATE | `fa-pen` | Azul |
| DELETE | `fa-trash` | Rojo |
| LOGIN | `fa-sign-in-alt` | Dorado |
| LOGOUT | `fa-sign-out-alt` | Gris |

### 6.6 Tareas Pendientes (widget)
```php
<?php foreach ($pendingTasks as $task): ?>
<div class="task-item">
    <div class="task-status" style="background: <?= getStatusColor($task['estatus_tarea']) ?>"></div>
    <div class="task-info">
        <div class="task-name"><?= htmlspecialchars($task['nombre_tarea']) ?></div>
        <div class="task-meta">
            <?= htmlspecialchars($task['nombre_trabajador']) ?>
            · Vence: <?= date('d/m/Y', strtotime($task['fecha_cumplimiento'])) ?>
        </div>
    </div>
    <span class="task-priority-badge bg-warning">
        <?= ucfirst($task['estatus_tarea']) ?>
    </span>
</div>
<?php endforeach; ?>
```

### 6.7 Alertas de Stock (sidebar right)
Lista de lotes e insumos con stock por debajo del mínimo. Cada alerta tiene un color según gravedad:
- **Rojo**: stock = 0
- **Naranja**: stock < 10
- **Amarillo**: stock < 20

---

## 7. CSS del Dashboard — Variables y Sistema de Diseño

El dashboard usa **CSS personalizado** (no Bootstrap para los componentes internos):

```css
:root {
    /* Colores */
    --color-primary: #1b5e20;
    --color-primary-dark: #144a18;
    --color-secondary: #4CAF50;
    --color-accent: #e5a835;
    
    /* Espaciado */
    --space-1: 0.25rem;
    --space-8: 2rem;
    
    /* Bordes */
    --radius-lg: 0.75rem;
    --radius-xl: 1rem;
    --radius-full: 9999px;
    
    /* Sombras */
    --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
    --shadow-lg: 0 10px 25px rgba(0,0,0,0.1);
    
    /* Transiciones */
    --transition-fast: 0.12s ease;
    --transition-normal: 0.2s ease;
}
```

**Animaciones:**
```css
.kpi-card:hover {
    transform: translateY(-3px);  /* La tarjeta flota */
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);
}

.quick-action-btn:hover {
    transform: translateY(-1px);
    background: var(--color-gray-100);
}

.plant-thumb:hover {
    transform: scale(1.1);  /* Zoom en imágenes */
}
```

---

## 8. Manejo de Errores — ¿Qué pasa si algo falla?

Cada función del DashboardController verifica que la vista EXISTE antes de cargarla:

```php
function plants(): void
{
    dashboardCheckPermiso('PLANTAS_VIEW');
    
    // Cargar datos...
    $species = (new Species())->getAll();
    
    // VERIFICAR que la vista existe
    $view = ROOT_PATH . 'app/views/dashboard/plants.php';
    if (!is_file($view)) {            // ← Si no existe el archivo
        http_response_code(500);      // ← Error 500 del servidor
        echo 'Vista de plantas no encontrada.';
        return;                       // ← Detener ejecución aquí
    }
    
    require $view;  // Solo llega aquí si la vista existe
}
```

**¿Por qué es importante?**
Si el archivo `plants.php` no existe y haces `require`, PHP lanza un error fatal y el usuario ve una pantalla en blanco. Con `is_file()` mostramos un mensaje amigable.

---

## 9. Rendimiento — ¿Cómo se cargan 19 consultas sin que sea lento?

1. **Consultas COUNT simples**: La mayoría son `SELECT COUNT(*) FROM tabla` — son ultra rápidas porque MySQL las optimiza
2. **LIMIT en todas**: Las consultas de actividad, alertas y tareas tienen `LIMIT 10` o `LIMIT 6`
3. **try/catch por KPI**: Si una consulta falla, las otras 18 siguen
4. **Sin JOINs complejos en KPIs**: Solo las consultas de gráficos y actividad usan JOIN
5. **La vista usa los datos, no los procesa**: El array `$stats` se pasa directo a la vista, no hay bucles PHP pesados

---

## 10. Resumen: Lo que aprendiste

| Componente | Concepto de programación |
|-----------|-------------------------|
| dashboardCheckPermiso() | Autorización con recarga en tiempo real |
| getStats() | 19 consultas con try/catch individual |
| getRecentActivity() | Consulta a BD secundaria |
| getLowStockLots() | Parámetros con bindValue |
| getPlantsBySpecies() | GROUP BY + LIMIT para gráficos |
| getInventorySummary() | CASE WHEN para clasificar datos |
| Vista index.php | `$var ?? []` valores por defecto |
| Quick Actions | 7 enlaces a rutas del router |
| KPI Cards | 16 tarjetas con hover effects |
| Chart.js doughnut | Gráfico de dona con data directa de SQL |
| Chart.js bar | Barras horizontales con colores por estado |
| is_file() check | Validación de existencia antes de require |

---

> **Siguiente paso:** [[Frontend HTML CSS JS AJAX]] — más sobre Chart.js, DataTables y modales.
