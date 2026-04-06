# Referencia principal para `cid0.cid`

Para la construcción del diccionario inicial `cid0.cid` se utilizó como referencia principal el conjunto de datos **SUTLEX-ESP (Spanish Subtitle Lexical Database)**.

SUTLEX-ESP es una base léxica de frecuencia del español elaborada a partir de subtítulos de cine y televisión, orientada a reflejar con mayor fidelidad el uso cotidiano y contemporáneo del idioma.

A partir de este recurso se tomó un subconjunto de las entradas más frecuentes como base para la definición inicial de `cid0.cid`. Esta selección se utilizó como guía práctica de frecuencia, no como una restricción rígida del sistema.

## Autores del estudio

El recurso **SUTLEX-ESP** fue desarrollado por:

- Fernando Cuetos
- María González-Nosti
- Analía Barbón
- Marc Brysbaert

## Enlaces de interés

- Archivo del recurso en OSF: <https://osf.io/xp6sz/>
- Registro institucional del estudio: <https://digibuo.uniovi.es/dspace/handle/10651/6265>
- Artículo del estudio (PDF): <https://files.eric.ed.gov/fulltext/EJ954706.pdf>


# Aviso sobre licencia y reutilización

CID es un sistema de escritura, mientras que el repositorio oficial contiene una implementación concreta de dicho sistema.

La idea general de CID puede servir como base para estudios, reinterpretaciones o implementaciones propias, siempre que se reconozca adecuadamente su autoría y procedencia.

Sin perjuicio de lo anterior, todo el contenido distribuido dentro del repositorio oficial —incluyendo, entre otros, código fuente, documentación, archivos de configuración y materiales asociados— queda sujeto a la licencia aplicable al propio repositorio.

En consecuencia, cualquier acto de uso, reproducción, modificación, distribución o redistribución de tales contenidos deberá ajustarse a los términos de dicha licencia.

Este texto tiene únicamente finalidad informativa y no reemplaza el contenido legal de la licencia correspondiente.

Para conocer con precisión las condiciones aplicables, se ruega consultar directamente el archivo `LICENSE` incluido en el repositorio oficial.


# Sobre el uso de la inteligencia artificial

Este proyecto utilizó inteligencia artificial de forma intensiva durante su desarrollo. No como apoyo menor, sino como herramienta principal de programación, reescritura y documentación.

Eso no se oculta ni se presenta como un detalle secundario. Forma parte real del proceso de construcción de CID y conviene dejarlo explicado de forma clara desde el principio.

Al mismo tiempo, este no es un proyecto en el que una IA haya decidido por sí sola qué debía existir, cómo debía funcionar o cuál debía ser su propósito. CID nace de una dirección humana concreta: una idea original, una intención clara, un sistema de escritura definido, una serie de prioridades funcionales y una revisión manual constante del resultado.

La forma más simple de resumirlo es esta:

**la IA hizo el papel de programador; el humano hizo el papel de director.**

Esa frase no pretende embellecer nada. Solo separar con claridad dos cosas distintas: quién realizó la mayor parte de la implementación escrita y quién concibió, dirigió, corrigió y validó el proyecto como sistema.

## ¿Se utilizó IA en CID?

Sí.

Se utilizó de forma fuerte y continuada en la producción del código fuente, en reescrituras, en refactorizaciones, en documentación técnica y en una parte importante de los textos finales visibles en el proyecto.

La respuesta correcta no es esconderlo ni suavizarlo. CID fue desarrollado con ayuda intensiva de IA y ese hecho se asume de forma abierta.

## ¿La IA hizo todo?

No.

La IA produjo gran parte de la implementación visible, pero no originó por sí sola el proyecto. No decidió que debía existir un sistema de escritura por acordes para español, no definió su orientación general, no estableció su identidad, no fijó sus prioridades y no validó por sí misma qué soluciones eran aceptables y cuáles no.

Eso correspondió al creador humano del proyecto.

Lo que existió aquí no fue una aceptación ciega de resultados automáticos. Hubo pruebas, errores, compilaciones, cambios de enfoque, descarte de soluciones, ajustes de comportamiento y revisión manual continua del funcionamiento general del sistema.

La IA escribió gran parte de la forma final del código. El humano decidió qué proyecto se estaba construyendo realmente.

## Entonces, ¿cuál fue exactamente el papel de la IA?

