# 👁️ KDS Vision Lab

**Laboratorio interactivo de visión artificial en el navegador**: detecta rostros, manos, gestos y postura corporal en tiempo real con la cámara del celular o la computadora.

<p>
  <a href="https://keds18.github.io/DETECCION_ROSTROS/"><img src="https://img.shields.io/badge/🚀_Abrir_la_app-00AEEF?style=for-the-badge" alt="Abrir la app"></a>
  <img src="https://img.shields.io/badge/MediaPipe-0.10.32-FF7A1A?style=for-the-badge" alt="MediaPipe 0.10.32">
  <img src="https://img.shields.io/badge/Privacidad-100%25_local-4ADE80?style=for-the-badge" alt="Procesamiento local">
</p>

## 🌐 Demostración en vivo

👉 **https://keds18.github.io/DETECCION_ROSTROS/**

> 📱 Ábrela en **Chrome (Android)** o **Safari (iPhone)** y pulsa **Permitir** cuando pida la cámara, esperas un poco porque descarga las librerias.
> ⚠️ No la abras desde WhatsApp, Drive o la app Archivos: esas vistas previas bloquean la cámara.

---

## 📌 Descripción

KDS Vision Lab es una aplicación web educativa que muestra **cómo interpreta la inteligencia artificial lo que ve una cámara**. Todo el análisis ocurre dentro del navegador, mediante modelos de **MediaPipe Tasks Vision** ejecutados con **WebAssembly**.

La aplicación permite:

- 🙂 **Detectar rostros**, en modo rápido (BlazeFace) o con malla de 478 puntos y expresiones faciales.
- ✋ **Seguir manos**: 21 puntos por mano, conteo de dedos levantados y reconocimiento de 7 gestos.
- 🧍 **Estimar la postura corporal** con 33 puntos.
- 📊 **Ver el rendimiento en vivo**: análisis por segundo, latencia de cada modelo y motor de cálculo (GPU o CPU).
- 🎤 **Presentar en charlas y clases**, con modo pantalla completa, vista IA y código QR para el público.

## 🔒 Privacidad por diseño

- 🙂 **Detecta rostros, pero no reconoce quién eres.** No tiene base de datos de caras ni compara identidades.
- 💻 **Las imágenes no se guardan ni salen de tu equipo.** Los fotogramas se procesan en el navegador.
- 🌍 Internet solo se usa para descargar la biblioteca y los modelos. Después de la primera visita, los modelos quedan guardados en el navegador.

---

## 📁 Estructura del proyecto

```
DETECCION_ROSTROS/
│
├── index.html      # Aplicación completa (interfaz, estilos y lógica)
└── README.md       # Documentación del proyecto
```

### Archivos principales

- 🖥️ `index.html` → Interfaz, dibujo sobre el video, carga de modelos y análisis en tiempo real.
- 📘 `README.md` → Descripción, uso e instrucciones de publicación.

---

## 🎮 Uso

| Acción | Botón | Teclado (PC) |
|---|---|---|
| ▶️ Iniciar o detener la cámara | Iniciar / Detener | `Espacio` |
| 🔄 Cambiar cámara frontal o trasera | Girar *(solo celular)* | — |
| 🖥️ Modo presentación | Presentar | `P` · `Esc` para salir |
| 🧠 Vista IA (solo puntos, sin video) | Ajustes › Vista IA | `V` |
| 📲 Código QR para el público | QR | — |

### ⚙️ Ajustes disponibles

| Ajuste | Opciones |
|---|---|
| 🙂 Rostro | Rápido · Malla + expresiones · Apagado |
| ✋ Manos | 2 manos · 1 mano · Apagado |
| 🧍 Cuerpo | Apagado · Postura 33 pts |
| 🎚️ Calidad | Ahorro · Equilibrada · Alta |
| ⚡ Motor de cálculo | Automático · GPU · CPU |

### ✌️ Gestos reconocidos

