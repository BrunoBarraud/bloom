# Registro de cambios de Bloom Bruno

Fork de [Bloom](https://github.com/little-systems/bloom), de Sehajveer Singh.
Acá se anota, día por día, qué se cambió respecto del original y por qué.

---

## 2026-12-02

Versión publicada: [`v3.10.2-bruno.1`](https://github.com/BrunoBarraud/bloom/releases/tag/v3.10.2-bruno.1) (pre-release).

### Nuevas funciones

**Detección de PC de escritorio o notebook**
- **Qué:** al arrancar, Bloom revisa si hay una pantalla de notebook o un monitor que acepte cambiar el brillo por DDC/CI, y si la PC tiene batería. Si no hay control de brillo, se ocultan el slider de brillo del Centro de control y el overlay de brillo del borde derecho, y el panel queda más bajo para no dejar un hueco. Si no hay batería, se ocultan el widget de batería y el botón de ahorro de energía.
- **Por qué:** en una PC de escritorio aparecían controles de brillo y batería que no hacían nada o mostraban valores falsos (brillo 50%, batería 100%).
- **Archivos:** `src-tauri/src/services.rs`, `commands.rs`, `state.rs`, `main.rs`, `src/App.tsx`, `src/Overlay.tsx`.

**Botón de búsqueda en el dock**
- **Qué:** nuevo botón con una lupa al lado de Inicio que abre la búsqueda de Windows (lo mismo que Win+S). Se oculta con clic derecho y se vuelve a activar en Configuración → Dock. Viene activado por defecto.
- **Por qué:** al reemplazar la barra de tareas de Windows se perdía el botón de búsqueda, y la única forma de buscar era con el teclado.
- **Archivos:** `src/Dock.tsx`, `src/settings/DockTab.tsx`, `useSettings.ts`, `FeaturePreview.tsx`, `src/Settings.tsx`, `src-tauri/src/commands.rs`.

**Island flotante (sin reservar espacio)**
- **Qué:** nueva opción "Reservar espacio arriba" en Configuración → Notch, visible con el modo Fijo. Si se desactiva, el Island sigue siempre visible pero flota encima de las ventanas, en lugar de reservarle a Windows una franja arriba de la pantalla.
- **Por qué:** en modo Fijo quedaba una franja vacía arriba de las ventanas maximizadas, y los otros modos (Inteligente y Asomar) esconden el Island.
- **Archivos:** `src-tauri/src/services.rs`, `commands.rs`, `src/settings/NotchTab.tsx`, `useSettings.ts`, `FeaturePreview.tsx`, `src/Settings.tsx`.

### Traducción

**Español completo**
- **Qué:** se agregaron los 6 textos que faltaban en `es.json` y los textos nuevos de las funciones de arriba, en inglés y en español.
- **Por qué:** el español ya existía, pero algunas partes aparecían en inglés.
- **Archivos:** `src/i18n/locales/en.json`, `src/i18n/locales/es.json`.

### Distribución

**Identidad propia del fork**
- **Qué:** el nombre pasó a "Bloom Bruno" y el identificador a `com.brunobarraud.bloom`. El ejecutable se sigue llamando `bloom.exe`. El copyright mantiene al autor original y agrega las modificaciones.
- **Por qué:** con el identificador original, esta versión se instalaba encima del Bloom oficial y compartía su configuración. El ejecutable conserva el nombre porque el código lo usa para reconocerse a sí mismo.
- **Archivos:** `src-tauri/tauri.conf.json`, `src-tauri/src/diagnostics.rs`.

**Actualizador apuntando a este repo**
- **Qué:** el actualizador busca versiones nuevas en este repo, y se desactivó la generación de archivos de actualización firmados.
- **Por qué:** apuntaba al repo original, así que una actualización oficial habría pisado esta versión y borrado los cambios. La firma quedó desactivada porque requería la clave privada del autor original. Para tener actualizaciones automáticas hace falta generar una clave propia (ver Pendientes).
- **Archivos:** `src-tauri/tauri.conf.json`.

### Optimización (todavía no publicada)

**Métricas solo si se usan**
- **Qué:** CPU, RAM y red se consultan solo si el widget correspondiente está al lado del reloj. El espacio en disco se consulta una vez por minuto en lugar de cada 3 segundos.
- **Por qué:** antes se consultaba todo cada 3 segundos aunque no se mostrara. Con la configuración por defecto (clima y batería) eran consultas desperdiciadas.
- **Archivos:** `src/App.tsx`.

**Disco en la unidad de Windows**
- **Qué:** el widget de disco mira la unidad donde está instalado Windows.
- **Por qué:** estaba fijo en `C:\`, y si Windows estaba en otra unidad mostraba datos equivocados.
- **Archivos:** `src-tauri/src/commands.rs`.

---

## Pendientes

- **Ícono de Edge:** en algunos lugares aparece con un ícono genérico. Falta ver en qué parte exactamente para encontrar la causa.
- **Actualizaciones automáticas:** generar una clave de firma propia, cargarla como secreto en GitHub y activar Actions, para que el workflow de release compile y publique solo.
- **Brillo con monitores conectados en caliente:** la detección se hace una sola vez al arrancar. Si se conecta un monitor con la app abierta, no se vuelve a revisar.
- **Separar `App.tsx` en componentes:** son casi 5.000 líneas en un solo componente, con 97 estados. Cada cambio de estado re-renderiza el Island entero y el código cuesta mantenerlo.
