---
title: "Cómo hacer un presupuesto personal con IA (+ prompts)"
description: "Usa ChatGPT, Claude o Gemini para convertir los movimientos de tu banco en un presupuesto mensual: qué compartir, prompts, un ejemplo y cómo revisar las cuentas."
date: 2027-01-01
key: budget-with-ai
tags: [finanzas-personales, presupuesto, hojas-de-calculo, chatgpt, claude, gemini, principiantes]
cover: /images/hacer-un-presupuesto-con-ia.svg
coverAlt: "Una lista de movimientos bancarios de enero que se convierte en un gráfico circular de presupuesto con básicos, caprichos y ahorro"
---

Enero es el mes en que casi todos decimos "este año voy a controlar mis gastos". Lo difícil no es la intención, sino la parte aburrida: repasar decenas de cargos del banco, clasificarlos, sumar y decidir cuánto puedes gastar en cada cosa. Esa parte la hace muy bien un chatbot de IA gratuito. Lo que no sabe es qué te importa a ti, y a veces se equivoca con las sumas, así que las decisiones y la comprobación final siguen siendo tuyas.

> **Respuesta rápida (a enero de 2027):**
> 1. **Descarga los movimientos** del último mes (mejor tres) desde la web o la app de tu banco, en Excel o CSV.
> 2. **Borra lo que sobra:** números de cuenta y tarjeta, tu nombre y las transferencias entre tus propias cuentas.
> 3. **Súbelo a ChatGPT, Claude o Gemini** (los planes gratuitos aceptan archivos, con límites diarios) y pide que agrupe los gastos por categorías y calcule los totales "usando código".
> 4. **Pide un presupuesto** a partir de tu sueldo neto y **una sola meta** de ahorro o deuda.
> 5. **Pásalo a una hoja de cálculo** y compara al menos un total con tu extracto antes de fiarte.

## Qué puede hacer la IA por tu presupuesto (y qué no)

| Lo hace bien | No lo hace bien |
|---|---|
| Clasificar cientos de movimientos en segundos | Saber qué gastos son importantes para ti |
| Detectar suscripciones y cargos recurrentes | Sumar largas listas sin errores, salvo que calcule con código |
| Proponer un reparto inicial (por ejemplo, 50/30/20) | Darte asesoramiento fiscal, de deudas o de inversión personalizado |
| Crear plantillas y fórmulas para Excel o Google Sheets | Recordar el mes pasado si no le vuelves a dar los datos |
| Explicar métodos de ahorro con palabras sencillas | Ver tu cuenta bancaria (no tiene acceso a ella) |

Piensa en la IA como un ayudante muy rápido que no te conoce de nada: ordena y propone; tú decides los objetivos.

## Paso 1: saca los movimientos de tu banco

La mayoría de los bancos de España y de Latinoamérica permiten descargar los movimientos de la cuenta y de la tarjeta desde la banca en línea, normalmente en un apartado como **Movimientos**, **Consultas** o **Extractos**, con un botón de **Descargar** o **Exportar**. Si puedes elegir formato, escoge **Excel o CSV**: una tabla es mucho más fácil de leer para la IA que un PDF.

Un mes completo sirve para empezar, pero con **tres meses** verás una imagen más real, porque hay gastos que no llegan todos los meses: el seguro del coche, el IBI, la matrícula del colegio, la cuota anual de la tarjeta o el predial.

¿Tu banco no exporta? Puedes escribir una lista aproximada ("alquiler 750, súper unos 300, móvil 15...") o pegar las líneas copiadas del extracto. Un presupuesto hecho con estimaciones es mejor que ninguno.

## Paso 2: quita lo que la IA no necesita

Antes de subir el archivo, ábrelo y elimina:

- Números completos de cuenta, IBAN, CLABE o tarjeta.
- Tu nombre, dirección y DNI, CURP, RUT o similar si aparecen.
- Las transferencias entre tus propias cuentas (si no, cuentas el mismo dinero dos veces).
- Cualquier cosa que no quieras que quede guardada en el historial del chat.

A la IA le bastan **fecha, concepto e importe**. Si prefieres no compartir los nombres reales de los comercios, cámbialos antes por la categoría que tú elijas.

