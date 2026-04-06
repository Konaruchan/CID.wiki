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

### Primer arranque de CID

Al ejecutar el archivo `Motor_CID.exe` por primera vez, se abrirá de manera inmediata una ventana correspondiente al proceso de configuración inicial del programa. En su estado actual, dicha ventana aún utiliza el término *setup*, denominación provisional que previsiblemente será sustituida en versiones futuras por una forma más acorde con la terminología general del proyecto.

El funcionamiento de esta fase inicial es relativamente simple. Su propósito consiste en asociar correctamente las teclas del sistema CID con sus equivalentes físicos en el teclado real del usuario. Para ello, basta con pulsar las teclas correspondientes en el orden indicado por la previsualización mostrada en pantalla.

No obstante, antes de explicar con mayor detalle esta configuración, conviene definir primero qué debe entenderse aquí por **teclado CID**.

#### El teclado CID

Aunque **CID** se ejecuta físicamente sobre teclados convencionales, tales como los de disposición **QWERTY** y otras variantes semejantes, no utiliza la totalidad de sus teclas. En su lugar, el sistema emplea únicamente un subconjunto reducido del teclado físico, centrado en la zona media del mismo.

De forma simplificada, puede decirse que **CID** utiliza las teclas centrales del teclado, dispuestas visualmente como una especie de trapecio invertido. Este núcleo principal está compuesto por **26 teclas**, a las que se añade la **barra espaciadora**, denominada dentro del sistema como **tecla CID**.

A efectos funcionales, este teclado reducido se divide mentalmente en **tres regiones**: **izquierda**, **centro** y **derecha**. De esta organización procede precisamente la denominación del sistema, pues las tres zonas quedan asociadas a las iniciales **I**, **C** y **D**.

La región izquierda contiene **10 teclas**, la región central contiene **6 teclas** y la región derecha contiene **10 teclas**. Cada una de estas teclas recibe una denominación propia según su posición dentro del conjunto. Así, las teclas izquierdas se nombran como **I1** hasta **I10**, las centrales como **C1** hasta **C6**, y las derechas como **D1** hasta **D10**.

En las regiones laterales, la numeración sigue un criterio sencillo: se ordenan **de izquierda a derecha y de arriba abajo**. Por ejemplo, **I1** designa la tecla situada más a la izquierda de la fila superior de la región izquierda, mientras que **I10** designa la tecla situada más al centro de la fila inferior de esa misma región. Este mismo principio general se aplica también al resto de regiones, según su propia distribución.

La finalidad de esta denominación no es meramente ornamental. Su función principal consiste en **separar mentalmente el uso CID del uso convencional del teclado**. Cuando una tecla se utiliza dentro del sistema, no interesa pensar en ella como la tecla *J*, *F* o cualquier otra letra impresa físicamente sobre el hardware, sino como una tecla con valor puramente posicional dentro del “teclado” propio de CID.

Esto aporta varias ventajas. En primer lugar, evita depender innecesariamente de una distribución concreta, pues los nombres funcionales de las teclas no cambian aunque el teclado físico pertenezca a una disposición distinta. En segundo lugar, reduce la interferencia mental entre la escritura convencional y la escritura mediante acordes, favoreciendo que el usuario aprenda el sistema como una estructura propia y no como una deformación extraña de QWERTY.

Por ello, el uso competente de **CID** exige acostumbrarse progresivamente a identificar las teclas por su **posición dentro del sistema** y no por la letra o símbolo que tengan impreso en el teclado físico.

Los acordes de **CID** se expresan, por tanto, utilizando la denominación propia del **teclado CID**. En lugar de indicar que deben pulsarse al mismo tiempo teclas como *J*, *G* o *H*, el sistema las representa mediante sus equivalentes posicionales dentro de la nomenclatura interna, tales como **I1**, **I2**, **C3**, **D4** o cualquier otra combinación análoga.

Aunque esta forma de nombrar las teclas puede resultar algo poco intuitiva durante las primeras fases del aprendizaje, a largo plazo favorece la separación mental entre el sistema CID y la escritura convencional basada en disposiciones como QWERTY. De este modo, el usuario deja de pensar en términos de letras impresas sobre el teclado físico y empieza a pensar en términos de posiciones funcionales dentro del sistema.

En resumen, el **teclado CID** no es más que un subconjunto específico de teclas del teclado convencional, reinterpretado según una lógica propia y utilizado como base física para la escritura mediante acordes.

#### Setup CID

Ahora que ya se ha definido qué es el **teclado CID**, puede explicarse cómo se configura el teclado físico del usuario dentro del motor CID.

Al iniciarse por primera vez, el programa muestra una ventana titulada **Setup CID**, acompañada de una breve instrucción. En el centro de dicha ventana aparece una representación visual del teclado CID, coloreada por regiones para distinguir con claridad las zonas izquierda, central y derecha. Sobre esta previsualización se muestran tanto los nombres funcionales de las teclas CID como una pequeña guía visual de su equivalencia aproximada dentro de una disposición convencional.

