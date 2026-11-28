## Este es el tipo de mi proyecto:
> Bot de Discord con Inteligencia Artificial (Visión por Computadora) capaz de analizar imágenes enviadas por los usuarios y clasificarlas mediante un modelo entrenado de aprendizaje automático.

## Las bibliotecas que voy a utilizar:
- [discord.py](https://readthedocs.io) - Para crear el bot, gestionar comandos y recibir imágenes desde los canales de Discord.
- [TensorFlow / Keras](https://tensorflow.org) - Para cargar el modelo entrenado (`.h5`) y realizar las predicciones de clasificación de imágenes.
- [Pillow (PIL)](https://readthedocs.io) - Para abrir, redimensionar y preparar las imágenes antes de pasarlas al modelo de IA.
- [NumPy](https://numpy.org) - Para convertir las imágenes en arreglos numéricos y normalizar los píxeles.
- [python-dotenv](https://pypi.org) - Para proteger y cargar el token secreto del bot desde un archivo `.env`.

## Referencias útiles:
- [Ejemplos oficiales de discord.py](https://github.com) - Repositorio oficial con ejemplos de código para manejar comandos, eventos y archivos adjuntos en Discord.
- [Teachable Machine con Python](https://github.com) - Código de referencia de Google para integrar modelos exportados desde Teachable Machine en aplicaciones de Python.

## Los artículos de la guía que me ayudarán durante el desarrollo
Guía oficial que explica cómo detectar si un mensaje en Discord tiene archivos adjuntos (`ctx.message.attachments`) y cómo descargarlos localmente... [Documentación sobre Attachments en discord.py](https://readthedocs.ioapi.html#discord.Attachment)

Artículo paso a paso que detalla cómo cargar un modelo de clasificación de imágenes de Keras y procesar los resultados de confianza... [Guía de clasificación de imágenes con TensorFlow](https://tensorflow.org)