El papel de la IA fue el de herramienta principal de programación e implementación.

Eso significa, en términos prácticos, que la IA escribió la mayor parte del código visible, reestructuró partes del proyecto, ayudó a producir documentación y generó muchas de las formulaciones técnicas finales.

Dicho de la forma más directa posible: el creador no escribió manualmente el código de CID línea por línea. Su trabajo no consistió en redactar C++ de forma tradicional, sino en dirigir el proyecto, probarlo, detectar fallos, decidir cambios, pedir correcciones, cambiar de enfoque cuando una solución no tenía sentido y validar el comportamiento general del sistema.

La IA hizo el trabajo de implementación escrita. El humano hizo el trabajo de dirección.

## ¿Qué sabía realmente el creador antes de este proyecto?

Conviene responder esto de forma simple y sin exageraciones.

El creador de CID no era programador profesional, no dominaba C++ y no tenía conocimientos avanzados de Python. Su nivel previo era el de una persona con nociones muy básicas de programación y pensamiento computacional.

Dicho de forma completamente llana: lo más complejo que había programado por su cuenta antes de este proyecto fue un Pac-Man en Scratch y una calculadora en PSeInt.

Ese dato no se incluye como chiste ni como adorno. Se incluye porque ayuda a situar el contexto real del proyecto y explica por qué la IA no fue aquí un simple acelerador, sino una condición práctica de viabilidad.

## ¿Entonces por qué se usó IA de forma tan fuerte?

Porque, en este caso concreto, era la diferencia entre que el proyecto existiera o no.

No había dinero para contratar programadores profesionales. No había un equipo técnico dispuesto a desarrollar el proyecto gratuitamente. Y aprender desde cero el nivel de C++ necesario para construir un sistema de este tipo quedaba fuera del tiempo real disponible del creador.

Por tanto, la alternativa no era “hacer CID con un equipo de programadores” frente a “hacer CID con IA”. La alternativa real era mucho más simple:

**hacer CID con ayuda intensiva de IA, o no hacer CID en absoluto.**

Ese es el contexto material en el que este proyecto fue construido.

## ¿La IA quitó trabajo a programadores en este proyecto?

Esa es una objeción frecuente, y merece una respuesta clara.

En términos generales, es razonable debatir hasta qué punto la IA puede desplazar trabajo profesional en ciertos sectores. Ese debate existe y no se niega aquí. Pero una discusión general no debe confundirse con lo que ocurrió en este caso concreto.

En CID no había un equipo presupuestado que fuese a ser contratado de todos modos. No había una empresa decidiendo abaratar costes. No había una vía tradicional ya preparada que luego fuese sustituida por una herramienta automática.

No existía ese trabajo profesional disponible para ser reemplazado. Lo que existía era una idea sin medios reales de ejecución por vías convencionales.

En ese sentido, dentro de este proyecto, la IA no sustituyó un desarrollo financiado. Hizo posible un desarrollo que, sin ella, probablemente no habría ocurrido.

## Entonces, ¿quién es el creador del proyecto?

La respuesta más honesta es esta:

**el creador de CID es su creador humano; la IA fue la herramienta principal con la que se programó la implementación.**

Eso requiere una pequeña precisión.

Si por “crear” se entiende imaginar el proyecto, decidir su propósito, sostener su ambición, definir su funcionamiento general, insistir en sus correcciones y llevarlo hasta una forma coherente, entonces el creador es el humano que hizo todo eso.

Si por “hacer” se entiende escribir la mayor parte del código final visible, entonces esa parte fue realizada principalmente con IA.

Por eso no sería exacto decir ni que “todo lo hizo el humano a mano” ni que “todo lo hizo la IA”. La forma correcta de expresarlo es más concreta:

**la dirección del proyecto fue humana; la implementación escrita fue mayoritariamente asistida por IA.**

Para efectos públicos y de autoría del proyecto, CID se entiende como un proyecto humano realizado con una herramienta de IA extraordinariamente decisiva.

## ¿Por qué no atribuirle directamente la autoría a la IA?

Porque una cosa es reconocer una intervención técnica muy fuerte y otra distinta es tratar a la IA como si fuese el sujeto dueño del proyecto.

En CID, la IA hizo posible gran parte de la ejecución escrita del sistema. Eso merece ser reconocido con claridad. Pero reconocer una participación decisiva no obliga a trasladar la autoría central del proyecto fuera del humano que lo concibió, lo dirigió y validó.