Si el usuario emplea una disposición distinta de QWERTY, como podría ser **Dvorak** u otra menos habitual, conviene no guiarse por la letra impresa en cada tecla, sino por la forma general del subconjunto mostrado en pantalla. En tales casos, lo adecuado es identificar manualmente una sección de 26 teclas equivalente a la representada por la previsualización y asignarla conforme a la lógica del teclado CID.

La configuración en sí no requiere más que seguir el orden indicado por el propio asistente. A medida que avanza el proceso, el programa va destacando visualmente cada tecla que debe pulsarse. De este modo, el usuario registra en orden las teclas **I1** hasta **I10**, después las teclas **C1** hasta **C6**, y finalmente las teclas **D1** hasta **D10**.

Una vez completado este conjunto principal, el asistente solicita también una **tecla auxiliar**. Esta tecla cumple una función de apoyo en aquellos casos en los que el teclado físico del usuario, por limitaciones de hardware o de matriz, no sea capaz de registrar correctamente ciertos acordes que exigen varias teclas simultáneas junto con la **tecla CID**. En tales situaciones, determinados acordes podrán recurrir a la tecla auxiliar como sustituto operativo de la barra espaciadora dentro del sistema, permitiendo así conservar la escritura incluso en teclados con menor capacidad de pulsación simultánea.

<p><strong>Nota:</strong> aunque CID puede funcionar sobre teclados convencionales, su uso resulta notablemente más fluido cuanto mayor sea la capacidad del hardware para registrar varias teclas al mismo tiempo. Los teclados con matrices muy limitadas, incapaces de procesar más de una o dos pulsaciones simultáneas sin conflicto, pueden presentar incompatibilidades parciales o incluso impedir un uso normal del sistema. Por ello, los teclados más adecuados para CID son aquellos que permiten registrar múltiples teclas simultáneamente con la mayor fiabilidad posible.</p>

Una vez completada la asignación de todas las teclas, el asistente permite comprobar visualmente el resultado directamente sobre la previsualización del teclado CID.

En esta fase se recomienda pulsar todas las teclas de forma individual, así como realizar diversas combinaciones simultáneas, con el fin de verificar que la correspondencia entre el teclado físico y la representación interna del sistema se ha establecido correctamente. Las teclas accionadas se resaltarán visualmente dentro de la previsualización, lo que permite comprobar si la respuesta del programa coincide con la configuración esperada.

Si durante esta comprobación se detecta algún error, es posible corregirlo sin necesidad de reiniciar todo el proceso. Basta con hacer clic sobre la tecla problemática dentro de la previsualización y reasignarla pulsando la nueva tecla física que se desee vincular a esa posición.

Una vez verificado que toda la configuración funciona de forma correcta, puede cerrarse el asistente y guardar los cambios. En su estado actual, ello puede hacerse mediante la tecla **Enter** o mediante la tecla **Escape**, lo que finaliza el proceso de configuración inicial.

Tras ello, el programa generará un nuevo archivo en formato **JSON** dentro de la carpeta del motor. Dicho archivo, denominado `keyboard-calibration.json`, almacena los *scan codes* correspondientes al teclado físico del usuario y conserva la asignación realizada durante el proceso de configuración. Gracias a ello, el motor CID puede reconocer en usos posteriores la disposición concreta previamente establecida.

Debe tenerse en cuenta, no obstante, que el uso de *scan codes* implica una dependencia directa del hardware configurado. Según el teclado empleado, un cambio físico de dispositivo puede no afectar en absoluto o alterar de manera significativa la validez de la configuración guardada. Por ello, si en algún momento se cambia de teclado o resulta necesario rehacer la disposición CID por cualquier otro motivo, las versiones actuales del motor no disponen todavía de un panel interno específico para reconfigurar estas teclas de forma posterior.

En consecuencia, la solución actualmente prevista consiste en eliminar manualmente el archivo `keyboard-calibration.json` correspondiente a la calibración del teclado. Al no encontrar dicha configuración al iniciarse, el motor volverá a ejecutar el asistente **Setup CID**, permitiendo repetir desde el principio la asignación completa de teclas. Se trata de una limitación conocida del estado actual del proyecto y de un aspecto previsto para revisión en versiones futuras.

Una vez concluido el proceso de configuración inicial, la ventana del asistente desaparecerá por completo. En el estado actual del proyecto, y a diferencia de otros programas contemporáneos, el motor CID no deja todavía una señal visual evidente de que se encuentra en ejecución. Esta limitación está prevista para revisión en versiones futuras.

Por el momento, la forma más directa de comprobar que el motor se está ejecutando correctamente consiste en recurrir al **Administrador de tareas** y buscar en él el proceso correspondiente a `Motor_CID.exe`. No obstante, también es posible verificarlo de una manera más práctica mediante su uso real.

