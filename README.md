# Práctica 03 - Sala de Minijuegos VR (Sofia Cabot)

Proyecto de realidad virtual desarrollado en Unreal Engine con integración del Meta XR Plugin y cuatro estaciones de minijuegos interactivas en un nivel personalizado (`L_SalaMinijuegos`).

## Entorno y ejecución
- **Versión de Unreal Engine:** 5.4.0
- **Versión de Meta XR Plugin:** 210.0.0.30.2
- **Nivel principal:** `Content/.../L_SalaMinijuegos`
- **Cómo abrir el proyecto:**
  1. Clonar el repositorio en una carpeta local.
  2. Abrir el archivo `Practica3.uproject` 
  3. Esperar a que Unreal Engine compile los shaders si es la primera apertura.
  4. Pulsar **VR Preview** con el Meta XR Simulator activo.

## Minijuegos y Blueprints

### 1. Bolos
- **Cómo se juega:** El jugador agarra la bola, la lanza por la pista y derriba los bolos mediante física en tiempo real.
- **Blueprints y componentes:** `BP_Bola` (con `BP_GrabComponent` y físicas activas) y los bolos con simulación física y colisiones.

### 2. Wreck-It Ralph (Piñata)
- **Cómo se juega:** El jugador agarra el martillo (`BP_Martillo`) y golpea la piñata para fracturarla y romperla utilizando Chaos Destruction.
- **Blueprints y componentes:** `BP_Martillo` (`BP_GrabComponent`, físicas e impactos), `GC_pinata_mesh` (`Geometry Collection` con `Constraint Actor` para evitar el colapso prematuro).

### 3. Mr. Potato
- **Cómo se juega:** El jugador coge las distintas piezas (ojos, sombrero, bigote, etc.), las orienta y las coloca sobre el cuerpo de Mr. Potato. Al soltarlas en contacto con él se quedan acopladas en la posición y ángulo exactos.
- **Blueprints y componentes:** `BP_potato` (cuerpo con zona de colisión para detectar solapamientos) y las piezas con `BP_GrabComponent` (`AttachActorToActor`  con reglas `Keep World` y control de `Simulate Physics`).

### 4. Dardos con marcador
- **Cómo se juega:** El jugador agarra el dardo, lo lanza hacia la diana y el marcador superior (`TextRender`) se actualiza automáticamente según la zona impactada.
- **Blueprints y componentes:** `BP_diana` (con zonas de colisión `Box` para `20`, `3`, `50`, `11` y `6` mediante eventos `On Component Begin Overlap` y marcador `TextRender`) y el dardo con componente de agarre para lanzamiento.

## Valores físicos principales
- **Masa de la bola (`BP_Bola`):** `1.5kg`
- **Masa de los bolos:** `100kg`
- **Masa del martillo (`BP_Martillo`):** `2.0kg`
- **Damage Threshold de `GC_pinata_mesh`:** `15,000 en 3 indices`
- **Constraint Actor** Activo en `GC_pinata_mesh` para mantener la piñata sujeta hasta recibir impacto.
- **Físicas en Mr. Potato:** Desactivación de `Simulate Physics` al acoplar (`Keep World`) y reactivación al soltar fuera del cuerpo.

## Mejoras implementadas
- **Entorno personalizado (`L_SalaMinijuegos`):** Distribución coherente de las cuatro estaciones en una sala cerrada a escala real, con iluminación bakeada (`LightmassImportanceVolume` y luces interiores `Static` en modo `Lit`), suelo/paredes personalizados y mesas/pedestales para facilitar la interacción en VR.
- **Feedback visual (partículas):**
  - Efecto de **confeti** al romper la piñata.
  - Efecto de **confeti** al impactar en la diana de dardos.
- **Optimización VR:** Iluminación estática bakeada evitando luces solapadas para mantener fluidez en el Meta XR Simulator.
