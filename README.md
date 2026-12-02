# ChefBot: robot mesero que reconoce platillos y gestiona entregas

**Universidad Tecnológica de León (UTL) · TSU en Desarrollo de Software Multiplataforma**
Asignatura: Aprendizaje Automático / Inteligencia Artificial · **Equipo Grinberg**

| Integrante | Rol |
|---|---|
| Alvaro Giovanni Ortiz Ramírez | Líder de proyecto y datos |
| Jonathan Adán Alonso Soto | Responsable de ML clásico |
| Jose Angel Hernandez Medina | Responsable de CNN |
| Angel Ezequiel Medel Vázquez | Responsable de refuerzo e integración |

## ¿Qué es ChefBot?
Un robot mesero simulado que **identifica un platillo a partir de una fotografía** y lo **entrega en la mesa correcta** de un restaurante de 9×9. El proyecto integra cuatro bloques sobre un mismo problema:

1. **Aprendizaje supervisado:** clasificación de 10 platillos de Food-101 con color (HSV), textura (GLCM) y forma (HOG).
2. **Aprendizaje no supervisado:** PCA + Gaussian Mixture Models y propuesta de menú agrupado por similitud visual.
3. **Redes neuronales convolucionales:** CNN propia y transfer learning con MobileNetV2.
4. **Aprendizaje por refuerzo:** Q-Learning y Expected SARSA en un entorno Gymnasium, usando la predicción de la CNN como percepción.

**Dataset:** subconjunto de [Food-101](https://data.vision.ee.ethz.ch/cvl/food-101.tar.gz) con 10 clases (1,000 imágenes por clase, 10,000 en total): pizza, hamburger, sushi, caesar_salad, tacos, ice_cream, spaghetti_bolognese, omelette, chocolate_cake y hot_and_sour_soup. Partición 70/15/15 estratificada con semilla 42.

## Estructura del repositorio
> Ajusta los nombres si tus carpetas son distintas.

```
notebooks/   Entrega 1 (datos y ML clásico), Entrega 2 (CNN), Entrega 3 (refuerzo) y Entrega_Final_ChefBot_Demo.ipynb
modelos/     chefbot_cnn_final.keras y chefbot_clases.json (modelo final de la CNN)
informe/     Partes del informe y el informe técnico final (PDF)
resultados/  Figuras, GIF de la demostración y tablas
requirements.txt
README.md
```

## Cómo ejecutar la demostración (Google Colab)
1. Abre `notebooks/Entrega_Final_ChefBot_Demo.ipynb` en [Google Colab](https://colab.research.google.com) (Archivo > Subir cuaderno, o desde GitHub).
2. Menú **Entorno de ejecución > Ejecutar todo**.
3. Cuando la celda 2 lo pida, sube `chefbot_cnn_final.keras` y `chefbot_clases.json` (carpeta `modelos/`).
4. Espera ~20 a 30 minutos (la mayor parte es la descarga de Food-101, ~5 GB). No necesita GPU.
5. Al final se descarga `resultados_final.zip` con el GIF de la demostración, las figuras y las tablas.

Para ver solo la demostración sin recalcular el ML clásico, cambia `MODO_COMPLETO = False` en la primera celda de código.

**Ejecución local:** `pip install -r requirements.txt` y abrir el notebook con Jupyter. La descarga del dataset usa `wget` y `tar`.

## Resultados principales (conjunto de prueba, 1,500 imágenes)
| Modelo | Exactitud |
|---|---|
| SVM (RBF) con HSV + GLCM + HOG | 0.467 |
| CNN propia (4 bloques) | 0.745 |
| MobileNetV2 (transfer learning) | 0.798 a 0.799 |

- **PCA + GMM (k=10):** pureza 0.254, ARI 0.060, NMI 0.116. Los grupos casi no coinciden con los platillos reales.
- **Refuerzo:** los agentes entrenados superan por mucho al agente aleatorio (recompensa media de −938 contra valores de hasta unos +34 por turno). Detalle en el informe y en `resultados/`.

## Reproducibilidad
Semilla fija (42) en la partición, el entrenamiento y los agentes. Las diferencias de 1 o 2 imágenes en la exactitud de la CNN pueden deberse a ejecutar en CPU o en GPU.

## Referencias
- Bossard, L., Guillaumin, M., & Van Gool, L. (2014). Food-101 – Mining discriminative components with random forests. ECCV 2014.
- Sandler, M. et al. (2018). MobileNetV2: Inverted residuals and linear bottlenecks. CVPR 2018.
- Sutton, R. & Barto, A. (2018). Reinforcement Learning: An Introduction. MIT Press.