Para ello, basta con abrir el **Bloc de notas** o cualquier otro programa que contenga una caja de texto editable y comenzar a escribir con el teclado. Si el motor CID se encuentra activo, la escritura no se comportará conforme al sistema QWERTY convencional. En su lugar, aparecerá automáticamente la **bitácora CID**, y en muchos casos lo primero que se mostrará será un acorde inválido o una combinación aparentemente aleatoria. Lejos de indicar un fallo, esto constituye una señal de que el motor se encuentra activo, ha detectado un contexto editable y está preparado para ser utilizado.

Existe también una tercera forma, más directa, de comprobar si el motor se encuentra en ejecución. Si se intenta abrir de nuevo el archivo `Motor_CID.exe` mientras ya existe una instancia activa del programa, el motor rechazará su propia ejecución por segunda vez y mostrará un mensaje indicando con claridad que ya se encuentra en funcionamiento.

Este comportamiento no constituye un error, sino una medida deliberada destinada a impedir la ejecución simultánea de múltiples instancias del motor CID.

Por supuesto, una vez que el archivo `keyboard-calibration.json` ha sido configurado correctamente, las ejecuciones posteriores de `Motor_CID.exe` no mostrarán ninguna ceremonia de inicio, ventana de bienvenida ni mensaje visible que indique que el motor ha comenzado a ejecutarse. En ese sentido, el comportamiento será el mismo que el descrito anteriormente: el programa se iniciará en segundo plano y permanecerá a la espera de uso.

Por ello, es importante tener presente que la aparente ausencia de respuesta al ejecutar el archivo `.exe` no significa que el motor haya fallado o que no se haya abierto correctamente. En realidad, el programa sí se encuentra en funcionamiento, pero lo hace de forma discreta, esperando a que el usuario comience a escribir dentro de algún contexto editable.

### El archivo `cid0.cid`

Antes de explicar la **bitácora CID** y aquello que el usuario verá en pantalla durante la escritura, conviene detenerse brevemente en el archivo `cid0.cid`, ubicado dentro de la carpeta **Diccionarios** del motor.

A primera vista, su extensión puede dar la impresión de que se trata de un archivo cerrado o no editable por medios convencionales. Sin embargo, si se fuerza su apertura con un editor de texto simple, como el **Bloc de notas**, puede comprobarse sin dificultad que su contenido es plenamente legible. No se trata, por tanto, de un recurso opaco o inaccesible, sino de un fichero de texto estructurado y editable a mano.

<p><strong>NO SE RECOMIENDA EDITAR ESTE ARCHIVO A MANO PARA AÑADIR O ELIMINAR PALABRAS.</strong></p>

La razón principal de esta advertencia no es que el archivo sea intocable, sino que su contenido y su organización continúan sujetos a evolución. En la medida en que el proyecto avance hacia versiones más estables del motor CID, resulta razonable esperar una progresiva estandarización de este diccionario base. Si un usuario se acostumbra a utilizar modificaciones personales o acordes añadidos por cuenta propia, dichos acordes podrían entrar en conflicto con futuras ampliaciones, revisiones o paquetes oficiales del sistema, generando así confusiones innecesarias a la hora de escribir determinadas palabras.

Si durante el uso del sistema se detecta la ausencia de palabras importantes, lo adecuado no es alterar localmente `cid0.cid`, sino trasladar esa necesidad a los canales de desarrollo del proyecto, como el apartado de *issues* del repositorio. De ese modo, la incorporación de nuevas entradas puede plantearse para el conjunto del sistema y no únicamente para una instalación aislada.

Hecha esta advertencia, el archivo puede examinarse con tranquilidad. En él se encuentran registrados los acordes reconocidos por el sistema en una forma relativamente humana para tratarse de un archivo interno del programa. En términos simples, `cid0.cid` constituye el **diccionario base** del sistema.

El archivo contiene aproximadamente **seiscientas entradas útiles**, incluyendo no solo raíces y terminaciones frecuentes, sino también piezas más básicas y necesarias para poder escribir cualquier palabra que no exista de forma explícita como un acorde completo. Por ello, además de palabras y fragmentos morfológicos, el archivo incluye letras sueltas, vocales, consonantes, sílabas y otros bloques de texto combinables.

Dicho de otro modo, no solo recoge atajos léxicos, sino también material base con el que el sistema puede construir palabras más largas, menos frecuentes o no contempladas como una entrada cerrada del diccionario. Gracias a ello, el usuario no depende únicamente de palabras completas ya registradas, sino también de elementos más pequeños con los que puede componer términos nuevos o poco habituales.

También puede observarse que cada acorde va acompañado no solo por el texto al que equivale, sino también por un número adicional. Este valor recibe el nombre de **número tildal** y forma parte de la lógica interna con la que el motor gestiona la acentuación.

Cuando dicho valor es `-1`, la entrada no admite variante acentuada. Cuando es `0`, la operación de tilde no requiere modificar el texto. Cuando es un número mayor que `0`, ese valor se utiliza como ordinal para aplicar la tilde en la posición correspondiente dentro del bloque de texto.

Ligado a ello, conviene saber que **D10** cumple una función modificadora importante dentro del sistema. En la práctica, esta tecla actúa como modificador gramatical sobre la entrada inmediatamente anterior y permite, entre otras cosas, aplicar la tilde cuando ello resulta posible.

