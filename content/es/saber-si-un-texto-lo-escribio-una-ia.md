---
title: "Cómo saber si un texto lo escribió una IA (y si fiarte de los detectores)"
description: "Qué pueden y qué no pueden demostrar detectores como Turnitin, Compilatio o GPTZero, qué pistas mirar en un trabajo o un correo y qué hacer si te acusan de usar IA sin haberlo hecho."
date: 2026-12-07
key: tell-if-text-was-written-by-ai
tags: [deteccion-de-ia, estudiantes, profesores, escritura, turnitin, compilatio, gptzero, principiantes]
cover: /images/saber-si-un-texto-lo-escribio-una-ia.svg
coverAlt: "Un folio de texto bajo una lupa con un signo de interrogación, junto a una línea de tiempo con esquema, borradores y versión final"
---

Te llega un trabajo de clase, una carta de presentación o una reseña que suena demasiado pulida y te preguntas si la escribió una persona o ChatGPT. O estás al otro lado: eres estudiante, has hecho el trabajo tú solo y el profesor te dice que el detector lo marca como "generado por IA". En los dos casos conviene saber qué se puede comprobar de verdad hoy y qué no.

> **Respuesta rápida (a diciembre de 2026):** ninguna herramienta puede **demostrar** con seguridad que un texto lo escribió una IA. Los detectores que usan universidades e institutos, como **Turnitin** y **Compilatio Magister+**, y los que puede usar cualquiera, como **GPTZero** (plan gratuito de 10.000 palabras al mes), dan una **probabilidad**, no una prueba, y a veces marcan textos escritos por personas. La propia OpenAI retiró su detector en 2023 por su "baja precisión". La prueba más sólida es el **proceso de escritura**: borradores, historial de versiones, apuntes y que el autor sepa explicar lo que escribió. Usa el porcentaje de un detector como motivo para hacer preguntas, nunca como veredicto.

## Qué pueden hacer los detectores de IA (y qué no)

Los detectores de texto generado por IA analizan patrones estadísticos: lo previsible que es cada palabra siguiente, cuánto varían la longitud y la estructura de las frases y otros rasgos de estilo que suelen diferenciar a un modelo de lenguaje de una persona. El resultado es un porcentaje del tipo "65 % posiblemente generado por IA".

Ese número tiene límites importantes:

