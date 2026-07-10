# Programación Orientada a Objetos en PHP (con SYSINECOLARA)

> **Objetivo:** Entender POO en PHP usando los modelos, interfaces y la clase Database del proyecto.

---

## 1. ¿Qué es POO?

En lugar de tener funciones sueltas y variables globales, agrupamos **datos + funciones** en unidades llamadas **clases**. Una clase es como un molde; un **objeto** es la galleta hecha con ese molde.

---

## 2. Clases y Objetos

### Código real de `Plant.php`:
```php
<?php
namespace SysInescolara\models;

use SysInescolara\core\Database;

class Plant extends Database
{
    // Propiedades (no hay en este caso, se heredan)

    // Métodos (funciones dentro de la clase)
    public function getAll(): array { ... }
    public function getById(int $id): ?array { ... }
    public function add(string $nombreComun, ...) { ... }
}
```

### Cómo se usa (en el controlador):
```php
// En PlantasController.php:
$plant = new Plant();           // Crear objeto (instanciar)
$data = $plant->getAll();      // Llamar método del objeto
$plant->add('Rosa', 'Rosa gallica'); // Llamar con parámetros
```

> **Analogía:** `Plant` es el molde de una galleta. `new Plant()` hornea una galleta. `$plant->getAll()` usa esa galleta.

---

## 3. Herencia (extends)

Una clase puede **heredar** de otra. La clase hija tiene todo lo de la clase padre, más lo suyo.

### Código real de `Database.php` (la clase padre):
```php
<?php
namespace SysInescolara\core;

use PDO;

abstract class Database extends PDO  // Database HEREDA de PDO
{
    protected $db;  // Propiedad: la conexión a BD

    public function __construct($connection = 'default')
    {
        // Conecta a MySQL usando PDO
        $this->db = new PDO($dsn, $username, $password, $options);
    }

    // loadEnv() es un método privado que busca .env
}
```

### Código real de `Plant.php` (la clase hija):
```php
class Plant extends Database  // Plant HEREDA de Database
{
    public function __construct()
    {
        parent::__construct();  // Llama al constructor de Database
        // ¡Ahora $this->db está disponible!
    }

    public function getAll(): array
    {
        $stmt = $this->db->query("SELECT * FROM plantas");
        return $stmt->fetchAll();
    }
}
```

**Jerarquía de herencia en SYSINECOLARA:**
```
PDO (PHP nativo)
  └── Database (conexión + .env)
        ├── Plant (CRUD plantas)
        ├── Batch (CRUD lotes)
        ├── Species (CRUD especies)
        ├── Purchase (CRUD compras + transacciones)
        ├── User (CRUD usuarios en BD Seguridad)
        ├── AuditLog (CRUD auditoría)
        ├── ... 30 modelos más
        └── DashboardData (KPIs + ambas BD)
```

> **Importante:** `Database` es `abstract` — no se puede crear un objeto `new Database()`. Solo sirve para que otros hereden de ella.

---

## 4. Interfaces (Contratos)

Una interfaz es un **contrato**. Si una clase implementa una interfaz, OBLIGATORIAMENTE debe tener todos los métodos que la interfaz declara.

### `ReadableInterface.php`:
```php
<?php
namespace SysInescolara\interfaces;

interface ReadableInterface
{
    public function getAll(): array;       // Obligatorio
    public function getById(int $id): ?array;  // Obligatorio
}
```

### `DeletableInterface.php`:
```php
<?php
namespace SysInescolara\interfaces;

interface DeletableInterface
{
    public function delete(int $id): bool;   // Obligatorio
    public function exists(int $id): bool;   // Obligatorio
}
```

### Cómo se usan:
```php
// Plant.php:
class Plant extends Database implements ReadableInterface, DeletableInterface
{
    public function getAll(): array { /* ... */ }
    public function getById(int $id): ?array { /* ... */ }
    public function delete(int $id): bool { /* ... */ }
    public function exists(int $id): bool { /* ... */ }
}
```

