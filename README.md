# aa3-examen-p3-equipo-LuisFranMares

Examen del Parcial III de Aprendizaje Automático III (IN1042, Ibero León).

**Integrantes:**
- Diego Mares Rodriguez
- Luis Pablo López Iracheta
- Francisco Marín

**Quién hizo qué:**
- **Diego Mares Rodriguez:** subió la estructura del zip de inicio y resolvió el Problema 1: intento 0, búsqueda con Optuna, elección y prueba, ONNX e INT8, `resultados_ecg.csv`, `optuna_ecg.csv`, los archivos de `docs/latidos/` y las respuestas R1 a R5.
- **Luis Pablo López Iracheta:** creó el repositorio y GitHub Pages, integró el Problema 1 en `main` (README del modelo elegido y `.gitignore`) y resolvió el Problema 2: Q-learning y SARSA con lluvia, curvas, `resultados_taxi.csv`, las tablas Q, el episodio en cuadros y las respuestas R1 a R5.
- **Francisco Marín:** probó la página en su celular (`ecg/captura_celular.png`), completó R3 del Problema 1 con lo medido en el teléfono, revisó las especificaciones de los dos problemas contra los archivos entregados y completó este README.

**URL de la página:** https://luispablo54.github.io/aa3-examen-p3-equipo-LuisFranMares/latidos/

**Captura del celular:** `ecg/captura_celular.png` (iPhone: sensibilidad 96.5 % y especificidad 99.1 % en los 200 latidos de la página, con las dos versiones).

| Problema | Cuaderno | Lo que eligieron |
|---|---|---|
| 1 · CardioRitmo Wearable | `ecg/problema1_ecg.ipynb` | Intento 25 de Optuna (865 parámetros) en **INT8 estática**: 9.6 KB, sensibilidad 98.6 %, especificidad 99.7 %, AUC 0.998 |
| 2 · TrasladoSeguro | `taxi/problema2_taxi.ipynb` | **Q-learning con 5,000 episodios** (`q_qlearning.npy`): con lluvia, 100 % entregados, 0 ilegales y 16.10 pasos en promedio (sin lluvia, 12.62 pasos) |

## Descripción

**Problema 1 · CardioRitmo Wearable:** búsqueda multiobjetivo con Optuna (desempeño vs. número de parámetros) para obtener un detector de latidos anormales de ≤ 2,000 parámetros con ≥ 95 % de sensibilidad y especificidad. Exportación a ONNX, cuantización INT8 y despliegue en una página web para el celular.

**Problema 2 · TrasladoSeguro:** Q-learning y SARSA en Taxi-v3 con lluvia, evaluados con los criterios del cliente (≥ 98 % entregas, 0 maniobras ilegales y ≤ 17 pasos en promedio).