La IA no tuvo una intención propia sobre qué debía ser CID. No tuvo ambición sobre el proyecto. No definió su sistema de escritura, no decidió sus prioridades y no sostuvo una visión del producto a lo largo del tiempo. Su papel fue el de herramienta de implementación altamente capaz.

Por eso, en este documento, la IA recibe reconocimiento real por su intervención, pero no se la presenta como propietaria o autora autónoma del proyecto en el mismo sentido que una persona.

## ¿Cómo debe entenderse, entonces, el reparto real de trabajo?

De la forma más simple posible:

- La IA hizo el trabajo de programador: escribir código, reformularlo, reorganizarlo y ayudar a producir documentación.
- El humano hizo el trabajo de director: tener la idea original, fijar la dirección, probar el sistema, detectar fallos, exigir cambios, decidir prioridades y validar el funcionamiento general.

Ese reparto no es simétrico, pero sí es claro.

No se trata de decir que ambas partes hicieron exactamente lo mismo. Tampoco de fingir que una de las dos no fue decisiva. Se trata de reconocer que aquí hubo una dirección humana y una implementación producida en gran medida con asistencia de IA.

## ¿Por qué documentar tanto un proyecto desarrollado con ayuda de IA?

Precisamente por eso.

Cuanto mayor es la participación de una IA en la producción de código, más importante se vuelve que el resultado quede explicado de forma legible, navegable y corregible. La documentación extensa no intenta disfrazar el proceso, sino hacerlo más transparente.

CID intenta que el resultado no solo funcione, sino que también pueda ser leído, revisado y modificado por otras personas. Eso incluye tanto a programadores humanos con experiencia como a futuros flujos de trabajo donde otras IAs puedan intervenir bajo supervisión clara.

Por esa razón se documentan bloques, referencias internas, pseudocódigos y estructura general del sistema. No para otorgarle solemnidad artificial al proyecto, sino para reducir opacidad y facilitar mantenimiento.

## ¿La propia IA ayudó a documentar el código que contribuyó a escribir?

Sí.

Y eso se considera parte normal del método de trabajo utilizado aquí. Si una IA participa de forma fuerte en la construcción de un código, también puede ser útil para describirlo, reorganizarlo y volverlo más accesible, siempre bajo criterio y revisión humana.

La documentación de CID intenta precisamente eso: que el resultado final sea editable por personas y también comprensible dentro de flujos de asistencia técnica futura, en vez de quedar como un bloque opaco difícil de mantener.

## ¿CID costó dinero?

No.

CID no costó ni un centavo en su desarrollo directo. No hubo presupuesto para programación profesional, no hubo encargos externos y no hubo una estructura económica detrás del proyecto.

Eso también influye en la postura general del proyecto: si CID pudo llegar a existir precisamente por esta vía, la intención es que tampoco se convierta después en una barrera de acceso para el público. Dentro de los términos del propio proyecto, CID nace con vocación abierta.

## ¿Este apartado intenta justificar algo?

No en el sentido de pedir indulgencia o de maquillar el proceso.

Su objetivo es más simple: dejar constancia, con la mayor claridad posible, de cómo fue construida la implementación del proyecto realmente.

La postura de CID sobre este asunto es sencilla:

- no fingir una autoría manual que no existió
- no ocultar el uso intensivo de IA
- no reducir el proyecto al tópico de “lo hizo la IA”
- no borrar la dirección humana que hizo que el proyecto existiera
- no exagerar el papel humano en la escritura del código
- no negar el papel decisivo de la herramienta utilizada

En otras palabras: **transparencia antes que postureo.**

## Resumen final

CID fue desarrollado con ayuda intensiva de inteligencia artificial.

La IA hizo la mayor parte del trabajo de programación visible de su implementación. El humano no escribió manualmente el código línea por línea, pero sí concibió el proyecto, decidió qué debía ser, corrigió su rumbo, probó su funcionamiento y validó su forma final.

Por eso, la forma más honesta de expresarlo es esta:

**CID es un proyecto de dirección humana e implementación desarrollada de forma decisiva con asistencia de IA.**

O, de forma todavía más simple:

**la IA programó gran parte de la implementación de CID; el humano decidió qué CID debía ser.**