**¿Qué pasa si una clase no implementa todos los métodos?**
PHP lanza un ERROR FATAL. El programa se rompe.

**¿Por qué usar interfaces?**
- Garantizan que todos los modelos tengan los mismos métodos
- Puedes escribir código que funcione con "cualquier cosa que sea Readable"
- Documentan qué puede hacer una clase

---

## 5. Namespaces

Los namespaces evitan colisiones de nombres. Dos clases pueden llamarse igual si están en namespaces diferentes.

```php
<?php
namespace SysInescolara\models;  // ← Esto es el namespace

class Plant extends Database { ... }

// Para usar esta clase en otro archivo:
use SysInescolara\models\Plant;
// O:
$plant = new \SysInescolara\models\Plant();
```

**Estructura de namespaces en SYSINECOLARA:**
```
SysInescolara\
  ├── controllers\  (FrontController, otros...)
  ├── models\       (Plant, Batch, User, etc.)
  ├── core\         (Database)
  ├── interfaces\   (ReadableInterface, DeletableInterface)
  └── helpers\      (Validation)
```

**Importante:** Los controladores NO usan namespace (son funciones globales). Solo FrontController tiene namespace.

---

## 6. PDO (PHP Data Objects)

PDO es la forma segura de conectarse a bases de datos en PHP. SYSINECOLARA extiende PDO directamente.

### Conectar (en `Database.php`):
```php
$this->db = new PDO(
    'mysql:host=localhost;port=3306;dbname=sysinescolara;charset=utf8mb4',
    'root',
    '',
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,    // Lanza excepciones en errores
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC, // Resultados como array asociativo
        PDO::ATTR_EMULATE_PREPARES => false,              // Consultas preparadas reales
    ]
);
```

### Consultas preparadas (SEGURAS) — `Plant.php`:
```php
// Con parámetros nombrados (:nombre):
$stmt = $this->db->prepare(
    "INSERT INTO plantas (nombre_comun, nombre_tecnico, id_especie, imagen)
     VALUES (:nombre_comun, :nombre_tecnico, :id_especie, :imagen)"
);
$stmt->execute([
    ':nombre_comun' => $nombreComun,
    ':nombre_tecnico' => $nombreTecnico,
    ':id_especie' => $especieId,
    ':imagen' => $imagen,
]);
```

### Consultas con parámetros posicionales (?) — `Purchase.php`:
```php
$stmt = $this->db->prepare(
    "INSERT INTO compra_detalle (id_compra, id_insumo, cantidad, costo_unitario, subtotal)
     VALUES (?, ?, ?, ?, ?)"
);
$stmt->execute([
    $idCompra,
    $item['id_insumo'],
    $item['cantidad'],
    $item['costo_unitario'],
    $item['subtotal'],
]);
```

> **¿Por qué usar prepared statements?** Por seguridad. Nunca concatenes variables en SQL:
> ```php
> // ❌ MALO (SQL injection):
> $sql = "SELECT * FROM plantas WHERE id = " . $_GET['id'];
>
> // ✅ BUENO (seguro):
> $stmt = $db->prepare("SELECT * FROM plantas WHERE id = :id");
> $stmt->execute([':id' => $_GET['id']]);
> ```

### fetch vs fetchAll:
```php
// Una sola fila:
$planta = $stmt->fetch(PDO::FETCH_ASSOC);
// Retorna: ['id' => 1, 'nombre_comun' => 'Rosa', ...] O null

// Todas las filas:
$plantas = $stmt->fetchAll(PDO::FETCH_ASSOC);
// Retorna: [['id' => 1, ...], ['id' => 2, ...], ...]
```

---

## 7. Transacciones (beginTransaction/commit/rollback)

Cuando una operación afecta varias tablas, usamos transacciones. O TODO se guarda, o NADA.