Todo esto no suele ser especialmente relevante para el uso cotidiano del programa. El usuario normal no necesita memorizar el número tildal de cada entrada para poder escribir. No obstante, conocer la existencia de este mecanismo ayuda a entender por qué ciertos acordes admiten posteriormente una modificación acentual y otros no, así como el motivo por el cual el diccionario contiene más información de la que a primera vista podría parecer necesaria.

Asimismo, el hecho de que este archivo se encuentre dentro de una carpeta denominada **Diccionarios** sugiere una organización pensada para admitir, al menos potencialmente, más paquetes o variantes en el futuro. Por el momento, sin embargo, `cid0.cid` debe entenderse como el paquete base con el que parte actualmente el sistema y como el diccionario que se espera que tengan todos los usuarios nada más comenzar a utilizar el programa.

Si se desea profundizar en esta parte interna del sistema, lo más adecuado es acudir al **Manual de desarrollo**. Si, en cambio, se desea conocer mejor el contexto general del proyecto, el origen de muchas de las raíces, palabras y criterios utilizados en el diccionario, así como otras consideraciones complementarias de carácter no estrictamente técnico, conviene consultar el **Manual de información legal y de interés general**

### Bitácora CID

La **bitácora CID** es la pequeña superposición visual que aparece al escribir con el programa activado en modo CID.

En su estado inicial, la bitácora muestra **cinco líneas vacías** y, debajo de ellas, un pequeño texto precedido por la palabra **Asentado:**. Tanto el contenido de dichas líneas como el texto inferior irán cambiando a medida que el usuario realice acciones dentro del sistema.

La función principal de la bitácora consiste en mostrar con claridad qué se ha estado escribiendo mediante CID. Dado que la escritura en este sistema no se realiza letra por letra, sino mediante bloques de texto, lo habitual es que una sola palabra requiera entre uno y tres acordes, aproximadamente, para quedar construida. Por ello, mientras se está escribiendo una palabra, resulta necesario saber si los acordes pulsados son efectivamente los que se pretendían introducir.

Es aquí donde interviene la bitácora. Su función es mostrar en tiempo real los acordes que el usuario va pulsando antes de que estos queden asentados en la caja de texto sobre la que se está escribiendo.

Esto implica que cada **asentado** equivale, por norma general, a un bloque de texto ya confirmado y sin espacios internos, y que dicho asentado se inserta dentro de la escritura real como una unidad ya cerrada. A medida que el usuario continúa escribiendo, las líneas de la bitácora van formando una especie de historial visual que se rellena de abajo arriba y en el que se muestran, en orden, los acordes introducidos.

El texto situado junto a **Asentado:** muestra exactamente aquello que acaba de asentarse de manera inmediata. No obstante, también puede reflejar cambios recientes relacionados con el modo de escritura activo, como la transición entre **modo CID** y **modo QWERTY**, cuestión que será explicada más adelante.

En resumen, la bitácora CID no es más que una pequeña superposición visual destinada a asistir al usuario durante la escritura, permitiéndole comprobar qué está introduciendo en cada momento y aportando al sistema una capa de apoyo práctico y de identidad visual propia.

### Modo CID, modo QWERTY y atajos del teclado

A la fecha de escritura de esta documentación, el motor CID dispone únicamente de **dos atajos globales de teclado** destinados a su control básico. Ambos permiten interactuar con el programa sin necesidad de cerrar manualmente procesos ni reiniciar el sistema de escritura.

#### Cerrar el programa

Si se desea regresar al modo habitual de escritura sin necesidad de mantener el programa abierto en segundo plano, o si simplemente se quiere cerrar el motor por cualquier otra razón, puede hacerse mediante la combinación de teclas **Ctrl + Shift + F9**.

Esta combinación cierra por completo el programa. Si posteriormente se desea volver a escribir mediante CID, será necesario ejecutar de nuevo el archivo `Motor_CID.exe`.

#### Intercambiar entre modo CID y modo QWERTY

Existen muchas situaciones en las que no resulta conveniente escribir directamente en modo CID. Esto puede ocurrir, por ejemplo, al introducir texto en otros idiomas, como inglés, o en contextos donde se requiere una escritura estrictamente carácter por carácter, como sucede con contraseñas, direcciones de correo electrónico, nombres de usuario, rutas, comandos u otras secuencias que exigen una precisión absoluta.

Para estos casos, CID permite alternar temporalmente al sistema de escritura convencional sin necesidad de cerrar el motor. A esta modalidad se la denomina **modo QWERTY**.

Al pulsar la combinación **Ctrl + Shift + F11**, el programa alterna automáticamente entre **modo CID** y **modo QWERTY**. Cuando entra en modo QWERTY, el usuario puede escribir de la forma habitual, utilizando el teclado como en cualquier otro contexto convencional.

Para regresar al **modo CID**, basta con repetir la misma combinación de teclas, es decir, **Ctrl + Shift + F11**.

