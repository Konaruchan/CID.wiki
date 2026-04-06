Para los interesados en el sistema de escritura CID, se ha preparado esta sección de la wiki del repositorio con el fin de explicar su funcionamiento práctico, es decir, su comportamiento desde el punto de vista del uso final del programa una vez compilado o descargado desde el apartado de releases.

En esta sección se describe cómo funciona CID en la práctica, cómo se comporta durante su uso regular, qué nociones básicas requiere su utilización y qué pretende ser el sistema tanto en su estado actual como en su desarrollo futuro.

## ¿Qué es CID?

Dado que no es posible explicar una herramienta sin fijar primero con claridad de qué se está hablando, conviene comenzar por definir qué es **CID**.

Antes que un simple programa para Windows, **CID** debe entenderse como un **sistema de escritura**. Se trata, por tanto, de una herramienta de entrada de texto con lógica propia, y no solamente de una aplicación convencional que altera superficialmente la escritura tradicional sobre teclado.

En este sentido, **CID** se distingue de la escritura alfabética convencional utilizada en la mayor parte de los ordenadores, basada en disposiciones de teclado estándar como **QWERTY** y sus variantes, así como en técnicas de mecanografía tradicionales. Mientras que en la mecanografía convencional cada pulsación suele corresponder a un único carácter, en **CID** la unidad básica de entrada no es la tecla aislada, sino el **acorde**.

El término *acorde* puede resultar familiar por su uso en el vocabulario musical, especialmente al hablar de instrumentos como el piano o la guitarra. Sin embargo, dentro de **CID** designa algo distinto: un conjunto de teclas pulsadas al mismo tiempo. Así, dos teclas presionadas simultáneamente constituyen un acorde, del mismo modo que también lo constituyen tres o más teclas accionadas de forma conjunta.

Conviene señalar desde este punto que los acordes carecen de orden interno desde el punto de vista funcional. Aunque por comodidad de referencia puedan escribirse de una manera concreta, un acorde formado por las teclas 1 y 2 es funcionalmente el mismo que uno descrito como 2 y 1. La forma de escribirlo en la documentación responde únicamente a fines de identificación y lectura, no a una diferencia operativa real.

El empleo de acordes en **CID** no implica únicamente una diferencia mecánica en la pulsación, sino una diferencia estructural en la unidad de escritura. El sistema no está pensado para producir caracteres de uno en uno, sino para construir palabras mediante bloques más amplios y significativos. Por ello, no debe interpretarse que varias teclas simultáneas equivalen simplemente a varios caracteres escritos de una vez. De ser así, **CID** no sería más que una variante extraña de la mecanografía convencional.

Su propósito real consiste en desplazar la escritura desde la letra individual hacia unidades como raíces, prefijos, sufijos o sílabas significativas, según el caso. Para comprender este funcionamiento no es necesario recurrir a una terminología lingüística compleja, pero sí conviene manejar nociones básicas como **raíz**, **prefijo** y **sufijo**. En muchos casos, **CID** construye la palabra a partir de este tipo de elementos, y en otros utiliza sílabas aisladas o combinaciones puntuales que permiten formar la palabra de manera más compacta.

De ahí que **CID** haya sido concebido específicamente para el **español**. Su lógica de entrada se apoya en raíces, terminaciones y patrones propios de dicha lengua, así como en ciertos rasgos de su uso habitual. Por ello, el sistema no debe entenderse como una herramienta neutra o universal, sino como una herramienta pensada desde el español y para el español.

Esta misma orientación se deja ver también en la terminología del proyecto. Allí donde otros programas recurrirían con naturalidad a anglicismos más extendidos, **CID** procura nombrar sus propios componentes en español siempre que ello resulta razonable. Un ejemplo claro de ello es el uso del término **bitácora** para designar uno de los elementos visuales del sistema, denominación que será explicada más adelante.

En conjunto, **CID** puede entenderse como un sistema menos conservador que la mecanografía clásica y más orientado a reducir el número de acciones requeridas para escribir. Para ello toma, de forma simplificada, una de las nociones centrales de la **estenografía**: el uso de acordes.

La estenografía es, dicho de manera breve, un método de escritura especializado para registrar el habla a gran velocidad, normalmente asociado a máquinas diseñadas específicamente para tal fin. Históricamente, su finalidad ha estado ligada a la transcripción rápida de discursos, juicios, reuniones y otras situaciones en las que resulta necesario seguir el ritmo de la voz humana.

**CID** no reproduce ese modelo de forma estricta, pero sí adapta parte de su lógica al uso de teclados convencionales. En lugar de exigir una máquina dedicada, reutiliza hardware común y reduce la complejidad operativa a un número más contenido de teclas simultáneas, conservando, no obstante, la idea central del acorde como unidad funcional de escritura.