🖐️ Mano abierta · ✊ Puño cerrado · ☝️ Índice arriba · ✌️ Victoria · 👍 Pulgar arriba · 👎 Pulgar abajo · 🤟 Te quiero

> Cuando la red neuronal no reconoce un gesto, la app estima el número de dedos levantados por geometría.

---

## 🧠 Modelos de IA

| Tarea | Modelo | Puntos |
|---|---|---|
| 🙂 Rostro rápido | BlazeFace (short range) | 6 puntos clave |
| 🙂 Malla facial | Face Landmarker + blendshapes | 478 |
| ✋ Manos y gestos | Gesture Recognizer | 21 por mano |
| 🧍 Postura | Pose Landmarker Lite | 33 |

## ⚡ Notas técnicas

- 💾 Los modelos se guardan en la **caché del navegador**: la segunda visita no vuelve a descargarlos.
- 📉 La **frecuencia de análisis es adaptativa**: baja si el equipo no alcanza y sube cuando sobra capacidad.
- 🔁 En modo automático, si la **GPU resulta lenta**, la app cambia sola a **CPU**.
- 📱 En celulares, las manos se analizan en cada ciclo y el rostro y el cuerpo se turnan para repartir la carga.
- 🎯 Los gestos se confirman por **votación entre varios cuadros**, y los puntos se suavizan con el **filtro 1€** (Casiez et al., 2012).
- ♿ Colores con contraste **WCAG 2.2 ≥ 4,5:1** y paleta azul/naranja apta para daltonismo.

---

## 🚀 Publicación con GitHub Pages

1. 📤 Sube `index.html` a la **raíz** del repositorio. El nombre debe ser exactamente `index.html`.
2. ⚙️ Ve a **Settings › Pages** y elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. 💾 Pulsa **Save** y espera 1 o 2 minutos.
4. 🔐 Marca **Enforce HTTPS**: la cámara solo funciona con enlaces `https://`.

Para actualizar la app, reemplaza `index.html` con el **mismo nombre**. El enlace y el QR no cambian.

---

## 🛠️ Tecnologías utilizadas

- 🌐 HTML5 · CSS3 · JavaScript (módulos ES)
- 🤖 MediaPipe Tasks Vision 0.10.32
- ⚙️ WebAssembly (CPU) y WebGL (GPU)
- 📷 API `getUserMedia` (cámara del navegador)
- 📲 qrcode-generator (código QR)
- 🚀 GitHub Pages (alojamiento HTTPS)

## 📚 Referencias

- Bazarevsky, V., Kartynnik, Y., Vakunov, A., Raveendran, K., & Grundmann, M. (2019). *BlazeFace: Sub-millisecond neural face detection on mobile GPUs* (arXiv:1907.05047). arXiv. https://doi.org/10.48550/arXiv.1907.05047
- Casiez, G., Roussel, N., & Vogel, D. (2012). 1€ filter: A simple speed-based low-pass filter for noisy input in interactive systems. En *Proceedings of the SIGCHI Conference on Human Factors in Computing Systems* (pp. 2527–2530). ACM. https://doi.org/10.1145/2207676.2208639
- Lugaresi, C., Tang, J., Nash, H., McClanahan, C., Uboweja, E., Hays, M., Zhang, F., Chang, C.-L., Yong, M. G., Lee, J., Chang, W.-T., Hua, W., Georg, M., & Grundmann, M. (2019). *MediaPipe: A framework for building perception pipelines* (arXiv:1906.08172). arXiv. https://doi.org/10.48550/arXiv.1906.08172
- Zhang, F., Bazarevsky, V., Vakunov, A., Tkachenka, A., Sung, G., Chang, C.-L., & Grundmann, M. (2020). *MediaPipe Hands: On-device real-time hand tracking* (arXiv:2006.10214). arXiv. https://doi.org/10.48550/arXiv.2006.10214

---

## 👨‍💻 Autor

Proyecto desarrollado por **Kevin Galindo Antezana**
**KDS** · Inteligencia artificial aplicada · Visión por computadora 