Durante este cambio, la superposición visual del sistema también se actualiza para reflejar el modo activo. De este modo, el usuario dispone de una indicación inmediata de que el motor CID continúa abierto, aun cuando en ese momento la escritura se esté realizando según la lógica tradicional de QWERTY.

La función de esta indicación es principalmente práctica y recordatoria: no altera por sí misma la escritura, sino que informa visualmente del modo en que el motor se encuentra operando en ese instante.

## Nociones básicas de la escritura con CID

Una vez descrito el motor CID, conviene explicar, para todo aquel que tenga un interés genuino en aprender a escribir mediante este sistema, cuáles son las nociones fundamentales que han de conocerse para comenzar a utilizarlo.

Lo primero que debe recalcarse es que lo que sigue no constituye una guía pedagógica propiamente dicha, ni un itinerario optimizado para aprender CID de la manera más rápida o más cómoda posible. Se trata, más bien, de una guía muy básica de las metas, pero no de los métodos.

La razón principal de ello es que CID no se encuentra todavía terminado. En su estado actual de versión beta, el sistema permanece sujeto a numerosos cambios, especialmente en lo relativo a la definición y ajuste de sus acordes. Al hallarse aún en fase de pruebas, una de las prioridades del desarrollo consiste en detectar aquellos acordes que resulten demasiado incómodos de escribir y que, al mismo tiempo, sean demasiado frecuentes como para poder ser ignorados.

En este contexto, una guía completa y cerrada sobre cómo escribir en CID resultaría, cuando menos, apresurada. No parece razonable exigir a nadie un aprendizaje serio y prolongado de un sistema que todavía puede experimentar modificaciones relevantes en su forma final.

No obstante, se prevé que, cuando CID alcance una fase estable y suficientemente estandarizada, existirán guías gratuitas, pedagógicas y mucho más detalladas sobre su aprendizaje, probablemente con un enfoque más cercano al de un curso de mecanografía convencional.

Hecha esta aclaración, lo que sigue a continuación no pretende enseñar CID paso a paso, sino describir brevemente qué tendría que saber, comprender y desarrollar un escritor de CID competente.

### Pensar en bloques, no en letras

Uno de los principales objetivos de cualquier escritor competente de **CID** es familiarizarse con la lógica propia del sistema. La escritura convencional sobre teclado, especialmente en disposiciones como **QWERTY** y sus variantes, nos ha acostumbrado a pensar las palabras como una sucesión de letras individuales. Este modelo, aunque sencillo, estandarizado y suficientemente eficaz para la mayoría de usos, puede resultar limitado cuando se trata de producir grandes cantidades de texto con la mayor economía de acciones posible.

Existen, por supuesto, otras disposiciones de teclado que buscan mejorar la velocidad o la comodidad sin alterar por completo el principio tradicional de escritura. Un caso conocido es **Dvorak**, así como otras variantes semejantes. Sin embargo, dichas disposiciones no cambian de forma sustancial la unidad de escritura, sino que reorganizan las teclas para reducir desplazamientos y favorecer una mecanografía más fluida. El principio sigue siendo, en lo esencial, el mismo: escribir letra por letra.

**CID** rompe con este esquema. No propone simplemente una nueva distribución de teclado, sino una nueva forma de utilizar una parte del mismo. En lugar de pulsar teclas individuales para producir caracteres aislados, el sistema emplea varias teclas simultáneas para referirse a bloques de texto de distinta naturaleza.

Y ahí reside una de sus claves principales. Todo escritor competente de **CID** necesita acostumbrarse a pensar las palabras no como cadenas de letras sueltas, sino como combinaciones de bloques definidos. Solo de este modo puede aprovecharse de manera razonable el potencial de compactación y velocidad que ofrece el sistema.

Por ejemplo, en lugar de pensar que la palabra **sol** se compone de las letras *s*, *o* y *l*, un usuario competente de CID tenderá a verla como la combinación de la sílaba **so** y la letra **l**. Del mismo modo, al enfrentarse a una palabra más larga como **formidablemente**, el escritor no debería pensar necesariamente en cada una de sus letras, sino en posibles descomposiciones por bloques, siempre buscando aquella que permita escribirla con el menor número de acciones.

En un caso ideal, si existiera dentro del sistema un bloque correspondiente a **formidable** o a una raíz suficientemente próxima, la palabra podría concebirse como la suma de ese bloque y la terminación **mente**. Lo mismo ocurre con palabras más simples como **rojo**, que podrían pensarse, por ejemplo, como la raíz **roj** seguida de la vocal o terminación **o**.

La forma concreta de dividir una palabra puede variar según el contenido efectivo del diccionario y según la familiaridad del usuario con los acordes disponibles. No obstante, el principio general permanece: quien quiera escribir bien en CID debe aprender a identificar en las palabras aquellas piezas que el sistema puede aprovechar como unidades funcionales de escritura.

Pensar en bloques, por tanto, no es una curiosidad teórica ni una recomendación secundaria, sino una condición básica para utilizar CID con sentido y para acercarse, en la práctica, al potencial de eficiencia para el que ha sido concebido.

