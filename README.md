# Optativa IA DAM - Cuadernos de prácticas

Cada cuaderno se abre en Google Colab con el badge `Open In Colab`. Colab ya incluye numpy, pandas, scikit-learn, matplotlib, transformers y PyTorch, así que la mayoría se ejecuta sin instalar nada.

| Cuaderno | Estado | Requisitos externos |
| --- | --- | --- |
| `practica_1_teachable_machine_javascript.ipynb` | Escrito y verificado | Cambiar `MODEL_URL` por la URL de tu modelo exportado a TensorFlow.js. El cuaderno genera `index.html`, `script.js` y `style.css` al ejecutarlo. |
| `practica_2_analisis_de_sentimientos.ipynb` | Ejecutado sin errores | Ninguno. Descarga el modelo público `pysentimiento/robertuito-sentiment-analysis`. |
| `practica_3_k_means.ipynb` | Ejecutado sin errores | Ninguno. |
| `practica_4_teachable_machine_python.ipynb` | Código verificado | Subir a Colab tu `keras_model.h5` y `labels.txt` exportados desde Teachable Machine. Hay imágenes de prueba (`incidente.png`, `imagen_clara.png`, `imagen_ambigua.png`, `imagen_ajena.png`) y un `labels.txt` de ejemplo. |
| `practica_5_regresion_lineal.ipynb` | Ejecutado sin errores | Ninguno. Descarga el CSV público de Zenodo. |
| `practica_8_aws_rekognition.ipynb` | Código verificado | Credenciales AWS temporales y `faces.jpg`. Configura las claves en **Colab Secrets** (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_BUCKET`, `AWS_REGION`); el cuaderno las lee desde ahí. `.env.example` es solo una plantilla local. No subas credenciales reales al repositorio. Funciona solo en Colab (`google.colab.patches`). |

## Aviso

Los modelos entrenados, las credenciales AWS y las capturas de la memoria son datos personales de cada entrega: no están incluidos y deben aportarse antes de ejecutar esos cuadernos. Las imágenes incluidas son solo ejemplos sintéticos para probar la estructura del código.