Por defecto, los chatbots para consumidores pueden usar tus conversaciones para mejorar sus modelos, y todos tienen un ajuste para desactivarlo. Lo explicamos paso a paso en [cómo evitar que la IA entrene con tus chats](https://hwancole.github.io/ai-tools-guide/es/evitar-que-la-ia-entrene-con-tus-chats/).

## Paso 3: sube el archivo y clasifica los gastos

Los tres grandes chatbots aceptan hojas de cálculo, pero los límites cambian a menudo. A enero de 2027, según sus páginas de ayuda:

| Chatbot | Hojas de cálculo | Límites que importan |
|---|---|---|
| **ChatGPT** | CSV, Excel y otros formatos | Las hojas de cálculo pueden ocupar unos 50 MB según el tamaño de las filas; en el plan gratuito, hasta 3 archivos al día |
| **Claude** | CSV y XLSX | Hasta 20 archivos por chat y 500 MB por archivo; para subir XLSX hay que activar la ejecución de código y creación de archivos en los ajustes |
| **Gemini** | La mayoría de tipos de archivo | Hasta 10 archivos por mensaje y 100 MB cada uno, "según disponibilidad" |

Un mes de movimientos ocupa muy poco, así que no tendrás problemas de tamaño. Si la subida falla, pega las filas directamente en el chat.

Después, usa el primer prompt de la lista siguiente.

## Prompts para copiar y pegar

**1. Clasificar un mes de gastos**

> Te adjunto los movimientos de mi cuenta de [mes]. Las columnas son fecha, concepto e importe; los importes negativos son gastos. Agrupa cada movimiento en estas categorías: vivienda, suministros (luz, agua, gas, internet), supermercado, comer fuera, transporte, seguros, suscripciones, compras, salud, deudas y préstamos, ahorro y otros. Muéstrame una tabla con el total y el porcentaje del gasto de cada categoría, y haz una lista aparte con los movimientos que no sepas clasificar para que yo decida. Calcula los totales usando código.

**2. Encontrar suscripciones y cargos recurrentes**

> Con los mismos movimientos, enumera todos los cargos que parezcan recurrentes (mismo comercio, importe parecido, fechas regulares). Para cada uno, indica el importe, cada cuánto se repite y cuánto cuesta al año. Marca los que parezcan duplicados o pruebas gratuitas que se han convertido en pago.

**3. Preparar el presupuesto**

> Mi sueldo neto es de [importe] al mes. Mis gastos fijos son [lista]. Mi objetivo es [ahorrar X al mes / pagar una tarjeta de X / tener un fondo de emergencia de X antes de fecha]. Con mis gastos reales de la tabla anterior, propón un presupuesto mensual con un límite para cada categoría. Señala dónde tendría que recortar respecto al mes pasado y que los recortes sean realistas, no extremos.

**4. Probar un método**

> Explica en pocas frases la regla 50/30/20 y el presupuesto base cero. Después aplica los dos a mis números y enséñame ambos presupuestos uno al lado del otro para que elija.

**5. Convertirlo en una hoja de cálculo**

> Crea una plantilla de presupuesto para [Excel / Google Sheets] con columnas de categoría, importe previsto, importe real y diferencia. Incluye las fórmulas de la columna de diferencia, una fila de totales y una celda que muestre cuánto de mi sueldo queda sin asignar. Dime exactamente en qué celdas va cada fórmula y usa el formato de mi país (separador decimal con coma y punto y coma en las fórmulas, si aplica).

**6. Revisión de fin de mes**

> Este es mi presupuesto del mes pasado y estos son los movimientos de este mes. Compara el gasto real con cada límite, dime en qué tres categorías me he pasado y por cuánto, y sugiéreme un único cambio concreto para el mes que viene.

Si te atascas con las fórmulas, tenemos una guía para [crear fórmulas de Excel con IA](https://hwancole.github.io/ai-tools-guide/es/formulas-excel-con-ia/).

## Ejemplo: un presupuesto sencillo a partir de un mes

Imagina un sueldo neto de 1.800 € al mes y que pides un presupuesto con la regla 50/30/20. La IA podría devolver algo así:

| Categoría | Mes pasado | Presupuesto propuesto |
|---|---|---|
| Alquiler y suministros | 860 € | 860 € |
| Supermercado | 310 € | 280 € |
| Transporte | 60 € | 60 € |
| Seguros y móvil | 50 € | 50 € |
| **Subtotal básicos** | **1.280 €** | **1.250 €** |
| Comer fuera y ocio | 230 € | 140 € |
| Suscripciones | 45 € | 25 € |
| Ropa y compras | 125 € | 25 € |
| **Subtotal caprichos** | **400 €** | **190 €** |
| **Ahorro** | **120 €** | **360 €** |

Es un ejemplo, no un consejo. Lo útil es la forma: la IA te enseña adónde fue el dinero y propone un plan que puedes aceptar, cambiar o rechazar línea a línea. Fíjate en que los básicos suponen casi el 70 % del sueldo, muy por encima del 50 % de la regla, porque el alquiler no baja de un día para otro. Para llegar al 20 % de ahorro, el plan recorta casi todo en caprichos, y quizá eso no sea sostenible. Una buena respuesta debería avisarte de esa tensión y ofrecerte alternativas (por ejemplo, empezar ahorrando un 10 %) en lugar de forzar los números.

Lo mismo funciona en cualquier moneda. Si cobras en pesos, soles o dólares, díselo al principio ("todos los importes están en pesos mexicanos") para que no mezcle símbolos ni formatos.

## ¿Puede ChatGPT conectarse a mi cuenta del banco?

En Estados Unidos, sí. OpenAI lanzó en 2026 una función llamada **Finances** que conecta cuentas bancarias, tarjetas e inversiones a ChatGPT a través de Plaid y muestra un panel de gastos y suscripciones al que puedes hacer preguntas. Según la información disponible a diciembre de 2026, está abierta a usuarios de Estados Unidos en los planes Free, Go, Plus y Pro, y **no se ha anunciado para otros países**. Si vives en España o en Latinoamérica, no podrás usarla por ahora.

No pasa nada: el método del archivo funciona con cualquier chatbot y tiene una ventaja, que tú decides exactamente qué datos compartes y cuáles no.

## Cómo comprobar las cuentas de la IA

Los chatbots pueden leer mal una fila o equivocarse al sumar, sobre todo con listas largas. Antes de fiarte del presupuesto:

- **Compara un total con tu extracto.** Suma tú una categoría o compara el gasto total con la cifra que da tu banco para ese mes.
- **Pide que calcule con código.** ChatGPT, Claude y Gemini pueden ejecutar cálculos sobre los archivos que subes; pedir "calcula usando código" reduce los errores.
- **Vigila los signos y los decimales.** Algunos bancos muestran los gastos en negativo y otros en positivo con otra columna. En español, la coma decimal y el punto de los miles pueden confundir a la IA: si ves un "1,500" donde debería haber "1.500", díselo.
- **Busca devoluciones y traspasos.** Una devolución contada como ingreso o un traspaso a tu cuenta de ahorro contado como gasto descuadran una categoría.
- **Lee la lista de dudas.** Los conceptos raros del banco ("COMPRA TARJ. 1234...") son donde se esconden los errores de clasificación.

## Cómo mantenerlo cada mes

Un presupuesto solo funciona si lo vuelves a mirar. Una rutina sencilla:

1. A principio de mes, ten a mano la hoja con los límites del mes.
2. A final de mes, descarga los movimientos y usa el prompt de **revisión de fin de mes**.
3. Ajusta una o dos categorías, no todo a la vez.

Como los chatbots no siempre recuerdan las conversaciones anteriores, pega cada mes la tabla del presupuesto anterior o guarda todo en un proyecto de ChatGPT o de Claude para tener los archivos juntos. Si tu propósito de este año es ahorrar, también te puede servir nuestra guía para [cumplir tus propósitos de Año Nuevo con IA](https://hwancole.github.io/ai-tools-guide/es/propositos-de-ano-nuevo-con-ia/).

## Preguntas frecuentes

**¿Es seguro subir mi extracto bancario a ChatGPT?**
Quita antes los números de cuenta y tus datos personales, y desactiva el entrenamiento con tus chats en los ajustes si no quieres que se usen. Para hacer un presupuesto, el chatbot solo necesita fechas, conceptos e importes.

**¿Qué IA es mejor para hacer un presupuesto?**
Para clasificar un archivo de movimientos y proponer un presupuesto, ChatGPT, Claude y Gemini cumplen en sus planes gratuitos. Las diferencias están sobre todo en los límites de subida de archivos.

**¿La IA me puede dar consejos financieros?**
Puede explicarte métodos de ahorro y hacer simulaciones con tus números, pero no es un asesor financiero y no conoce toda tu situación. Para decisiones sobre deudas, hipotecas, impuestos o inversiones, consulta con un profesional.

**¿Y si mi banco solo me da el extracto en PDF?**
Sube el PDF y pide: "extrae todos los movimientos en una tabla con fecha, concepto e importe". Comprueba que el número de filas coincide con el extracto antes de clasificar.

**¿Puedo usarlo con mi app de finanzas?**
Sí. Muchas apps de control de gastos permiten exportar los movimientos a Excel o CSV, así que puedes usar los mismos prompts con esos datos.

**¿La IA me puede crear la hoja de cálculo ya hecha?**
Sí. Pide una plantilla con fórmulas (prompt 5). ChatGPT y Claude también pueden generar un archivo de Excel descargable si se lo pides.

## Fuentes

- [Ayuda de OpenAI: preguntas frecuentes sobre la subida de archivos](https://help.openai.com/en/articles/8555545-file-uploads-faq)
- [Ayuda de Claude: subir archivos a Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude)
- [Ayuda de Gemini: subir y analizar archivos](https://support.google.com/gemini/answer/14903178)
- [OpenAI: ChatGPT para finanzas personales](https://openai.com/index/personal-finance-chatgpt/) (mayo de 2026)
- [Plain AI Daily: qué planes tienen ChatGPT Finances](https://plainaidaily.com/explained/chatgpt-personal-finance-explained) (actualizado en diciembre de 2026)