### Aprender el teclado CID

Tal como se ha explicado en el apartado dedicado al motor CID, cualquier escritor competente de este sistema necesitará familiarizarse con la nomenclatura del **teclado CID**. Antes de poder escribir con soltura mediante acordes, resulta necesario reconocer con claridad a qué posición corresponde cada una de sus teclas.

En una primera instancia, el teclado CID no es más que un subconjunto del teclado físico convencional presente en la mayoría de equipos. Sin embargo, dentro del sistema deja de tener importancia principal la letra o el símbolo impreso sobre cada tecla y pasa a importar, ante todo, su **posición funcional** dentro del conjunto CID.

Por ello, una de las primeras tareas de cualquier aspirante a escribir con competencia en este sistema consiste en conocer de manera posicional a qué tecla corresponde cada denominación del teclado CID. Dicho de forma simple, si se menciona una tecla como **D6**, el usuario debería ser capaz de localizarla correctamente dentro del teclado sin depender excesivamente de la referencia QWERTY tradicional.

Este aprendizaje exige también un pequeño cambio de mentalidad respecto de la escritura convencional. En QWERTY, cada tecla suele poseer un significado inmediato y directo: la tecla **A** escribe la letra *a*, la tecla **3** escribe el número *3*, y así sucesivamente. En CID, en cambio, las teclas no se conciben principalmente como caracteres, sino como posiciones técnicas dentro de un sistema de acordes.

La nomenclatura **I**, **C** y **D**, seguida de su número correspondiente, cumple precisamente esa función: despersonalizar la tecla en tanto letra o símbolo impreso y reducirla a su papel posicional dentro del sistema. De este modo, el usuario deja de pensar en términos de “la tecla G” o “la tecla B” y pasa a pensar en términos de **I4**, **C2** o **D7**, según el caso.

Dicho de otro modo, el escritor competente de CID no debe mantener como referencia principal la identidad QWERTY de la tecla, sino la posición que dicha tecla ocupa dentro del teclado CID. Solo cuando esta identificación posicional se vuelve relativamente natural comienza a resultar realmente viable leer, comprender y ejecutar acordes con fluidez.

### Familiarizarse con los acordes del diccionario

Esta es, probablemente, una de las exigencias más importantes y al mismo tiempo más evidentes de todo el sistema. Un escritor competente de **CID** necesita conocer una cantidad amplia de acordes y, sobre todo, acostumbrarse a utilizarlos con naturalidad durante la escritura.

A diferencia de muchas otras cosas que se aprenden de forma puramente teórica, **CID** depende en gran medida de la **memoria muscular**. Un usuario competente no escribe con rapidez porque recite mentalmente cada acorde como si se tratara de una tabla o de una fórmula, sino porque ha interiorizado qué teclas debe pulsar para producir determinados bloques de texto y puede ejecutarlas con relativa naturalidad en el momento oportuno.

Dicho de otro modo, el escritor competente de CID “sabe” los acordes, pero no necesariamente en el sentido de poder enumerarlos o recitarlos todos de memoria. Lo que realmente importa es que sepa reconocer cuándo conviene utilizar ciertos acordes y que posea suficiente familiaridad con ellos como para invocarlos de manera útil al escribir palabras reales.

Por supuesto, pretender alcanzar esta soltura utilizando únicamente el archivo `cid0.cid` en texto plano puede resultar una tarea considerable. De hecho, esa es una de las razones por las cuales en el futuro se prevé la existencia de guías más pedagógicas y estructuradas. No obstante, incluso en ausencia de dichas guías, el contenido actual del diccionario permite identificar con bastante claridad distintos niveles de aprendizaje posibles.

El archivo incluye acordes correspondientes a letras sueltas, vocales, consonantes, sílabas, raíces, terminaciones y otros bloques de texto. Esto significa que no todo el sistema debe aprenderse de una sola vez ni con la misma profundidad. En una primera etapa, un usuario iniciado en CID podría concentrarse principalmente en los acordes relacionados con **sílabas** y con ciertos elementos básicos de construcción, lo cual ya bastaría para escribir una gran cantidad de palabras de manera funcional.

Desde este punto de vista, el aprendizaje de CID puede compararse, de forma aproximada, con sistemas de escritura donde primero se dominan las unidades más básicas y productivas, y solo más adelante se incorporan estructuras más densas o más eficientes. En CID ocurre algo semejante: quien solo conozca los bloques silábicos podrá escribir prácticamente cualquier palabra, aunque de una manera más extensa; quien, en cambio, vaya incorporando raíces completas, terminaciones frecuentes, prefijos y otros bloques más complejos, podrá reducir notablemente el número de acciones necesarias.

Así, una palabra larga podría escribirse enteramente por sílabas si fuese necesario. Sin embargo, un usuario más avanzado tenderá a buscar formas de descomponerla en bloques más eficientes, aprovechando las entradas del diccionario que permitan condensar mejor su estructura. Cuanto mayor sea la familiaridad del escritor con estos acordes de nivel superior, mayor será también su capacidad para reducir el número total de gestos requeridos.

