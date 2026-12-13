# Dei Primera

Dei es un proyecto personal de inteligencia artificial que nace de mi curiosidad por la tecnología, la robótica y la posibilidad de construir algo propio.

Mi intención no es desarrollar únicamente otro chatbot, sino una inteligencia artificial con una identidad definida, personalidad propia, memoria persistente y capacidad de ampliar sus conocimientos con el tiempo.

Espero que en un futuro Dei pueda aprender mediante libros, documentos, conversaciones e investigaciones, identificar sus propias limitaciones de conocimiento y proponer nuevos temas de estudio.

También me gustaría que pudiera interactuar con diferentes sistemas operativos, utilizar herramientas, realizar tareas cotidianas y comunicarse mediante texto y voz.

A largo plazo, espero llevar el proyecto más allá de una computadora, integrándolo con dispositivos móviles, servidores personales, televisores, sistemas de automatización doméstica y dispositivos electrónicos de desarrollo propio.

Sé que es una idea bastante ambiciosa y que todavía queda muchísimo trabajo por hacer, pero precisamente eso es lo que me motiva a continuar desarrollándola.

## Sobre mí

Soy un estudiante que está aprendiendo a programar y este es mi primer proyecto de esta magnitud.

Quiero ser completamente transparente: gran parte del código ha sido desarrollado con ayuda de herramientas de inteligencia artificial. Todavía tengo mucho que aprender y soy consciente de que el proyecto puede contener errores, malas prácticas y decisiones técnicas mejorables.

No pretendo presentarme como un programador experimentado ni atribuirme conocimientos que todavía no tengo.

He decidido publicar Dei en GitHub porque quiero aprender de personas con experiencia real en programación y continuar mejorando el proyecto.

## Información técnica

Dei está desarrollada principalmente en Python 3.12 y utiliza una arquitectura modular que busca mantener separados el modelo de lenguaje, la memoria, la personalidad, la biblioteca y la interfaz gráfica.

El objetivo de esta separación es permitir que el modelo de lenguaje pueda sustituirse sin perder la información acumulada ni la identidad configurada.

Actualmente, Dei cuenta con un sistema de memoria persistente mediante SQLite, recuperación de información documental, una interfaz gráfica de escritorio y diferentes opciones de configuración.

### Modelos de lenguaje

Dei puede funcionar de manera local mediante Ollama, utilizando los recursos de la propia computadora sin depender de una conexión permanente a internet.

No está diseñada para depender exclusivamente de un modelo o familia de modelos.

Como alternativa a la inferencia local, el proyecto contempla la compatibilidad con servicios externos mediante API, entre ellos:

- OpenAI
- Groq
- Anthropic (Claude)
- Google Gemini
- Otros proveedores compatibles

El uso de servicios externos puede requerir una clave API, conexión a internet y, dependiendo del proveedor, créditos o una suscripción.

### Compatibilidad

El proyecto está diseñado para funcionar principalmente en Windows y Linux.

Uno de mis objetivos es mantener un consumo de recursos relativamente bajo, permitiendo utilizar Dei tanto en computadoras modestas como en equipos de alto rendimiento y servidores dedicados.

El rendimiento dependerá principalmente del modelo seleccionado y del hardware disponible.

## Instalación

### Requisitos

- Python 3.12.
- Ollama, si se desea utilizar un modelo local.
- Dependencias de Python incluidas en el proyecto.
- Un modelo de lenguaje compatible.
- Una clave API si se utiliza un proveedor externo.

Python puede descargarse desde:

https://www.python.org/downloads/

Ollama puede descargarse desde:

https://ollama.com/download

### Instalación de dependencias

Una vez descargado el repositorio, abre una terminal dentro de la carpeta del proyecto e instala las dependencias:

```bash
python -m pip install -r requirements.txt
```

En Linux puede ser necesario utilizar `python3` en lugar de `python`, además de instalar las dependencias gráficas correspondientes.

### Funcionamiento local

Instala Ollama y descarga un modelo compatible con los recursos de tu computadora.

Por ejemplo:

```bash
ollama pull qwen2.5:1.5b
```

Para equipos con mejores prestaciones también se pueden utilizar modelos más grandes.

### Ejecución

Desde la carpeta principal del proyecto:

```bash
python main.py
```

Selecciona y configura el modelo desde las opciones disponibles en Dei.

Si prefieres utilizar una API externa, configura el proveedor correspondiente y sus credenciales.

Nunca compartas públicamente tus claves API.

## Objetivos

- Inteligencia artificial de funcionamiento local.
- Identidad y personalidad originales.
- Memoria permanente e independiente del modelo.
- Aprendizaje mediante documentos y conversaciones.
- Curiosidad artificial y objetivos de aprendizaje.
- Compatibilidad con diferentes modelos y proveedores.
- Optimización para computadoras con recursos limitados.
- Acceso controlado a herramientas del sistema.
- Reconocimiento y síntesis de voz.
- Integración con Windows, Linux y Android.
- Funcionamiento mediante servidores personales.
- Automatización doméstica.
- Integración con dispositivos físicos y sensores.

## D'eye

Como parte de la visión a largo plazo de Dei, también tengo pensado desarrollar una familia de dispositivos inteligentes llamada D'eye.

Estos dispositivos podrían recopilar información ambiental, monitorear condiciones agrícolas, registrar vibraciones, funcionar como asistentes de voz y comunicarse con un servidor central.

Por ahora, D'eye es un proyecto futuro. Mi prioridad actual es conseguir que Dei sea estable, confiable y funcional antes de comenzar con el desarrollo de hardware.

## Estado del proyecto

Dei se encuentra actualmente en una etapa temprana de desarrollo.

Algunas funcionalidades todavía son experimentales y otras requieren mejoras importantes, especialmente en la recuperación de conocimientos, la comprensión documental, la optimización y la consistencia de las respuestas.

No considero que sea un producto terminado, sino un proyecto que seguirá evolucionando conforme adquiera más conocimientos y experiencia.

## Contribuciones

Cualquier crítica constructiva, recomendación, corrección o contribución será bienvenida.

Si encuentras algo mal implementado, una manera más eficiente de hacer las cosas o simplemente tienes alguna idea interesante, agradecería mucho que la compartieras mediante Issues o Pull Requests.

Mi intención al publicar este proyecto es aprender de otros desarrolladores, comprender mejor el código y mejorar progresivamente mis habilidades.

Dei todavía tiene un largo camino por recorrer, al igual que yo como desarrollador.

Gracias por dedicar parte de tu tiempo a conocer mi proyecto.
