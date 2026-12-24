# AGENTS.md — Panel Clínico

Este archivo define la arquitectura, reglas de diseño y restricciones técnicas del proyecto **Panel Clínico**. Cualquier agente de IA o colaborador que modifique este repositorio debe respetar estas pautas.

---

## 1. Arquitectura y Stack
- **Aplicación de archivo único:** Toda la lógica, estilos y estructura viven exclusivamente en `index.html` (no agregar pasos de compilación, Node, Webpack ni dividir en múltiples archivos `.js`/`.css`).
- **Dependencias externas:** Tailwind CSS (CDN) y Chart.js (CDN). JavaScript puro (Vanilla JS).
- **Estética:** Modo oscuro exclusivo (`dark only`), inspirado en Samsung Health / One UI (tarjetas redondeadas, barra de navegación superior translúcida, alto contraste en pantallas OLED).
- **Idioma:** Toda la interfaz, textos, etiquetas y mensajes deben estar en español.

---

## 2. Reglas de Flujo de Trabajo (Git / GitHub)
- **Confirmación previa:** Antes de hacer `commit` o `push` a la rama principal (`main`), explicar siempre en lenguaje claro qué se va a modificar y esperar confirmación explícita del usuario (GitHub Pages publica `main` de inmediato).
- **Seguridad y privacidad:** Nunca incluir ni commitear datos personales, URLs de Firebase, claves de usuario ni secuencias de acceso en el código o documentación.

---

## 3. Persistencia, Datos y Privacidad (NO ROMPER)
- **Compatibilidad de `localStorage`:** Mantener intactas las claves existentes para no perder el historial del usuario:
  - `hc_habits_v5`, `hc_regimens_v5`, `hc_activeRegimen_v5`
  - `hc_negEmotions_v5`, `hc_posEmotions_v5`, `hc_sideEffects_v5`, `hc_triggers_v5`
  - `hc_logs_v5`, `hc_lastDoseTime_v5`
  - `hc_timelineRange_v5`, `hc_timelineSeries_v5`
  - `hc_cloud_url`, `hc_cloud_key`
  - `hc_vault_v1`
- **Sincronización en la Nube:** Se realiza contra Firebase Realtime Database mediante `GET`/`PUT` al endpoint configurado por el usuario en la pestaña `Nube`. Cualquier campo nuevo en los registros diarios debe ser opcional y retrocompatible con registros antiguos.
- **Espacio privado cifrado:** Existe un módulo aislado de notas privadas cifradas con Web Crypto API (PBKDF2 + AES-GCM 256), accesible desde el detalle minimalista de 4 círculos al pie de `Hoy`. No modificar su lógica criptográfica, almacenamiento (`privateVault` / `hc_vault_v1`) ni exponer su contenido en el resto del panel, reportes o exportaciones CSV.

---

## 4. Paleta de Colores Exacta

### Escala de Puntuación del Día (0 a 100)
- **80 – 100 (`Excelente`):** `#3b82f6`
- **60 – 79 (`Bueno`):** `#46d34a`
- **50 – 59 (`Normal`):** `#a78bfa` para arcos, textos, barras y cápsulas; `#8b5cf6` únicamente para el relleno de los círculos en el calendario mensual.
- **35 – 49 (`Atención`):** `#eab308`
- **0 – 34 (`Difícil`):** `#f43f5e`

### Las 6 Escalas Clínicas (1 a 10)
Usar colores puros (no tonos pastel lavados) en títulos, tarjetas de Bitácora, tablas y gráficos:
1. **Calidad del Sueño** (↑): `#38bdf8`
2. **Estado Anímico** (↑): `#22c55e`
3. **Energía e Iniciativa** (↑): `#facc15`
4. **Tolerancia al Estrés** (↑): `#e879f9`
5. **Nivel de Ansiedad** (↓): `#f97316`
6. **Rumiación / Ideas Fijas** (↓): `#ef233c` en barras deslizadoras y gráficos; `#ff4757` en textos y números para igualar luminosidad sobre fondo oscuro.
   - *Gráfico de evolución diaria:* **Rumiación** debe mantenerse como línea discontinua (`borderDash`) con marcadores en rombo (`rectRot`) para distinguirse claramente de **Ansiedad** cuando coinciden en valor.

---

## 5. Reglas de UX y Comportamiento

### Candado de Protección en `Hoy`
- Por defecto, el formulario de `Hoy` arranca **bloqueado** (candado cerrado en rojo) al abrir la app, al navegar fechas (`‹`, `›`, calendario, `Volver a Hoy`) y tras guardar, actualizar o mover un registro.
- Al bloquear, **no opacar ni lavar los colores** de las escalas o textos; solo deshabilitar la interacción táctil de los controles del formulario para permitir hacer scroll sin cambios accidentales.
- El botón del candado debe ser visible únicamente en la pestaña `Hoy` (en el encabezado) y replicado en la cápsula flotante al scrollear.
- La navegación de fechas y los 4 círculos al pie permanecen siempre habilitados.

### Edición Unificada (`Hoy` ↔ `Bitácora`)
- Toda edición de registros se realiza en la pestaña `Hoy` (no crear modales duplicados de edición).
- Si se edita tocando ✏️ desde **Bitácora**:
  1. Abre `Hoy` en esa fecha con el candado **automáticamente desbloqueado**.
  2. Al guardar, mover fecha o eliminar, regresa automáticamente a **Bitácora**, hace scroll suave hasta la tarjeta editada con un destello breve y reinicia `Hoy` a la fecha actual en segundo plano.
- Si se carga o edita directamente desde **Hoy** (sin venir de Bitácora):
  - Al guardar o actualizar, **permanece en `Hoy`** (subiendo suavemente al anillo principal), sin saltar a `Bitácora`.
- Cuando `Hoy` muestra una fecha distinta a la actual, mostrar la pastilla rápida `↺ Volver a Hoy`. Si el día tiene registro guardado, mostrar también `📅 Mover fecha`.

### Hábitos, Horarios y Confirmaciones
- **Hábitos:** Cada registro guarda `habitRate` (%) y `completedHabits` (nombres de hábitos cumplidos), los cuales se muestran en las tarjetas de `Bitácora` junto a las píldoras de disparadores (`⚡`). Editar días de semanas pasadas no debe alterar la grilla semanal actual (`L–D`) ni pisar porcentajes históricos.
- **Formato de hora:** Siempre en **24 horas** (`HH:MM`) usando selectores limpios personalizados (`time-select-clean`, sin flechas nativas del navegador ni `<input type="time">`).
- **Confirmaciones:** Toda acción destructiva, actualización de un día ya guardado, cambio de fecha o sincronización manual con la nube debe pasar por el modal de confirmación universal (`openConfirmModal`).
