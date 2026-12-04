# Laboratorio #8 — Monitor Inteligente de Ergonomía ML (PoseNet + TensorFlow.js)

Aplicación web desarrollada para el **Taller de Desarrollo de Aplicaciones con Machine Learning — Seminario IA 502 (SENATI)** que detecta la postura corporal en tiempo real mediante **Teachable Machine Pose** y **TensorFlow.js**, dibujando el esqueleto de 17 puntos clave sobre un `<canvas>` e integrando semáforo de estado, temporizador continuo de 3 segundos y alerta por voz (`SpeechSynthesis`).

## Demo en vivo

- **GitHub Pages:** https://drocuxdev.github.io/lab08-monitor-ergonomia-tfjs/

## Estructura del proyecto

```text
lab08-monitor-ergonomia/
├── index.html          # Aplicación web (interfaz tipo semáforo + PoseNet + retos)
├── vercel.json         # Configuración de despliegue estático
├── README.md           # Documentación del proyecto
└── my_pose_model/
    ├── model.json      # Arquitectura de la cabeza clasificadora sobre PoseNet
    ├── metadata.json   # Clases: Postura Correcta, Mala Postura, Ausente
    └── weights.bin     # Pesos entrenados del modelo
```

## Modelo utilizado

- Modelo público de **Teachable Machine Pose** (`MobileNetV1`, `inputResolution: 257`, `outputStride: 16`) reutilizado con fines educativos desde [`DanielaMendoza4/postura`](https://github.com/DanielaMendoza4/postura/tree/main/my_pose_model) con las tres clases requeridas: `Postura Correcta`, `Mala Postura` y `Ausente`.

## Ejecución local

1. Abre esta carpeta en **Visual Studio Code**.
2. Haz clic derecho en `index.html` y selecciona **Open with Live Server**.
3. Haz clic en **Iniciar Monitoreo** y concede permiso de cámara web.
