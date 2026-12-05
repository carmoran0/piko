# Instagram: Material You con color propio — plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Objetivo:** que el usuario elija en los ajustes de Piko un color con el que se genere la paleta de Material You de Instagram, en lugar de usar la del sistema (Android 12 o superior).

**Arquitectura:** al parchear se generan copias de las capas `.arsc` de Material You, con colores "centinela" en lugar de referencias `@android:color/system_*`. En el móvil se calcula la paleta tonal del color elegido, se sustituyen los centinelas en una copia del archivo y se carga con el mismo `ResourcesLoader` que ya se usa hoy.

**Stack:** Kotlin (patches, Morphe Patcher 2.8, ARSCLib `XMLTableBlockEncoder`), Java (extensión, minSdk 26, la funcionalidad requiere API 31), JUnit 4 y Robolectric 4.17.

**Spec:** `docs/superpowers/specs/2026-12-05-instagram-material-you-seed-color-design.md`

## Restricciones globales

- Base: rama `dev` de crimera/piko (v3.12.0-dev.8). La PR se abre contra `crimera:dev`.
- Para compilar hacen falta `GITHUB_ACTOR` y `GITHUB_TOKEN` con permiso `read:packages`, porque las dependencias están en GitHub Packages.
- Con el campo de color vacío no cambia nada: los assets actuales (`material_you_light.arsc`, `material_you_dark.arsc`, `amoled.arsc`, `amoled_material_you.arsc`) y su flujo quedan intactos.
- Nunca se trunca ni se reescribe en sitio un `.arsc` en `codeCacheDir`. Se escribe un temporal y se hace rename (#2213).
- Centinela: `0x015A0000 | (family << 8) | shadeIndex`. Familias en orden `ACCENT1=0, ACCENT2=1, ACCENT3=2, NEUTRAL1=3, NEUTRAL2=4`. Tonos de Android `{0,10,50,100,200,300,400,500,600,700,800,900,1000}` (el índice es la posición) que se corresponden con los tonos HCT `{100,99,95,90,80,70,60,50,40,30,20,10,0}`.
- Cromas TonalSpot: accent1 36, accent2 16, accent3 24 (matiz +60°), neutral1 6, neutral2 8.
- Ajuste: clave `material_you_seed_color`, por defecto `""`. Formato guardado: 6 dígitos hex en minúsculas, sin `#`.
- Los archivos nuevos llevan la cabecera GPLv3 de piko, salvo los de material-color-utilities, que conservan su cabecera Apache-2.0. Hay que añadir la atribución en `NOTICE`.
- Los textos nuevos van solo en `patches/src/main/resources/addresources/values/instagram/strings.xml`. Las traducciones llegan por Crowdin.

## Puntos de revisión

1. **Color elegido con Material You apagado:** no debe cambiar nada. Si después se enciende Material You, se usa el color guardado. Se comprueba con un test en la tarea 5 (`seedIgnoredWhenMaterialYouOff`).
2. **AMOLED + Material You con color:** el fondo sigue siendo `#000000` y los acentos salen del color elegido. Los centinelas no deben tocar los literales negros. Se comprueba en la tarea 2 (`amoledSeedKeepsPureBlackLiterals`).
3. **Cambiar el color mientras otro proceso (`:fbns`) tiene mapeado el archivo anterior:** no debe haber SIGBUS. Cada color usa un archivo distinto y los antiguos se borran con unlink. Se comprueba en la tarea 4 (`staleSeedFilesExcludeCurrent`).
4. **Entradas no válidas** (`"red"`, `"#12345"`, `"#80ff0000"`, `" #FF0000 "`): las tres primeras se rechazan y la cuarta se acepta tras recortar espacios. Se comprueba en la tarea 5.
5. **Colores apagados** (`#808080`, `#000000`, `#ffffff`): la paleta no debe tener NaN, cada tono debe tener su luminosidad y el texto debe seguir siendo legible. Se comprueba en la tarea 1.

---

### Tarea 1: Generador de paleta tonal

**Archivos:**
- Crear: `extensions/instagram/src/main/java/app/morphe/extension/instagram/theme/mcu/{Hct,Cam16,ViewingConditions,HctSolver,ColorUtils,MathUtils,TonalPalette}.java`, copiados de `material-foundation/material-color-utilities` (`java/`). Se cambia el paquete a `app.morphe.extension.instagram.theme.mcu` y se quitan las anotaciones `@CanIgnoreReturnValue` y otras de errorprone.
- Crear: `extensions/instagram/src/main/java/app/morphe/extension/instagram/theme/SeedPalette.java`
- Modificar: `NOTICE` (atribución de material-color-utilities con Apache-2.0)
- Test: `extensions/instagram/src/test/java/app/morphe/extension/instagram/theme/SeedPaletteTest.java`

**Interfaces producidas:**
- `public enum SeedPalette.Family { ACCENT1, ACCENT2, ACCENT3, NEUTRAL1, NEUTRAL2 }`
- `public static final int[] SeedPalette.SHADES` con los 13 tonos de Android
- `public static int SeedPalette.color(int seedArgb, Family family, int shade)`: lanza `IllegalArgumentException` si el tono no está en `SHADES`
- `public static int SeedPalette.sentinel(Family family, int shade)`
- `public static boolean SeedPalette.isSentinel(int argb)`, que comprueba `(argb >>> 16) == 0x015A`
- `public static int SeedPalette.resolveSentinel(int seedArgb, int sentinel)`

- [ ] **Paso 1: escribir los tests que fallan**

```java
@Test public void shadeMapsToHctTone() {          // L* ≈ tono HCT con margen de 1.0
    int c = SeedPalette.color(0xff4285f4, Family.ACCENT1, 600);
    assertEquals(40.0, ColorUtils.lstarFromArgb(c), 1.0);
}
@Test public void accentKeepsSeedHue() {           // matiz de accent1 600 a ±3° del color elegido
    assertEquals(Hct.fromInt(0xff4285f4).getHue(),
                 Hct.fromInt(SeedPalette.color(0xff4285f4, Family.ACCENT1, 600)).getHue(), 3.0);
}
@Test public void accent3RotatesHue60() { /* |Δmatiz − 60| ≤ 3, con 0xff4285f4 */ }
@Test public void extremesAreOpaqueWhiteAndBlack() {
    assertEquals(0xffffffff, SeedPalette.color(0xff4285f4, Family.NEUTRAL1, 0));
    assertEquals(0xff000000, SeedPalette.color(0xff4285f4, Family.NEUTRAL1, 1000));
}
@Test public void lowChromaSeedsProduceValidPalettes() {
    for (int seed : new int[]{0xff808080, 0xff000000, 0xffffffff})
        for (Family f : Family.values())
            for (int s : SeedPalette.SHADES) {
                int c = SeedPalette.color(seed, f, s);
                assertEquals(0xff, c >>> 24);
                assertFalse(Double.isNaN(ColorUtils.lstarFromArgb(c)));
            }
}
@Test public void sentinelRoundTrip() {
    int s = SeedPalette.sentinel(Family.ACCENT1, 600);
    assertEquals(0x015A0008, s);
    assertTrue(SeedPalette.isSentinel(s));
    assertFalse(SeedPalette.isSentinel(0xff000000));
    assertEquals(SeedPalette.color(0xff4285f4, Family.ACCENT1, 600),
                 SeedPalette.resolveSentinel(0xff4285f4, s));
}
@Test(expected = IllegalArgumentException.class) public void unknownShadeRejected() {
    SeedPalette.color(0xff4285f4, Family.ACCENT1, 650);
}
```

- [ ] **Paso 2:** `./gradlew :extensions:instagram:testDebugUnitTest --tests '*SeedPaletteTest'`. Resultado esperado: falla al compilar porque `SeedPalette` no existe.
- [ ] **Paso 3:** copiar los archivos de MCU e implementar `SeedPalette`. Usa `TonalPalette.fromHueAndChroma(hue, chroma).tone(hctTone)` con las cromas de las restricciones globales. Para ACCENT3 el matiz es `(hue + 60) % 360`.
- [ ] **Paso 4:** el mismo comando. Resultado esperado: PASS.
- [ ] **Paso 5:** commit `feat(Instagram): Add tonal palette generator for custom Material You colors`.

---

### Tarea 2: Capas con centinelas al parchear

**Archivos:**
- Crear: `patches/src/main/kotlin/app/crimera/patches/instagram/misc/theme/ThemeSeedOverlay.kt`
- Modificar: `patches/src/main/kotlin/app/crimera/patches/instagram/misc/theme/ThemePatch.kt` (llamar a `writeSeedOverlays()` después de `writeAmoledMaterialYouOverlay()`)
- Test: `patches/src/test/kotlin/app/crimera/patches/instagram/misc/theme/ThemeSeedOverlayTest.kt`

**Interfaces:**
- Usa: `materialYouOverlayValues(night: Boolean)` y `amoledMaterialYouOverlayValues()` (en `ThemeResources.kt`), además de `buildThemeOverlayTable(...)` y `supportedOverlayValues(...)` (se hacen `internal` si son `private`).
- Produce: `internal fun seedSentinelHex(value: String): String?`. Por ejemplo, `"@android:color/system_accent1_600"` da `"#015a0008"` y cualquier otro valor da `null`.
- Produce: `internal fun seededOverlayValues(values: OverlayValues): OverlayValues`, que sustituye las referencias en day, night y drawables, y deja `dayApi34` y `nightApi34` en `null`.
- Produce: `internal fun ResourcePatchContext.writeSeedOverlays()`, que escribe `assets/piko/material_you_light_seed.arsc`, `material_you_dark_seed.arsc` y `amoled_material_you_seed.arsc`.

- [ ] **Paso 1: escribir los tests que fallan**

```kotlin
@Test fun mapsSystemShadeToSentinel() {
    assertEquals("#015a0008", seedSentinelHex("@android:color/system_accent1_600"))
    assertEquals("#015a040b", seedSentinelHex("@android:color/system_neutral2_900"))
    assertNull(seedSentinelHex("@android:color/system_primary_dark"))
    assertNull(seedSentinelHex("#ff000000"))
}
@Test fun seededValuesHaveNoSystemShadeRefs() {
    for (night in listOf(false, true)) {
        val v = seededOverlayValues(materialYouOverlayValues(night))
        assertTrue(v.day.values.none { it.startsWith("@android:color/system_") })
        assertNull(v.dayApi34)
        assertEquals(materialYouOverlayValues(night).day.keys, v.day.keys)
    }
}
@Test fun amoledSeedKeepsPureBlackLiterals() {
    val v = seededOverlayValues(amoledMaterialYouOverlayValues())
    assertEquals("#ff000000", v.day["igds_primary_background"])
}
@Test fun sentinelsEncodeAsArgb8InTable() {
    // Construye la tabla con buildThemeOverlayTable a partir de un AndroidManifest.xml y
    // un public.xml mínimos en un directorio temporal, con dos colores: uno con
    // "#015a0008" y otro con "#ff000000". Busca en los bytes el patrón Res_value
    // 08 00 00 1c seguido de 08 00 5a 01 (little-endian) y espera 1 coincidencia.
}
```

- [ ] **Paso 2:** `./gradlew :patches:test --tests '*ThemeSeedOverlayTest'`. Resultado esperado: falla al compilar.
- [ ] **Paso 3:** implementarlo. La expresión regular `@android:color/system_(accent[123]|neutral[12])_(\d+)` lleva la familia a su índice y el tono a su posición en la lista. Las salidas se escriben con `buildThemeOverlayTable(..., values = supportedOverlayValues(seededOverlayValues(...)))`.
- [ ] **Paso 4:** el mismo comando. Resultado esperado: PASS.
- [ ] **Paso 5:** commit `feat(Instagram): Build seed-color theme overlays at patch time`.

---

### Tarea 3: Sustituir centinelas en el `.arsc`

**Archivos:**
- Crear: `extensions/instagram/src/main/java/app/morphe/extension/instagram/theme/SeedOverlayTable.java`
- Test: `extensions/instagram/src/test/java/app/morphe/extension/instagram/theme/SeedOverlayTableTest.java`

**Interfaces:**
- Usa: `SeedPalette.isSentinel` y `SeedPalette.resolveSentinel` (tarea 1).
- Produce: `static byte[] apply(byte[] table, int seedArgb) throws IOException`, que devuelve una copia y lanza una excepción si encuentra 0 centinelas o un centinela con familia o tono fuera de rango.
- Produce: `static int countSentinels(byte[] table)`.

- [ ] **Paso 1: escribir los tests que fallan.** Crea un `byte[]` sintético con dos `Res_value` (`08 00 00 1c` + datos en little-endian): uno con el centinela `0x015A0008` y otro con `0xff000000`.
  - `replacesSentinelWithPaletteColor`: el primero pasa a ser `SeedPalette.color(seed, ACCENT1, 600)` y el segundo queda igual.
  - `leavesInputUntouched`: el array original no cambia.
  - `ignoresSentinelBytesWithOtherType`: los mismos 4 bytes con tipo `0x10` (`TYPE_INT_DEC`) no se tocan.
  - `noSentinelsThrows`: lanza `IOException`.
  - `outOfRangeSentinelThrows`: con `0x015A0520` lanza `IOException`.
- [ ] **Paso 2:** `./gradlew :extensions:instagram:testDebugUnitTest --tests '*SeedOverlayTableTest'`. Resultado esperado: falla al compilar.
- [ ] **Paso 3:** implementar un recorrido lineal con paso de 1 byte que solo encaje con `size==8 && res0==0 && dataType==0x1c`.
- [ ] **Paso 4:** el mismo comando. Resultado esperado: PASS.
- [ ] **Paso 5:** commit `feat(Instagram): Resolve seed color sentinels in theme overlays`.

---

### Tarea 4: Cargar las capas con color en el móvil

**Archivos:**
- Modificar: `extensions/instagram/src/main/java/app/morphe/extension/instagram/theme/MaterialYouThemeAPI31.java`
- Test: `extensions/instagram/src/test/java/app/morphe/extension/instagram/theme/MaterialYouSeedFilesTest.java`

**Interfaces:**
- Usa: `SeedOverlayTable.apply` (tarea 3).
- Produce: `static synchronized boolean setSeedColor(Integer seedArgb)`. Con `null` vuelve a los assets del sistema. Si falla, conserva los cargadores anteriores y devuelve `false`.
- Produce: `static String seedOverlayFileName(String baseName, int seedArgb)`, donde `baseName` es el nombre actual sin `.arsc` (`piko-material-you-light`, `piko-material-you-dark` o `piko-amoled-material-you`). Ejemplo: `piko-material-you-light-seed-4285f4.arsc`.
- Produce: `static List<String> staleSeedFiles(String[] existing, Integer currentSeed)`, que devuelve los nombres `piko-*-seed-*.arsc` que no corresponden al color actual.
- Modificar: `initialize(Context, Integer seedArgb)` pasa a recibir el color, y `MaterialYouTheme.initialize` le pasa el valor de la tarea 5.

- [ ] **Paso 1: escribir los tests que fallan.**
  - `seedFileNameIsPerModeAndColor`: comprueba el nombre `piko-amoled-material-you-seed-4285f4.arsc`.
  - `staleSeedFilesExcludeCurrent`: con `{"piko-material-you-light.arsc", "piko-material-you-light-seed-4285f4.arsc", "piko-material-you-dark-seed-ff0000.arsc"}` y el color `0xff4285f4`, el resultado es `["piko-material-you-dark-seed-ff0000.arsc"]`. Con `null`, salen los dos `-seed-`.
- [ ] **Paso 2:** `./gradlew :extensions:instagram:testDebugUnitTest --tests '*MaterialYouSeedFilesTest'`. Resultado esperado: falla.
- [ ] **Paso 3: implementarlo.**
  - Se generaliza `copyOverlay` a `writeAtomically(File, byte[])` sin cambiar su lógica de temporal + rename + `hasContent`.
  - Para los tres modos de Material You: si hay un color, se lee el asset `_seed`, se pasa por `SeedOverlayTable.apply` y se escribe en `seedOverlayFileName`. Si no lo hay, se mantiene la ruta actual.
  - Los cargadores sustituidos pasan a un `List<ResourcesLoader> RETIRED_LOADERS`, que `replaceLoader` también elimina.
  - Los providers retirados no se cierran, porque alguna `Resources` viva podría seguir usándolos.
  - Después de cambiar, los archivos de `staleSeedFiles` se borran con `File.delete()`.
- [ ] **Paso 4:** el mismo comando. Resultado esperado: PASS.
- [ ] **Paso 5:** commit `feat(Instagram): Load seed-colored Material You overlays at runtime`.

---

### Tarea 5: Ajuste, preferencia y aplicación en caliente

**Archivos:**
- Modificar: `extensions/instagram/src/main/java/app/morphe/extension/instagram/settings/Settings.java`. Añadir `MATERIAL_YOU_SEED_COLOR = new StringSetting("material_you_seed_color", "", NOT_REQUIRED)`.
- Modificar: `extensions/instagram/src/main/java/app/morphe/extension/instagram/theme/MaterialYouState.java`
- Modificar: `extensions/instagram/src/main/java/app/morphe/extension/instagram/theme/MaterialYouTheme.java`
- Crear: `extensions/instagram/src/main/java/app/morphe/extension/instagram/settings/preference/widgets/SeedColorPreference.java`. Extiende `EditTextPref`, valida con `parseSeedColor` y el resumen muestra `#rrggbb` o el texto "Sistema".
- Modificar: `extensions/instagram/src/main/java/app/morphe/extension/instagram/settings/preference/ScreenBuilder.java`. En `buildAppearanceSection()`, justo debajo del interruptor de Material You, se añade algo como `helper.availableWhen(new SeedColorPreference(...), MaterialYouTheme::isMaterialYouEnabled)` cuando `isMaterialYouAvailable()`.
- Modificar: `extensions/instagram/src/main/java/app/morphe/extension/instagram/settings/preference/Helper.java`. En `setValue`, en la rama de `String`, si `key` es `MATERIAL_YOU_SEED_COLOR`, se devuelve `MaterialYouTheme.requestSeedColorChange(context, (String) newValue)`.
- Modificar: `patches/src/main/resources/addresources/values/instagram/strings.xml`. Añadir `piko_material_you_seed_title` ("Material You color"), `piko_material_you_seed_summary_system` ("System") y `piko_material_you_seed_invalid` ("Enter a color as #RRGGBB").
- Test: `extensions/instagram/src/test/java/app/morphe/extension/instagram/theme/MaterialYouSeedStateTest.java`. Si `SettingsBackupTest` enumera las claves, también hay que actualizarlo.

**Interfaces:**
- Usa: `MaterialYouThemeAPI31.setSeedColor` (tarea 4).
- Produce: `static Integer MaterialYouState.parseSeedColor(String value)`, que devuelve un ARGB opaco o `null` si el valor está vacío o no es válido.
- Produce: `static String MaterialYouState.storedSeedColor(String input)`, que devuelve `"4285f4"`, `""` si la entrada está vacía, o `null` si no es válida.
- Produce: `static boolean MaterialYouState.seedAffectsMode(ThemeMode mode)`, verdadero solo para `MATERIAL_YOU` y `AMOLED_MATERIAL_YOU`.
- Produce: `public static boolean MaterialYouTheme.requestSeedColorChange(Context context, String input)`. Guarda el valor, llama a `setSeedColor` y, si `seedAffectsMode(modo efectivo)`, ejecuta `setResourcesMode` y luego `runThemeTransition(activity, null, true, true)`. Si algo falla, restaura el valor anterior.

- [ ] **Paso 1: escribir los tests que fallan**

```java
@Test public void parsesHexForms() {
    assertEquals(Integer.valueOf(0xff4285f4), MaterialYouState.parseSeedColor("#4285F4"));
    assertEquals(Integer.valueOf(0xff4285f4), MaterialYouState.parseSeedColor("4285f4"));
    assertEquals(Integer.valueOf(0xffff0000), MaterialYouState.parseSeedColor(" #FF0000 "));
}
@Test public void rejectsInvalid() {
    for (String s : new String[]{"red", "#12345", "#80ff0000", "#gggggg"})
        assertNull(MaterialYouState.parseSeedColor(s));
    assertNull(MaterialYouState.parseSeedColor(""));
}
@Test public void storedFormIsLowercaseWithoutHash() {
    assertEquals("4285f4", MaterialYouState.storedSeedColor("#4285F4"));
    assertEquals("", MaterialYouState.storedSeedColor(""));
    assertNull(MaterialYouState.storedSeedColor("red"));
}
@Test public void seedIgnoredWhenMaterialYouOff() {
    assertFalse(MaterialYouState.seedAffectsMode(ThemeMode.BASE));
    assertFalse(MaterialYouState.seedAffectsMode(ThemeMode.AMOLED));
    assertTrue(MaterialYouState.seedAffectsMode(ThemeMode.MATERIAL_YOU));
    assertTrue(MaterialYouState.seedAffectsMode(ThemeMode.AMOLED_MATERIAL_YOU));
}
```

- [ ] **Paso 2:** `./gradlew :extensions:instagram:testDebugUnitTest --tests '*MaterialYouSeedStateTest'`. Resultado esperado: falla.
- [ ] **Paso 3:** implementar las interfaces y los cambios de UI indicados arriba.
- [ ] **Paso 4:** `./gradlew :extensions:instagram:testDebugUnitTest`. Resultado esperado: toda la suite en PASS.
- [ ] **Paso 5:** commit `feat(Instagram): Add Material You color setting`.

---

### Tarea 6: Compilación completa y prueba en el móvil

- [ ] **Paso 1:** `./gradlew clean buildAndroid` (el mismo comando que el CI de PRs). Resultado esperado: `BUILD SUCCESSFUL`.
- [ ] **Paso 2:** `./gradlew :patches:test :extensions:instagram:testDebugUnitTest`. Resultado esperado: PASS.
- [ ] **Paso 3: prueba manual** con Morphe y la versión de Instagram compatible en `Constants.COMPATIBILITY_INSTAGRAM`, en Android 12 o superior.
  - (a) Con el campo vacío, el aspecto es idéntico al de antes.
  - (b) Con `#e91e63` y Material You activado en modo claro, los botones y enlaces se ven rosas y el fondo con un tinte rosado claro.
  - (c) Lo mismo en modo oscuro.
  - (d) Con AMOLED + Material You, el fondo es negro puro y los acentos rosas.
  - (e) Al cambiar a `#4caf50`, la app se recarga sin cerrarse.
  - (f) Al forzar el cierre y volver a abrir, se mantiene el verde.
  - (g) Al borrar el campo, vuelven los colores del sistema.
  - (h) Con un texto no válido, se muestra el error y el valor no cambia.
- [ ] **Paso 4:** abrir la PR contra `crimera:dev` con el título `feat(Instagram): Custom Material You seed color`, mencionando `Closes #1815`. Los documentos de `docs/superpowers/` no van en la PR.
