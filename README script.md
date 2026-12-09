# Lenguaje M en el Editor Avanzado: limpieza de ventas (TechStore)

Práctica 2 de Power Query. Se limpia la tabla `ventas_raw` escribiendo el script M directamente en el Editor Avanzado, sin usar los botones de la interfaz. El script completo está en [`script_limpieza.md`](script_limpieza.md).

Pasos del script: `Origen` → `LimpiarEspacios` → `EstandarizarCategoria` → `EliminarPruebas` → `TiparColumnas`. Resultado: 5 filas.

## Preguntas

### 1. Si hubiera usado `Text.Upper` en lugar de `Text.Proper`, ¿qué cambiaría en el filtro de los registros de prueba? ¿Por qué?

El filtro tendría que comparar contra `"PRUEBA"` en lugar de `"Prueba"`. M distingue mayúsculas de minúsculas, así que `"PRUEBA" <> "Prueba"` es verdadero. Si dejara el filtro en `"Prueba"`, ninguna fila se eliminaría y la tabla quedaría con 7 filas, sin ningún error que avise del problema. El valor de comparación del filtro tiene que coincidir con el formato que dejó el paso de estandarización.

### 2. Si llega un registro con la categoría `"prueba "` (con espacio al final), ¿mi script lo elimina?

Sí. En el Paso 2 apliqué `Text.Trim` también a `categoria`, así que `"prueba "` pasa a `"prueba"`, el Paso 3 lo deja en `"Prueba"` y el Paso 4 lo elimina. Si solo hubiera recortado `nombre_producto`, no lo eliminaría: `Text.Proper("prueba ")` da `"Prueba "` (con el espacio), que es distinto de `"Prueba"`. Habría que agregar un `Text.Trim` sobre `categoria` antes de estandarizar (entre el Paso 2 y el Paso 3), o combinarlo con el Paso 3 como `Text.Proper(Text.Trim(_))`.

### 3. ¿Diferencia entre `Text.Trim` y `Text.Clean`?

`Text.Trim` elimina los espacios en blanco solo del inicio y del final del texto; los espacios del medio no se tocan. `Text.Clean` elimina los caracteres de control no imprimibles (por ejemplo saltos de línea o tabulaciones) en cualquier posición del texto, y no quita los espacios comunes. Para datos exportados de sistemas legacy conviene a veces usar los dos: `Text.Trim(Text.Clean(x))`.

### 4. ¿Por qué filtré los registros `"PRUEBA"` después de estandarizar la categoría y no antes?

Porque la comparación en M es sensible a mayúsculas. Con el filtro `[categoria] <> "Prueba"` aplicado antes de estandarizar, `"PRUEBA"` (como viene en los datos) no coincide con `"Prueba"` y no se eliminaría: quedarían las 7 filas. Estandarizar primero reduce todas las variantes (`"prueba"`, `"PRUEBA"`, `"Prueba"`) a un único valor, y así una sola condición alcanza para eliminarlas todas.
