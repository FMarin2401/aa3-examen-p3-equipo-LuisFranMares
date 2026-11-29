# aa3-examen-p3-equipo-LuisFranMares

Examen del Parcial III de Aprendizaje Automático III (IN1042, Ibero León).

**Integrantes:**
- Diego Mares Rodriguez
- Luis Pablo López Iracheta
- Francisco Marín

**Quién hizo qué:** 
- **Diego Mares Rodriguez:** 
- **Luis Pablo López Iracheta:** 
- **Francisco Marín:** 

**URL de la página:** https://luispablo54.github.io/aa3-examen-p3-equipo-LuisFranMares/latidos/

| Problema | Cuaderno | Lo que eligieron |
|---|---|---|
| 1 · CardioRitmo Wearable | `ecg/problema1_ecg.ipynb` | Intento 25 de Optuna (865 parámetros) en **INT8 estática**: 9.6 KB, sensibilidad 98.6 %, especificidad 99.7 %, AUC 0.998 |
| 2 · TrasladoSeguro | `taxi/problema2_taxi.ipynb` | **Q-learning con 5,000 episodios** (`q_qlearning.npy`): con lluvia, 100 % entregados, 0 ilegales y 16.10 pasos en promedio (sin lluvia, 12.62 pasos) |

## Descripción

**Problema 1 · CardioRitmo Wearable:** búsqueda multiobjetivo con Optuna (desempeño vs. número de parámetros) para obtener un detector de latidos anormales de ≤ 2,000 parámetros con ≥ 95 % de sensibilidad y especificidad. Exportación a ONNX, cuantización INT8 y despliegue en una página web para el celular.

**Problema 2 · TrasladoSeguro:** Q-learning y SARSA en Taxi-v3 con lluvia, evaluados con los criterios del cliente (≥ 98 % entregas, 0 maniobras ilegales y ≤ 17 pasos en promedio).