En consecuencia, familiarizarse con los acordes del diccionario no significa memorizar ciegamente una lista cerrada, sino desarrollar una relación práctica con las piezas que el sistema pone a disposición del usuario. Cuanto más amplio sea ese repertorio interiorizado, mayor será la soltura y la velocidad potencial de escritura dentro de CID.

### Entender qué puede construir y qué no, y usar los modos y la bitácora de forma eficiente

Un escritor competente de **CID**, además de todo lo ya mencionado, debe ser capaz de reconocer con relativa claridad qué clases de palabras o secuencias de texto conviene construir mediante bloques del sistema y en qué casos resulta más sensato recurrir directamente al **modo QWERTY**.

El español actual convive con una gran cantidad de anglicismos, tecnicismos, palabras surgidas de la cultura popular y expresiones procedentes de otras lenguas que no siempre encajan de forma natural dentro de la lógica estructural de CID. En ausencia de acordes más complejos o específicos que resuelvan cómodamente este tipo de casos, lo más razonable para un usuario competente es alternar con rapidez al modo QWERTY, evitando así que la escritura resulte innecesariamente lenta o forzada.

Lo mismo ocurre en contextos donde la escritura no responde propiamente a un español ortográficamente regular o pensado para la lectura humana ordinaria. Casos evidentes son las contraseñas, los nombres de usuario, las direcciones de correo electrónico, ciertas rutas, comandos técnicos, identificadores, direcciones especializadas u otras secuencias que requieren una precisión estricta carácter por carácter. En todos estos supuestos, insistir en escribir mediante CID no solo puede resultar incómodo, sino directamente contraproducente.

Por ello, el escritor competente de CID no es simplemente aquel que conoce muchos acordes, sino también aquel que sabe **cuándo no conviene utilizarlos**. Parte del dominio real del sistema consiste precisamente en reconocer sus límites prácticos y en alternar con naturalidad entre **modo CID** y **modo QWERTY** según lo exija la situación concreta.

A ello debe añadirse el uso inteligente de la **bitácora CID**. Esta no debe entenderse como un mero adorno visual o como una curiosidad estética del programa, sino como un apoyo real para la escritura. Su función consiste en ofrecer una referencia inmediata de lo que el usuario está introduciendo y del modo en que el sistema lo está interpretando.

Aunque esto pueda parecer evidente, en la práctica puede evitar numerosas confusiones. No es raro que, especialmente en fases tempranas del aprendizaje o incluso durante el uso rápido, un acorde se confunda con otro o que una combinación no haya sido ejecutada exactamente como se pretendía. En tales casos, la bitácora actúa como mecanismo de retroalimentación visual y permite detectar con rapidez si el bloque que el sistema está preparando coincide o no con la intención del usuario.

Saber escribir con CID, por tanto, no consiste únicamente en dominar acordes, sino también en saber interpretar el contexto, elegir el modo de escritura adecuado y utilizar la bitácora como una herramienta activa de apoyo durante la producción del texto.

### Utilizar la tecla CID de manera competente

Escribir con **CID** no consiste únicamente en conocer acordes, sino también en saber utilizar con soltura la **tecla CID** y la **tecla auxiliar**. Ambas cumplen una función importante dentro del sistema, pues permiten comunicar al motor cuándo debe mantenerse abierta una construcción y cuándo debe quedar asentada.

Aunque el motor CID dispone de mecanismos propios que permiten escribir con relativa comodidad sin necesidad de mantener la tecla CID pulsada en todo momento, el uso competente de esta tecla sigue siendo una herramienta especialmente valiosa cuando no se tiene una velocidad de escritura constante.

La tecla CID funciona, en esencia, como un **pedal**. Mientras permanece pulsada, los acordes que recibe el sistema continúan formando parte de la misma construcción lógica dentro de la bitácora. Cuando se suelta, el contenido pendiente queda asentado de manera manual. En la práctica, esto permite que varios acordes se agrupen dentro de una misma palabra antes de cerrarse definitivamente.

Por ello, un modo de escritura perfectamente válido dentro de CID consiste en utilizar la tecla CID como pedal de asentado manual. Visto desde fuera, el gesto puede recordar al de alguien que pulsa y suelta con frecuencia la barra espaciadora, pero en realidad se trata de una forma de controlar con mayor precisión el momento exacto en que una palabra o bloque queda cerrado.

Por supuesto, si el usuario posee una velocidad suficientemente constante, también puede optar por escribir una palabra completa únicamente mediante los acordes que requiere y dejar un pequeño margen para que el sistema la autoasiente por sí solo. No obstante, el uso del pedal sigue siendo una herramienta especialmente útil cuando se desea tener mayor control o cuando el ritmo de escritura no es completamente uniforme.

La tecla CID principal admite además una acción especial mediante **doble toque rápido** cuando la bitácora se encuentra vacía. Aunque el comportamiento previsto originalmente estaba ligado al borrado del último asentado, en la práctica puede entenderse mejor como una forma de **recuperar el último bloque reciente** para seguir trabajando sobre él. Esto permite añadir más acordes a una palabra que haya quedado incompleta, lo cual resulta especialmente útil en errores como asentar antes de tiempo.