- **Es una estimación, no una huella dactilar.** A diferencia de un detector de plagio, no hay un texto original con el que comparar. Compilatio lo explica en su ayuda: puede mostrar lado a lado las coincidencias de plagio, pero no puede aportar una prueba objetiva de uso de IA.
- **Marca textos humanos.** Un estilo formal, sencillo o muy "correcto" puede parecer de máquina. En un [estudio de Stanford de 2023](https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers), siete detectores clasificaron como IA el 61 % de las redacciones del examen TOEFL escritas por hablantes no nativos de inglés. El estudio era en inglés, pero la lección vale para cualquiera que escriba en un idioma que no es el suyo, o con un estilo muy académico.
- **La IA se cuela.** Ese mismo estudio vio que bastaba con pedirle a ChatGPT un lenguaje más literario para engañar a los detectores. Retocar el texto a mano, parafrasearlo o traducirlo tiene un efecto parecido.
- **Ni sus creadores lo consiguen.** El [clasificador de OpenAI](https://openai.com/blog/new-ai-classifier-for-indicating-ai-written-text/) solo detectaba el 26 % de los textos escritos por IA en sus pruebas y marcaba por error el 9 % de los textos humanos. OpenAI lo cerró en julio de 2023.
- **Los textos cortos son aún menos fiables.** Turnitin, por ejemplo, necesita al menos 300 palabras de texto en prosa para dar un resultado.

## Los detectores más usados, comparados

| Herramienta | Para quién | Qué saber (a diciembre de 2026) |
|---|---|---|
| **Turnitin** | Universidades y centros educativos | Analiza textos en **español** desde septiembre de 2024 (además de inglés y japonés). El indicador de IA lo ven el profesorado y la administración, no el estudiante, salvo que el profesor lo comparta. Necesita 300 palabras o más. Los resultados entre el 1 % y el 19 % se muestran solo con un asterisco (*%) porque ahí los falsos positivos son más probables. Turnitin dice que la puntuación no debe ser la única base para sancionar a un estudiante. |
| **Compilatio Magister+** | Muy extendido en universidades de España y Latinoamérica | Da un porcentaje de 0 a 100 % de texto "potencialmente" generado por IA y señala los pasajes en la página de *Puntos de interés*. Su ayuda reconoce que ningún detector puede presumir de una fiabilidad del 100 % y lo presenta como una herramienta de apoyo a la decisión, no como prueba. |
| **GPTZero** | Cualquiera; popular entre docentes | Plan gratuito: 10.000 palabras al mes, hasta 10.000 caracteres por análisis y un análisis avanzado gratis. Los planes de pago (en dólares) amplían los límites y añaden detección de plagio. Consulta los precios actuales en gptzero.me. |
| **Google SynthID** | Comprobar contenido creado con la IA de Google | Google añade una marca de agua invisible a lo que genera su IA. En la app Gemini puedes subir una **imagen, un vídeo o un audio** y preguntar "¿Se ha generado por IA?". No hay un comprobador público de **texto** en la app, y en el texto la marca se debilita si se reescribe o se traduce. |
| **Grammarly Authorship** | Quien quiere demostrar que su texto es suyo | Gratis en Grammarly Free y Pro. Se activa de forma voluntaria: registra lo que escribes, pegas o pides a la IA en Google Docs, Microsoft Word o el editor de Grammarly, y genera un informe y una reproducción del proceso que tú decides compartir. |

Fíjate en el patrón: las herramientas que **adivinan** a partir del texto terminado son las menos fiables. Las que **registran cómo se hizo** el texto (historial de versiones, marcas de agua, seguimiento del proceso) aportan pruebas mucho más sólidas.

## Pistas de que un texto puede ser de una IA

Ninguna señal demuestra nada por sí sola, y mucha gente escribe así. Pero si coinciden varias, merece la pena mirar con más calma:

1. **Contenido genérico que podría firmar cualquiera.** Muchas frases razonables y pocos detalles concretos: sin nombres, fechas, cifras, lugares ni motivos personales que solo conocería quien lo escribe.
2. **Datos o fuentes que no existen.** La IA puede inventarse citas, estadísticas y referencias bibliográficas con aspecto real. Busca dos o tres. Una referencia inventada es de las pistas más fuertes que hay.
3. **Un cambio brusco de voz.** El texto no se parece en nada a los correos, los trabajos anteriores o la forma de hablar de esa persona.
4. **No responde exactamente a lo que se pidió.** Es fluido y va del tema, pero ignora el enfoque concreto del enunciado, lo que se vio en clase o los requisitos de la oferta de trabajo.
5. **Restos de chatbot.** Frases como "Como modelo de lenguaje...", "¡Claro! Aquí tienes..." o "Espero que te sea útil" que se han quedado al copiar y pegar.
6. **Español "neutro" que no encaja.** Un estudiante de Madrid que de repente escribe "computadora" y "ustedes" sin motivo, o uno de México que usa "ordenador" y "vosotros". No prueba nada (mucha gente lee y escribe en varias variantes), pero puede indicar texto copiado de otra parte.
7. **Estructura demasiado uniforme.** Todos los párrafos del mismo largo, listas de tres elementos y una conclusión que repite la introducción.

Desconfía de los "trucos" que circulan por redes, como ciertas palabras o el uso de rayas. Los modelos cambian rápido y mucha gente usa esas mismas palabras.

## Cómo comprobarlo de forma justa (para profesores, jefes y editores)

Si sospechas que alguien ha usado IA, este método es más fiable que cualquier detector y más justo con quien escribió el texto:

1. **Ten claras las normas.** ¿La IA estaba prohibida, permitida para buscar ideas o permitida si se declara? No puedes exigir una norma que no se comunicó. Revisa también la normativa de tu centro o universidad sobre IA.
2. **Usa el porcentaje para abrir una conversación.** Pasa el detector si quieres, pero no actúes solo por el número. Tanto Turnitin como Compilatio lo dicen expresamente.
3. **Pide ver el proceso.** Borradores, esquemas, apuntes, fuentes consultadas o el historial de versiones del documento. En Google Docs: *Archivo* > *Historial de versiones* > *Ver historial de versiones*. En Word para Microsoft 365: *Archivo* > *Información* > *Historial de versiones*. Escribir de verdad suele dejar un rastro de cambios.
4. **Habla del trabajo.** Pide que te explique el argumento principal, por qué eligió una fuente o qué cambiaría. Quien ha escrito algo suele poder defenderlo. Es la misma lógica que una defensa de TFG o de tesis.
5. **Comprueba los datos y las referencias.** Una fuente inventada es una prueba concreta; un porcentaje alto, no.

Para que el mal uso de la IA sea menos probable desde el principio, diseña tareas que a la IA se le dan mal: que pidan experiencia personal, ejemplos locales o de lo visto en clase, borradores hechos en el aula o una breve defensa oral.

## Si te acusan de usar IA y no lo hiciste

Que te acusen de algo que no has hecho genera mucha ansiedad. Mantén la calma y reúne pruebas:

1. **Pregunta en qué se basa la acusación.** Si solo es un porcentaje del detector, recuerda con educación que estos programas dan falsos positivos y que los propios fabricantes, como Turnitin y Compilatio, dicen que su resultado no es una prueba.
2. **Enseña el historial de versiones.** Google Docs y Word guardan una línea de tiempo con tus cambios. Haz capturas de los momentos clave o exporta las versiones.
3. **Lleva borradores y apuntes.** Esquemas, versiones anteriores, pestañas de búsqueda, apuntes a mano y fotos de ellos: todo suma.
4. **Ofrécete a explicar tu trabajo.** Repasa en persona tu argumento y tus fuentes. Suele ser la prueba más convincente.
5. **Para los próximos trabajos, deja rastro.** Escribe en Google Docs o Word para que se guarde el historial, o activa una herramienta como Grammarly Authorship para tener una reproducción que puedas compartir.
6. **Sigue el procedimiento de revisión o reclamación** de tu centro o empresa si el asunto va a más, y guarda copia de todo lo que entregues.

Si usaste IA donde estaba permitido, explica cómo (por ejemplo: "Usé ChatGPT para proponer un esquema y luego escribí yo todos los párrafos"). Cada vez más universidades piden exactamente este tipo de declaración.

## Prompts para revisar un texto sospechoso

Un chatbot no sabe quién escribió un texto mejor que un detector, así que no le preguntes "¿esto lo ha escrito una IA?". Lo que sí puede hacer es ahorrarte tiempo en las comprobaciones que importan:

```
Aquí tienes un trabajo: [pega el texto]. No juzgues si lo escribió una IA.
Haz una lista de todas las afirmaciones, datos, citas y fuentes que menciona,
para que yo pueda comprobar cada una.
```

```
Soy profesor/a. Este es el trabajo de un estudiante: [pega el texto].
Escribe 5 preguntas abiertas que pueda hacerle en una conversación de 5 minutos
para comprobar que entiende su propio argumento y cómo eligió sus fuentes.
```

```
Soy estudiante y el detector ha marcado mi trabajo como escrito por IA,
pero lo hice yo. Ayúdame a redactar un correo breve y respetuoso a mi profesor/a
pidiendo hablarlo y ofreciendo enseñar mi historial de versiones y mis borradores.
```

## Preguntas frecuentes

**¿ChatGPT puede saber si un texto lo escribió ChatGPT?**
No. Los chatbots no guardan un registro de lo que escriben para otras personas ni reconocen su propio estilo de forma fiable. Si le preguntas "¿esto lo escribiste tú?", te dará una suposición que suena segura, no una prueba.

**¿Cuál es el detector de IA más fiable?**
Cada empresa publica sus propias cifras de precisión, pero los resultados independientes varían según la longitud del texto, el tema, el idioma y si se ha editado. Trata cualquier porcentaje, de cualquier herramienta, como una probabilidad. El historial de versiones y los borradores son más fiables que cualquier detector.

**¿Los detectores funcionan igual de bien en español?**
No hay garantía. Turnitin usa un modelo específico para español desde 2024, pero las mismas limitaciones se aplican a cualquier detector y cualquier idioma: textos cortos, editados o traducidos son más difíciles de clasificar. Si un texto se escribió en inglés con IA y luego se tradujo, el resultado es todavía menos fiable.

**¿GPTZero es gratis?**
Sí. A diciembre de 2026 tiene un plan gratuito con 10.000 palabras al mes y hasta 10.000 caracteres por análisis. Los planes de pago amplían esos límites y añaden funciones como la detección de plagio.

**¿Puedo ver mi porcentaje de IA en Turnitin?**
Normalmente no. Turnitin muestra el indicador de escritura con IA solo al profesorado y a la administración, aunque tu profesor puede decidir compartir el informe contigo.

**¿Se puede detectar un texto de IA parafraseado o traducido?**
Con menos fiabilidad. Reescribir, usar parafraseadores o traducir reduce la detección, y es una de las razones por las que un detector no puede demostrar nada ni en un sentido ni en otro.

**¿Puedo comprobar si una imagen o un vídeo está hecho con IA?**
En parte. En la app Gemini puedes subir una imagen, un vídeo de menos de 90 segundos o un audio y comprobar si lleva la marca de agua SynthID de Google, que indica que se creó o editó con la IA de Google. Si no aparece, puede haberlo creado la IA de otra empresa.

**¿Es ilegal usar IA para escribir?**
En general, no. Pero los centros educativos, las editoriales, las empresas y los concursos ponen sus propias normas, y saltárselas puede tener consecuencias serias, desde suspender un trabajo hasta perder un premio. Si usas IA, revisa las normas y decláralo cuando te lo pidan.

Si quieres usar la IA de forma honesta para tus estudios, lee [cómo estudiar con IA](/ai-tools-guide/es/estudiar-con-ia/) y [cómo corregir textos con IA](/ai-tools-guide/es/corregir-textos-con-ia/).
