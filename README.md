# SistemaGesti-nHospitalaria_API
Sistema de Gestión Hospitalaria API para el diplomado de Desarrollo de sistemas empresariales en .NET
---

## 1. Conceptos Clave del Dominio

La arquitectura de la API se basa en tres entidades principales que modelan el dominio del inventario:

### A. Catálogo de Ítems (TPH)

El catálogo de productos se construye usando una estrategia de **Tabla por Jerarquía (TPH)**.

* `Item` (Clase Base): Contiene todas las propiedades compartidas (ID, Nombre Comercial, Descripción, TieneCaducidad).
* `Medicamento` (Hereda de Item): Añade propiedades específicas como `Principio_activo`, `Dosis`, `Forma_farmaceutica`.
* `Insumo` (Hereda de Item): Añade propiedades específicas como `Material`, `Uso`, `Esteril`.

Una sola tabla `Items` en la base de datos almacena todos los artículos, usando una columna "Discriminador" para identificar si la fila es un `MEDICAMENTO` o un `INSUMO`.

### B. Inventario (El Stock)

* `InventarioRegistro`: Representa el **stock físico actual**. Es la "foto" del inventario.
* Cada registro es una combinación única de un `Item` + un `Numero_lote`.
* Esta entidad responde a la pregunta: *¿Cuánto tengo de qué y dónde está?*

### C. Movimientos (El Kardex)

* `InventarioMovimiento`: Es el **historial de transacciones** inmutable. Es la "película" de cómo ha cambiado el stock.
* Esta entidad responde a la pregunta: *¿Cómo llegamos a este nivel de stock?*
* Los movimientos son de solo lectura y se crean como consecuencia de una acción de negocio (entrada, salida, ajuste).

## 2. Lógica de Negocio Principal

El núcleo de la API es la **separación entre el Stock y los Movimientos**. La API garantiza la integridad de los datos siguiendo esta regla:

> **El `InventarioRegistro` (Stock) nunca se modifica directamente. Su valor de `Cantidad_stock` es siempre el resultado de la suma de sus `InventarioMovimiento` (Movimientos).**

### Transacción de Entrada de Inventario

La lógica de negocio más importante ocurre al registrar una entrada de productos. Cuando la API recibe una solicitud `POST /api/inventario/entradas`, ejecuta la siguiente transacción:

1.  Recibe un "maestro" (datos de la factura, proveedor) y un "detalle" (lista de ítems, lotes, cantidades).
2.  Inicia una **Transacción de Base de Datos**.
3.  Para cada ítem en el detalle:
    a.  Busca un `InventarioRegistro` que coincida con `Id_item` y `Numero_lote`.
    b.  **Si no existe:** Crea un nuevo `InventarioRegistro` con la cantidad recibida.
    c.  **Si ya existe:** Actualiza la `Cantidad_stock` de ese registro (sumando la cantidad recibida).
    d.  Crea un nuevo `InventarioMovimiento` (ej. `Tipo_movimiento = Entrada`) que documenta esta transacción específica, vinculándolo al `Id_registro` correspondiente.
4.  Si todas las operaciones son exitosas, hace `Commit` a la transacción.
5.  Si alguna operación falla, hace `Rollback` de todos los cambios, asegurando que el inventario nunca quede en un estado inconsistente.

## 3. Endpoints de la API (Simulados)

A continuación se documentan los endpoints principales de la API.

---

### Gestión de Catálogo

#### `GET /api/items`

Obtiene una lista paginada de todos los artículos (medicamentos e insumos) en el catálogo. Admite filtros.

* **Query Params (Filtros):**
    * `filtro.nombreLike` (string)
    * `filtro.tieneCaducidad` (bool)
    * `filtro.tipoItem` (string: "MEDICAMENTO" o "INSUMO")

#### `POST /api/medicamentos`

Crea un nuevo artículo de tipo `Medicamento` en el catálogo.

* **Payload (JSON):**
    ```json
    {
      "principio_activo": "Paracetamol",
      "efecto_farmacologico": "Analgésico",
      "dosis": "500 mg",
      "forma_farmaceutica": "Tableta",
      "via_administracion": "Oral",
      "nombre_comercial": "Tempra",
      "cantidad_paquete": 20,
      "descripcion": "Caja con 20 tabletas",
      "tiene_caducidad": true
    }
    ```

---

### Gestión de Inventario

#### `GET /api/inventario/stock`

Obtiene el estado actual del stock (la lista de `InventarioRegistro`).

* **Respuesta (JSON):**
    ```json
    [
      {
        "id_registro": 1,
        "id_item": 101,
        "item": {
          "nombre_comercial": "Tempra"
        },
        "numero_lote": "LOTE-A123",
        "fecha_caducidad": "2026-10-01",
        "cantidad_stock": 500,
        "ubicacion": "Almacén General"
      },
      ...
    ]
    ```

#### `POST /api/inventario/entradas`

Registra una nueva entrada de productos al inventario. Este es el endpoint de transacción principal.

* **Payload (JSON Maestro-Detalle):**
    ```json
    {
      "fechaEntrada": "2025-11-12",
      "numeroFactura": "FACT-9876",
      "observaciones": "Entrada de proveedor Farmacos S.A.",
      "detalles": [
        {
          "itemId": 101,
          "cantidad": 300,
          "numeroLote": "LOTE-B456",
          "fechaCaducidad": "2027-05-01"
        },
        {
          "itemId": 205,
          "cantidad": 1000,
          "numeroLote": "LOTE-C789",
          "fechaCaducidad": "2026-11-01"
        }
      ]
    }
    ```

#### `GET /api/inventario/kardex`

Obtiene el historial de movimientos (Kardex). Es ideal para auditoría y trazabilidad.

* **Query Params (Filtros):**
    * `filtro.idRegistro` (int): Para ver el historial de un lote/item específico.
    * `filtro.itemNombreLike` (string)
    * `filtro.tipoMovimiento` (string: "Entrada", "Salida", etc.)
    * `filtro.fechaDesde` / `filtro.fechaHasta` (date)

* **Respuesta (JSON):**
    ```json
    [
      {
        "id_movimiento": 1,
        "id_registro": 1,
        "inventarioRegistro": {
          "item": { "nombre_comercial": "Tempra" },
          "numero_lote": "LOTE-A123"
        },
        "tipo_movimiento": "Entrada",
        "cantidad": 500,
        "fecha_movimiento": "2025-11-10T10:30:00"
      },
      ...
    ]
    ```
