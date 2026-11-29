# Proyecto-Realidad-Virtual

Escena de realidad virtual de una casa (Casa 1) y su exterior. El jugador usa OpenXR y el XR Interaction Toolkit.

## Abrir el proyecto

- Unity **6000.5.8f1** (`ProjectSettings/ProjectVersion.txt`).
- Abrir esta carpeta en Unity Hub y esperar a que terminen de importar los paquetes. El render es URP.
- Escena de juego: `Assets/Scenes/SampleScene.unity`. Es la única escena en Build Settings.
- OpenXR está activo para Standalone y Android.

Entra en Play con el visor. En la escena también está el objeto **XR Interaction Simulator**, desactivado, por si se quiere probar sin casco.

## Jugador

El rig es **XR Origin Hands (XR Rig)**.

- El origen está en el suelo de la escena (Y = 0.04).
- **Tracking Origin Mode** está en **Floor**.
- `PlayerHeightAnchor` deja el offset de la cámara en 0 cuando el visor reporta Floor, así la altura de los ojos sale del tracking. Si el runtime no está en Floor, usa 1.6 m.

## Locomoción y escaleras

El rig trae la locomoción del XR Interaction Toolkit: caminar con el stick, girar y teletransporte por rayo. La gravedad está activa.

Al cargar `SampleScene`, `StairWalkSurface` prepara las escaleras de la casa. Pone un MeshCollider en las mallas cuyo nombre contiene Stair, Escalera o Grada, quita los BoxCollider que cubrían todo el tramo (el character controller los trata como un muro) y también colisiona los pisos de los descansos. Así se puede subir y bajar por los peldaños.

## Luces de Casa 1

Cada interruptor de pared de Casa 1 controla solo las luces de su cuarto. Se selecciona con el rayo, el poke o el agarre cercano. La palanca pasa de encendido a apagado, y los interruptores del mismo punto cambian juntos. Las luces del primer piso apuntan hacia abajo. Empiezan encendidas.

El día y la noche no salen de esos interruptores. Están en el menú de mano.

## Menú de mano

El menú va en el XR Origin. La acción de menú asignada lo muestra o lo oculta. Al abrirse queda unos 1.5 m delante de la vista y un poco por debajo de los ojos.

- **Luces**: botones **Dia** y **Noche**. Cambian el sol, el skybox, la luz ambiental y la niebla. En esta escena el cambio es inmediato.
- **Teletransporte**: **Segundo piso**, **Sala** y **Exterior**. Mueven el XR Origin a `Destino Segundo piso`, `Destino Sala` y `Destino Exterior`, y alinean la mirada con ese punto.
