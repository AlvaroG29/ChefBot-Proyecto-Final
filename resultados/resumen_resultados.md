# Resumen de resultados – ChefBot (corrida de 2026-12-02)

## Clasificación (prueba, 1,500 imágenes)
| Enfoque | Exactitud | Precisión | Recall | F1 | Origen |
|---|---|---|---|---|---|
| SVM (RBF) + HSV/GLCM/HOG | 0.467 | 0.467 | 0.467 | 0.465 | recalculado aquí |
| CNN propia (Variación A) | 0.745 | 0.755 | 0.745 | 0.737 | reportado en Entrega 2 |
| MobileNetV2 (transfer learning) | 0.798 | 0.8 | 0.798 | 0.793 | recalculado aquí |

## No supervisado (PCA + GMM, k=10)
Pureza 0.254 | ARI 0.060 | NMI 0.116

## Refuerzo (evaluación greedy, 100 turnos)
| Algoritmo | Config | Recompensa media | Desv. est. | Entregas / turno | Turnos completos % | Pasos / turno |
|---|---|---|---|---|---|---|
| Q-Learning | Config A | 30.55 | 177.06 | 10.87 | 86.0 | 239.42 |
| Expected SARSA | Config A | -30.33 | 482.83 | 11.24 | 88.0 | 231.44 |
| Q-Learning | Config B | -229.22 | 229.6 | 7.14 | 30.0 | 408.94 |
| Expected SARSA | Config B | 34.43 | 174.48 | 10.99 | 86.0 | 236.6 |
| Aleatorio | - | -937.64 | 57.86 | 0.14 | 0.0 | 500.0 |

## Origen de los fallos
| Algoritmo | Config | CNN acertó al recoger % | Mal por CNN | Mal por política | Choques | Turnos incompletos |
|---|---|---|---|---|---|---|
| Q-Learning | Config A | 82.0 | 72 | 0 | 0 | 14 |
| Expected SARSA | Config A | 83.3 | 63 | 0 | 1544 | 12 |
| Q-Learning | Config B | 84.8 | 53 | 0 | 0 | 70 |
| Expected SARSA | Config B | 82.6 | 60 | 0 | 0 | 14 |

## Demostración
12 pedidos entregados en 183 pasos; la CNN identificó bien 11 de 12 platillos.
