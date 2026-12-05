# Instagram: Material You con color propio — diseño

## Intención

El parche **Theme** de Instagram ya aplica Material You, pero el color siempre sale de la paleta del sistema (`@android:color/system_accent1_*`, `system_neutral1_*`, `system_neutral2_*`). Queremos que el usuario pueda elegir un color propio en los ajustes de Piko. Ese color genera la gama de tonos en lugar de usar la del sistema, sin volver a parchear. Lo piden la issue [crimera/piko#1815](https://github.com/crimera/piko/issues/1815), que sigue abierta, y antes [#642](https://github.com/crimera/piko/issues/642).

## Objetivos

- Añadir en Piko → Apariencia la opción **"Color de Material You"**. Vacía significa "usar el del sistema", que es el comportamiento actual. Un hex `#RRGGBB` significa usar ese color.
- Que el cambio se aplique al momento, recargando la pantalla igual que ya ocurre al activar Material You o AMOLED.
- Que funcione en los tres modos que usan Material You: claro, oscuro y AMOLED + Material You.
- Que funcione en Android 12 o superior, igual que los controles actuales.

## Fuera de alcance (posibles PRs posteriores)

- Android 8–11 con un color elegido al parchear (opción del parche). Necesitaría el generador de tonos también en el módulo `patches`.
- Un modo "solo acento", que cambia el color de botones y enlaces sin teñir los fondos.
- Muestras de color predefinidas o un selector visual. En este PR basta con el campo hex.
- Los colores que la PR #2289 (abierta) lee del sistema en tiempo de ejecución. Si se fusiona antes, habrá que pasar sus lecturas por `SeedPalette`.

## Lo que no debe pasar

- Que cambie algo para quien no rellena el campo: los assets y el flujo actuales tienen que quedar idénticos.
- Que vuelva el SIGBUS de #2211: nunca se reescribe en sitio un `.arsc` que pueda estar mapeado.
- Que algún texto quede ilegible con colores poco saturados (gris, negro o blanco).

## Enfoques considerados

1. **Opción del parche** (color fijo al parchear). Es lo más sencillo, pero cambiar el color obliga a volver a parchear. Se descarta como enfoque principal y queda como posible PR para Android 8–11.
2. **Capas precompiladas con valores marcados, rellenados en el móvil (elegido).** Al parchear se generan copias de las capas de Material You. En ellas, cada referencia `@android:color/system_<familia>_<tono>` se sustituye por un color literal "centinela" que codifica la familia y el tono. En el móvil se calcula la paleta a partir del color elegido. Después se reescriben esos 4 bytes en una copia del `.arsc` y se carga con `ResourcesProvider.loadFromTable`, el mismo mecanismo de hoy.
3. **Generar el `.arsc` entero en el móvil**, con ARSCLib o con la API oculta `RemoteViews.ColorResources`. Se descarta: añade una dependencia pesada o una API oculta con restricciones.

## Diseño

- **Paleta.** Se incorpora un subconjunto Java de *material-color-utilities* (Apache-2.0: `Hct`, `Cam16`, `ViewingConditions`, `HctSolver`, `ColorUtils`, `MathUtils`, `TonalPalette`) y se usan las cromas de *TonalSpot*: accent1 36, accent2 16, accent3 24 con el matiz desplazado +60°, neutral1 6 y neutral2 8. El tono de Android `N` se corresponde con un tono HCT así: 0→100, 10→99, 50→95, 100→90, 200→80, 300→70, 400→60, 500→50, 600→40, 700→30, 800→20, 900→10, 1000→0.
- **Centinela.** El valor ARGB es `0x015A0000 | (familia << 8) | índiceTono`, con familia de 0 a 4 en el orden accent1, accent2, accent3, neutral1, neutral2, y el índice según la lista anterior. Las capas actuales solo contienen literales con alfa `ff`, así que no hay colisión.
- **Assets nuevos:** `assets/piko/material_you_light_seed.arsc`, `material_you_dark_seed.arsc` y `amoled_material_you_seed.arsc`. Salen de los mismos valores que las capas actuales, pero con centinelas y sin el bucket `v34`. Las claves `v31` ya cubren los interruptores mediante los alias.
- **En el móvil**, si hay un color elegido, `MaterialYouThemeAPI31` sustituye los cargadores de `MATERIAL_YOU_LIGHT`, `MATERIAL_YOU_DARK` y `AMOLED_MATERIAL_YOU` por versiones generadas desde esos assets. Cada versión se guarda en un archivo propio por color (`piko-<modo>-seed-<rrggbb>.arsc`), escrito con temporal + rename. Los archivos de colores anteriores se borran con unlink, que es seguro aunque estén mapeados. Los cargadores retirados se siguen quitando de los `Resources` que los tengan.
- **Ajuste:** `StringSetting("material_you_seed_color", "")`. Se acepta `#RRGGBB` o `RRGGBB`, sin distinguir mayúsculas; cualquier otra cosa se rechaza. Se guarda en minúsculas y sin `#`.

## Lo que queda a criterio de quien lo implemente

La forma exacta del widget de preferencias (diálogo de texto que imite `EditTextPref`), el texto del resumen y el orden dentro de la sección Apariencia.
