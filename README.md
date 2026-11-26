# Proyecto inmersivo · Cafetal (Laboratorios 14 y 15)

Experiencia inmersiva turístico-comercial hecha con HTML5, JavaScript, A-Frame y MindAR.

**URL publicada (HTTPS):** https://saucy507.github.io/lab15/
**Repositorio:** https://github.com/Saucy507/lab15

## Partes
| Archivo | Qué hace |
|---|---|
| `index.html` | Pantalla de inicio con instrucciones y navegación |
| `recorrido.html` | Entorno 360° (A-Frame 1.8.0), 4 puntos de interés generados desde `puntos.json`, panel, indicador de avance, modelo 3D `.glb` |
| `ra.html` | Realidad aumentada con MindAR 1.2.5 + A-Frame 1.5.0: modelo 3D y 2 elementos informativos anclados al marcador |
| `generar_puntos.py`, `puntos.csv` | Convierten píxeles de la foto 360° en posiciones 3D y generan `puntos.json` |

Cada pantalla tiene un botón **← Inicio** para volver.

## Marcador
`assets/marcador.png` (compilado como `assets/marcador.mind`). Se abre desde la pantalla de inicio para verlo en otra pantalla o imprimirlo.

## Bitácora de assets sustitutos
Se usaron sustitutos temporales para no detener la integración (según la guía del laboratorio):
- Foto 360° de calibración (`assets/panorama.jpg`) en lugar de la foto real del lugar.
- Taza `.glb` de ejemplo (`assets/taza.glb`) en lugar del modelo de Blender del proyecto.
- Marcador de prueba (`assets/marcador.png`) en lugar del afiche/logo real.
- Textos informativos de ejemplo.

Para cambiarlos: reemplazar los archivos de `assets/`, editar `puntos.csv` y ejecutar `python generar_puntos.py`; compilar el nuevo marcador en el compilador de MindAR y reemplazar `marcador.mind`.

## Compatibilidad
Chrome en Android y iPhone. El modo VR (WebXR) no está disponible en iOS.