Aunque esta adaptación renuncia a parte del potencial extremo de los sistemas estenográficos dedicados, puede reducir de forma significativa la cantidad de acciones necesarias para escribir una misma frase respecto de la mecanografía tradicional. Bajo supuestos teóricos e ideales, ello podría traducirse en mejoras apreciables de velocidad frente a la escritura convencional sobre disposiciones como **QWERTY**. Sin embargo, tales estimaciones dependen de numerosos factores y no deben interpretarse como resultados garantizados en uso real.

Entre dichos factores se encuentran la complejidad lingüística del texto, la cobertura efectiva del sistema de acordes, la necesidad de recurrir a construcciones más analíticas en ciertos casos y, por supuesto, la habilidad concreta del usuario. También ha de indicarse que estos valores no han sido comprobados todavía de forma concluyente en situaciones reales de uso, por lo que su validación práctica permanece pendiente conforme avanza el desarrollo del motor principal de **CID**.

Con todo ello, puede afirmarse que **CID** no consiste simplemente en “escribir de otra manera” sobre un teclado corriente. Se trata, más bien, de un sistema de escritura propio que reutiliza hardware ya conocido para construir sobre él una lógica nueva, orientada a una entrada de texto más estructurada, más compacta y potencialmente más eficiente dentro del ámbito del español.

## El motor CID

Como se ha indicado en la sección anterior, **CID** debe entenderse en primer lugar como un sistema de escritura, y no meramente como un programa para Windows. En consecuencia, la expresión **motor CID** designa el componente de software encargado de materializar dicho sistema en un entorno práctico de uso.

El motor CID constituye, por tanto, la implementación que hace posible el funcionamiento efectivo del sistema sobre hardware convencional. Gracias a él, CID deja de ser una formulación abstracta y pasa a convertirse en una herramienta de escritura utilizable en condiciones reales.

Si bien su desarrollo no puede considerarse concluido, su estado actual resulta ya suficiente para permitir un uso funcional del sistema en tareas reales de escritura. A continuación se describirán los aspectos más básicos de su utilización y de su comportamiento práctico general.

### Obtención y contenido básico de una versión beta

Para utilizar cualquiera de las versiones beta de **CID**, es necesario dirigirse al apartado de *releases* del repositorio. En él podrán encontrarse una o varias versiones beta, según la fecha en que se consulte esta documentación. No obstante, todas ellas comparten una estructura general semejante.

Cada *release* incluye normalmente una breve descripción del contenido de la versión, así como un pequeño registro de cambios o de elementos incorporados. Junto a ello, suelen ofrecerse dos archivos comprimidos en formato `.zip`, correspondientes a dos arquitecturas distintas: **x64**, destinada a ordenadores de 64 bits, que constituyen la mayoría de los equipos actuales, y **x86**, destinada a sistemas de 32 bits, hoy ya considerablemente más antiguos.

Una vez descargado el archivo `.zip` correspondiente y descomprimido con la herramienta de compresión elegida por el usuario, se obtendrá una carpeta asociada a la arquitectura seleccionada. En su interior se encuentran los archivos básicos del programa.

Entre ellos, interesan especialmente tres elementos. El primero es el archivo ejecutable del motor, es decir, el archivo `.exe` que permite iniciar el programa. El segundo es la carpeta **Diccionarios**, dentro de la cual se encuentra al menos el archivo `cid0.cid`, necesario para el funcionamiento base del sistema. El tercero es el archivo `keyboard-layout.json`, que no debe ser eliminado ni modificado si se desea conservar el funcionamiento correcto del programa, pues contiene los datos utilizados para la representación interna del teclado.

Al ejecutar el programa por primera vez, se abrirá una ventana de configuración inicial correspondiente al motor CID. En versiones tempranas de esta herramienta todavía pueden encontrarse diversos anglicismos en dicha interfaz. Esto no debe interpretarse como una decisión terminológica definitiva, sino como una consecuencia provisional del estado actual del desarrollo. Tal como se ha indicado anteriormente, CID procura reducir en lo posible el uso innecesario de anglicismos, por lo que esta parte del programa permanece sujeta a cambios futuros.

Por ello, en esta sección no se describirá dicha ventana desde su redacción concreta o sus etiquetas temporales, sino desde su función general. En esencia, se trata de un **asistente de configuración inicial** destinado a preparar el motor para su utilización práctica.

### Estructura esperada de las carpetas

```
x64/
├── Motor_CID.exe
├── keyboard-layout.json
└── Diccionarios/
    └── cid0.cid
```

```
x86/
├── Motor_CID.exe
├── keyboard-layout.json
└── Diccionarios/
   └── cid0.cid
```