# KDS Vision Lab

Demostración de visión artificial en el navegador: detecta rostros, manos, gestos y postura corporal con la cámara, en celular y computadora.

- **Privacidad:** las imágenes se analizan en el propio navegador. No se graban, no se envían y no se identifica a nadie.
- **Tecnología:** MediaPipe Tasks Vision 0.10.32 (WebAssembly; GPU o CPU según el equipo).

La cámara solo funciona con un enlace **https://**. No abras el archivo desde WhatsApp, Drive o la app Archivos del celular.

## Uso

| Acción | Botón | Teclado (computadora) |
|---|---|---|
| Iniciar o detener la cámara | Iniciar / Detener | Espacio |
| Cambiar cámara frontal o trasera | Girar (solo celular) | — |
| Modo presentación | Presentar | P · Esc para salir |
| Vista IA (solo puntos, sin video) | Ajustes › Vista IA | V |
| Código QR para el público | QR | — |

**Ajustes:**
- **Rostro:** «Rápido» (BlazeFace) o «Malla + expresiones» (478 puntos).
- **Manos:** 1 o 2 manos, con reconocimiento de gestos.
- **Cuerpo:** postura con 33 puntos.
- **Calidad:** Ahorro, Equilibrada o Alta.
- **Motor de cálculo:** Automático, GPU o CPU.

## Notas técnicas

- Los modelos se guardan en la caché del navegador después de la primera visita.
- La frecuencia de análisis se ajusta sola según la capacidad del equipo. En modo automático, si la GPU resulta lenta, la app cambia a CPU.
- Los gestos se confirman por votación entre varios cuadros, y los puntos se suavizan con un filtro 1€ (Casiez et al., 2012).