Por ello, el escritor competente de CID no solo debe saber ejecutar acordes, sino también reaccionar con rapidez cuando una palabra ha sido cerrada demasiado pronto. El doble toque de la tecla CID principal puede servir entonces como gesto de corrección inmediata, evitando que un fallo menor interrumpa innecesariamente el ritmo de escritura.

A todo ello debe añadirse el papel de la **tecla auxiliar**. Esta existe precisamente para aquellos casos en los que el teclado físico no soporta correctamente ciertos acordes ejecutados junto con la tecla CID principal. En tales situaciones, el usuario competente debe saber reconocer cuándo su hardware introduce limitaciones de matriz o de pulsación simultánea y recurrir entonces a la tecla auxiliar como sustituto operativo del pedal principal en los acordes problemáticos.

En consecuencia, utilizar bien la tecla CID no significa simplemente pulsarla cuando convenga, sino entenderla como una herramienta central de control dentro del sistema. Saber cuándo mantenerla, cuándo soltarla, cuándo recurrir al doble toque y cuándo sustituirla por la tecla auxiliar forma parte de la competencia real de cualquier escritor de CID.

### La práctica real del escritor CID

Lo que vuelve competente a un escritor de **CID** no es tanto la cantidad de cosas que sabe de forma teórica, sino el tiempo que ha pasado aplicándolas en la práctica. Como ocurre con casi cualquier habilidad, el dominio de este sistema requiere tiempo, práctica y constancia para alcanzar un nivel de escritura razonablemente sólido.

Será decisión de cada usuario determinar hasta qué punto merece la pena invertir esfuerzo en este sistema y si dicho esfuerzo resulta verdaderamente útil para el tipo de tareas que realiza. No obstante, en términos generales, aprender CID equivale en buena medida a aprender una nueva forma de mecanografía desde cero.

Aunque CID ha sido concebido para no exigir el grado de dureza técnica que tradicionalmente se asocia a la estenografía, las diferencias que mantiene respecto de la escritura convencional son suficientemente importantes como para que cualquier usuario procedente de QWERTY necesite, de manera inevitable, un periodo de adaptación. Dicho de otro modo, existe necesariamente una fase inicial de aprendizaje en la que el sistema todavía no resulta natural y en la que solo la práctica continuada permite consolidar los nuevos hábitos de escritura.

Por ello, quien aspire a dominar CID no debe limitarse a comprender su lógica, sino también a ejercitarla de forma repetida hasta que deje de sentirse extraña. Solo entonces comienzan a interiorizarse de verdad tanto los acordes como el uso del teclado CID, de la bitácora, de la tecla CID y de los cambios de modo cuando son necesarios.

Así pues, CID no es solamente un sistema de escritura. Es también una práctica que debe ser aprendida.

## Conclusiones

Con todo lo expuesto a lo largo de este manual, puede afirmarse que **CID** no debe entenderse simplemente como un programa más para Windows, sino como un sistema de escritura propio que, aun en su estado actual de desarrollo, posee ya una lógica interna clara, una forma de uso definida y una propuesta concreta de escritura basada en acordes.

A lo largo de estas páginas se ha descrito su naturaleza como sistema, el papel del motor CID como implementación práctica, la función del teclado CID, el proceso de configuración inicial, el sentido de la bitácora, la utilidad del diccionario base y las nociones más elementales que debería desarrollar quien desee comenzar a escribir con este método. Todo ello permite formarse una idea suficientemente sólida de qué es CID, cómo funciona en la práctica y qué exige de quien pretenda utilizarlo con cierta competencia.

También ha quedado claro que CID no se encuentra todavía en una fase completamente cerrada ni estandarizada. En tanto versión beta, continúa sujeto a ajustes, revisiones y cambios futuros, especialmente en lo relativo a la comodidad de ciertos acordes, al refinamiento del motor y a la elaboración de materiales de aprendizaje más pedagógicos. Por ello, este manual no ha pretendido ser una guía definitiva ni un curso de formación, sino un documento de orientación técnica y práctica sobre el estado actual del sistema.

En consecuencia, quien se acerque hoy a CID debe hacerlo entendiendo que se encuentra ante una herramienta en crecimiento: ya funcional, ya utilizable, pero todavía abierta a evolución. Precisamente por ello, el objetivo de este manual no ha sido enseñar exhaustivamente a dominar el sistema, sino dejar asentadas las bases necesarias para comprenderlo, explorarlo y, en la medida de lo posible, comenzar a utilizarlo con criterio.

Si en el futuro el proyecto alcanza una versión más madura y estable, será natural que esta documentación conviva con materiales más guiados, más pedagógicos y más accesibles para un público más amplio. Por ahora, sin embargo, este manual cumple la función de fijar con claridad qué es CID, cómo opera y qué clase de aprendizaje requiere.

Con ello, puede darse por concluida esta introducción práctica al sistema CID en su estado actual.