### Patrón real de `Purchase.php`:
```php
public function iniciarTransaccion(): bool
{
    return $this->db->beginTransaction();
}

public function confirmarTransaccion(): bool
{
    return $this->db->commit();
}

public function revertirTransaccion(): bool
{
    return $this->db->rollBack();
}

public function crearCompraConDetalles($data)
{
    $this->iniciarTransaccion();
    try {
        // PASO 1: Insertar cabecera de compra
        $stmt = $this->db->prepare("INSERT INTO compra (...) VALUES (...)");
        $stmt->execute($data);
        $idCompra = $this->db->lastInsertId();  // ← Capturar ANTES de commit

        // PASO 2: Insertar cada detalle
        foreach ($data['items'] as $item) {
            $stmt = $this->db->prepare("INSERT INTO compra_detalle (...) VALUES (...)");
            $stmt->execute([...]);
        }

        // PASO 3: Si todo salió bien, CONFIRMAR
        $this->confirmarTransaccion();
        return $idCompra;

    } catch (\Exception $e) {
        // Si algo falló, REVERTIR TODO
        $this->revertirTransaccion();
        throw $e;  // Relanzar la excepción para que el controlador la maneje
    }
}
```

**¿Qué pasa si no usamos transacciones?**
Si el PASO 1 funciona pero el PASO 2 falla, te queda una compra sin detalles — datos inconsistentes.

> **⚠️ Bug importante:** `PDO::lastInsertId()` retorna `'0'` DESPUÉS de `commit()` en transacciones multi-sentencia. Siempre captura el ID **ANTES** de hacer commit.

---

## 8. Métodos Estáticos (::)

Los métodos estáticos se llaman **sin crear un objeto**:

```php
// En AuditLog.php:
public static function record(string $action, string $table, ...): void
{
    $log = new self();  // self() = new AuditLog()
    $log->log(...);
}

// Cómo se usa (en cualquier controlador):
AuditLog::record('CREATE', 'plantas', $newId, null, $data);
//                  ^^^^  ^^^^^^^^
//                  No necesitas: $log = new AuditLog();
//                  Llamas directamente: AuditLog::record()
```

**¿Cuándo usar estático vs normal?**
- **Estático** (`::`): Utilidades, métodos que no necesitan estado (ej: registrar auditoría)
- **Normal** (`->`): Cuando necesitas un objeto con su propia conexión/estado (ej: `$plant->getAll()`)

---

## 9. Clases Abstractas

Una clase `abstract` NO se puede instanciar directamente. Solo sirve para que otras hereden.

```php
abstract class Database extends PDO
{
    // No puedes hacer: $db = new Database();
    // Solo: class Plant extends Database { ... }
    // Luego: $p = new Plant();
}
```

**¿Por qué `Database` es abstract?**
Porque no tiene sentido tener una "conexión a BD sola". Siempre la usas dentro de un modelo específico (Plant, User, etc.).

---

## 10. Resumen Visual de la POO en SYSINECOLARA

```
                ┌─────────────────────────────┐
                │        PDO (PHP nativo)       │
                │  query(), prepare(), execute() │
                └─────────────┬───────────────┘
                              │ extends
                ┌─────────────▼───────────────┐
                │       Database (abstract)     │
                │  Conexión MySQL, loadEnv()    │
                └─────────────┬───────────────┘
                              │ extends (30+ clases)
        ┌─────────────┬───────┴───────┬─────────────┐
        │             │               │             │
   ┌────▼────┐  ┌────▼────┐    ┌────▼────┐   ┌────▼────┐
   │  Plant  │  │  Batch  │    │  User   │   │ Purchase│
   │implements│  │implements│   │(seguridad)│  │implements│
   │ Readable │  │Readable │   └─────────┘   │ Readable │
   │ Deletable│  │Deletable│                  │ Deletable│
   └─────────┘  └─────────┘                  └──────────┘
```

---

> **Siguiente paso:** [[Base de Datos y SQL]] — consultas SQL, JOINs, transacciones y soft delete.
