# Script de limpieza en M: ventas_raw (TechStore)

Script escrito a mano en el Editor Avanzado de Power BI Desktop. El resultado esperado es una tabla de 5 filas, sin espacios sobrantes, con categorías en Title Case y tipos correctos.

```m
let
    // Paso 1: Fuente de datos original (tabla cargada con Especificar datos). No modificar este paso.
    Origen = Table.FromRows(
        {
            {1, " Laptop Pro 15 ",   "Computación", 1200.00, "2024-01-05"},
            {2, "Mouse Inalámbrico", "accesorios",    28.00, "2024-01-08"},
            {3, " Teclado Mecánico", "PRUEBA",        95.00, "2024-01-12"},
            {4, "Monitor 4K ",       "computación",  450.00, "2024-02-03"},
            {5, " Auriculares BT",   "Audio",        120.00, "2024-02-10"},
            {6, "SSD Externo 1TB ",  "PRUEBA",       130.00, "2024-03-05"},
            {7, "Webcam HD",         "Accesorios",    85.00, "2024-03-12"}
        },
        {"id_venta", "nombre_producto", "categoria", "precio", "fecha_venta"}
    ),

    // Paso 2: Eliminar espacios al inicio y al final con Text.Trim.
    // Se aplica a nombre_producto (pedido) y también a categoria, para que un
    // valor como "prueba " (con espacio) no se escape del filtro del Paso 4.
    LimpiarEspacios = Table.TransformColumns(
        Origen,
        {{"nombre_producto", Text.Trim, type text}, {"categoria", Text.Trim, type text}}
    ),

    // Paso 3: Estandarizar categoria a Title Case con Text.Proper, para unificar
    // "computación", "COMPUTACIÓN" y "Computación" en un solo valor ("Computación").
    EstandarizarCategoria = Table.TransformColumns(
        LimpiarEspacios,
        {{"categoria", Text.Proper, type text}}
    ),

    // Paso 4: Eliminar registros de prueba. Se hace DESPUÉS del Paso 3 porque M distingue
    // mayúsculas de minúsculas: recién ahora "PRUEBA" y "prueba" pasaron a ser "Prueba".
    EliminarPruebas = Table.SelectRows(EstandarizarCategoria, each [categoria] <> "Prueba"),

    // Paso 5: Definir los tipos de datos correctos. Se usa la cultura "en-US" para que
    // precio (1200.00) y fecha (2024-01-05) se interpreten igual en cualquier configuración regional.
    TiparColumnas = Table.TransformColumnTypes(
        EliminarPruebas,
        {
            {"id_venta", Int64.Type},
            {"nombre_producto", type text},
            {"categoria", type text},
            {"precio", type number},
            {"fecha_venta", type date}
        },
        "en-US"
    )
in
    TiparColumnas
```

## Resultado esperado

| id_venta | nombre_producto | categoria | precio | fecha_venta |
|---|---|---|---|---|
| 1 | Laptop Pro 15 | Computación | 1200 | 2024-01-05 |
| 2 | Mouse Inalámbrico | Accesorios | 28 | 2024-01-08 |
| 4 | Monitor 4K | Computación | 450 | 2024-02-03 |
| 5 | Auriculares BT | Audio | 120 | 2024-02-10 |
| 7 | Webcam HD | Accesorios | 85 | 2024-03-12 |

Nota: en tu Power BI, el paso `Origen` lo genera Especificar datos (suele verse como `Table.FromRows(Json.Document(Binary.Decode(...)))`). Dejá el tuyo tal cual y pegá debajo solo los pasos 2 a 5, referenciando `Origen`.
