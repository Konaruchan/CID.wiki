# Introducción

El manual de desarrollo reúne la documentación técnica de CID. Aquí se documenta el entorno base del proyecto, la estructura real del repositorio, la forma de cargarlo localmente en Visual Studio, el sistema de referencias `CID-XX-YY` y la organización de la documentación por scripts y por bloques internos.

CID está desarrollado en C++ como un proyecto nativo para Windows dentro de Visual Studio. La solución principal del repositorio es `Motor_CID.slnx`, y el contenido real del proyecto se encuentra dentro de la carpeta `Motor_CID`, donde se agrupan los archivos fuente, las cabeceras y los recursos propios del sistema, incluyendo también los diccionarios `.cid`. El repositorio refleja de forma bastante directa la estructura de trabajo real del proyecto y no añade una jerarquía artificial ajena al propio entorno de Visual Studio.

## Entorno base

CID está pensado para desarrollarse en Windows, usando Visual Studio como entorno principal y C++ como lenguaje de implementación. La referencia principal de trabajo es la solución `Motor_CID.slnx`, abierta directamente desde Visual Studio. El proyecto se mantiene como una aplicación nativa de escritorio y su flujo de desarrollo es el habitual de un proyecto de C++ para Windows.

## Requisitos generales

Para trabajar con el proyecto en local se parte de un entorno estándar de desarrollo en Windows. El supuesto general es disponer de Visual Studio correctamente instalado con soporte para desarrollo en C++, junto con las herramientas normales de compilación para escritorio. CID, en su estado actual, no depende de una cadena de preparación especialmente compleja ni de un sistema de paquetes externo que obligue a reconstruir el proyecto antes de abrirlo.

## Estructura del repositorio

La estructura base actual del repositorio es la siguiente:

```text
Motor_CID.slnx
Motor_CID/
.gitignore
.gitattributes
LICENSE
```

La carpeta `Motor_CID` contiene los archivos reales del proyecto. Ahí se encuentran los `.cpp`, los `.h`, los diccionarios `.cid` y el resto de recursos directamente ligados al funcionamiento del sistema. Los archivos `.gitignore`, `.gitattributes` y `LICENSE` forman parte del repositorio, pero no de la lógica interna de CID.

## Cargar el proyecto localmente

Para trabajar con CID en local, el flujo es el habitual de un proyecto de Visual Studio. Basta con clonar o descargar el repositorio, abrir `Motor_CID.slnx` en Visual Studio y trabajar directamente sobre el contenido de la carpeta `Motor_CID`. No existe una fase adicional de preparación compleja ni una estructura paralela que deba reconstruirse antes de compilar. El trabajo diario se realiza directamente sobre la solución y sobre los archivos reales del proyecto.

## Explicación del sistema CID-XX-YY

La documentación técnica de CID utiliza un sistema interno de referencias con formato `CID-XX-YY`. Este sistema sirve para localizar partes concretas del código de forma rápida, precisa y estable, sin depender de búsquedas ambiguas ni de números de línea frágiles.

La parte `XX` identifica un archivo del proyecto dentro del mapa general de equivalencias. La parte `YY` identifica un bloque lógico concreto dentro de ese archivo, siguiendo el orden vertical de aparición de arriba abajo. De este modo, una referencia como `CID-12-49` no señala una línea exacta, sino un bloque reconocible y documentado dentro de la sección <a href="#cid-12">CID-12</a>, correspondiente al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.cpp"><code>superposicion_cid.cpp</code></a>.

Este sistema se usa tanto en la wiki como en el desarrollo diario del proyecto. Las referencias `CID-XX` y `CID-XX-YY` pueden aparecer en documentación, issues, notas técnicas, revisiones o discusiones internas. Su función es permitir que cualquier parte importante del código pueda señalarse de forma uniforme y estable.

## Equivalencias

La siguiente relación fija la equivalencia oficial entre los archivos principales del proyecto y su identificador `CID-XX`. Esta nomenclatura debe usarse de forma consistente en la wiki, en las issues y en cualquier contexto de desarrollo de CID.

* <a href="#cid-01">CID-01</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/main.cpp"><code>main.cpp</code></a>
* <a href="#cid-02">CID-02</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.cpp"><code>teclado_cid.cpp</code></a>
* <a href="#cid-03">CID-03</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>
* <a href="#cid-04">CID-04</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.cpp"><code>detector_acorde.cpp</code></a>
* <a href="#cid-05">CID-05</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.h"><code>detector_acorde.h</code></a>
* <a href="#cid-06">CID-06</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.cpp"><code>bitacora_cid.cpp</code></a>
* <a href="#cid-07">CID-07</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.h"><code>bitacora_cid.h</code></a>
* <a href="#cid-08">CID-08</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/gestor_asentado.cpp"><code>gestor_asentado.cpp</code></a>
* <a href="#cid-09">CID-09</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/gestor_asentado.h"><code>gestor_asentado.h</code></a>
* <a href="#cid-10">CID-10</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/diccionario_cid.cpp"><code>diccionario_cid.cpp</code></a>
* <a href="#cid-11">CID-11</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/diccionario_cid.h"><code>diccionario_cid.h</code></a>
* <a href="#cid-12">CID-12</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.cpp"><code>superposicion_cid.cpp</code></a>
* <a href="#cid-13">CID-13</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>
* <a href="#cid-14">CID-14</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.cpp"><code>calibracion_teclado.cpp</code></a>
* <a href="#cid-15">CID-15</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a>
* <a href="#cid-16">CID-16</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/setup_teclado_cid.cpp"><code>setup_teclado_cid.cpp</code></a>
* <a href="#cid-17">CID-17</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/setup_teclado_cid.h"><code>setup_teclado_cid.h</code></a>
* <a href="#cid-18">CID-18</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.cpp"><code>panel_contexto_texto.cpp</code></a>
* <a href="#cid-19">CID-19</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.h"><code>panel_contexto_texto.h</code></a>
* <a href="#cid-20">CID-20</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/inyeccion_texto.cpp"><code>inyeccion_texto.cpp</code></a>
* <a href="#cid-21">CID-21</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/inyeccion_texto.h"><code>inyeccion_texto.h</code></a>
* <a href="#cid-22">CID-22</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/layout_teclado_visual.cpp"><code>layout_teclado_visual.cpp</code></a>
* <a href="#cid-23">CID-23</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/layout_teclado_visual.h"><code>layout_teclado_visual.h</code></a>
* <a href="#cid-24">CID-24</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/mapa_teclas_cid.cpp"><code>mapa_teclas_cid.cpp</code></a>
* <a href="#cid-25">CID-25</a> — <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/mapa_teclas_cid.h"><code>mapa_teclas_cid.h</code></a>


# Archivos

A continuación se reúnen las secciones individuales de cada archivo principal del proyecto. Cada entrada `CID-XX` corresponde a un archivo concreto de CID y actúa como punto de acceso a su documentación técnica dentro de esta misma página.

En cada caso, la referencia `CID-XX` funciona como identificador documental interno, mientras que el nombre del archivo mantiene su enlace directo al repositorio. Dentro de cada sección de archivo se documentarán después sus bloques internos `CID-XX-YY`, siguiendo la misma lógica de navegación técnica usada en el resto del manual.

## Como leer cada documento

Cada bloque `CID-XX-YY` de la documentación sigue una plantilla fija. La idea de esa plantilla no es adornar el texto ni repetir el código con otras palabras, sino convertir cada bloque del proyecto en una unidad técnica fácil de leer, entender y localizar.

La cabecera del bloque empieza siempre con su identificador completo y una descripción breve. Esa primera línea sirve para fijar exactamente qué parte del archivo se está documentando. Por ejemplo, una entrada como `CID-12-07 — Inicialización del buffer de superposición` indica de forma inmediata dos cosas: primero, que se está hablando del séptimo bloque documentado dentro de <a href="#cid-12">CID-12</a>; y segundo, cuál es la función concreta de ese bloque dentro del archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.cpp"><code>superposicion_cid.cpp</code></a>.

Después de esa cabecera, la plantilla se organiza en cuatro apartados. El apartado “Qué hace” resume la responsabilidad del bloque. No explica todavía cada detalle interno, sino que deja claro para qué existe ese fragmento de código dentro del conjunto. El apartado “Cómo funciona” describe el comportamiento interno del bloque de forma un poco más desarrollada, explicando el orden general de sus pasos, validaciones, decisiones o efectos. El apartado “Pseudocódigo” traduce esa lógica a una secuencia corta y legible en español, para que el lector pueda captar la mecánica del bloque sin tener que leer inmediatamente la implementación real. Por último, el apartado “Relaciones” conecta ese bloque con otras partes documentadas del proyecto, indicando qué otros `CID-XX-YY` usa, de cuáles depende o desde cuáles suele ser llamado.

## CID-01

La referencia <a href="#cid-01">CID-01</a> corresponde al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/main.cpp"><code>main.cpp</code></a>. Este archivo actúa como punto de entrada del motor CID. Su responsabilidad principal es preparar el entorno de arranque, validar los recursos base necesarios, iniciar los módulos principales del sistema y mantener el bucle principal de mensajes de Windows hasta el cierre del proceso.

Dentro de <a href="#cid-01">CID-01</a> también se centraliza la secuencia de apagado ordenado del motor. Por eso aquí se concentran tanto la resolución de rutas críticas como el arranque de la superposición, el panel contextual, el teclado, el detector de acordes, el gestor de asentado y el diccionario base. En términos prácticos, <a href="#cid-01">CID-01</a> es la pieza que ensambla el resto del sistema y coordina su ciclo de vida.

### Índice interno de bloques

* <a href="#cid-01-01">CID-01-01</a>
* <a href="#cid-01-02">CID-01-02</a>
* <a href="#cid-01-03">CID-01-03</a>
* <a href="#cid-01-04">CID-01-04</a>
* <a href="#cid-01-05">CID-01-05</a>
* <a href="#cid-01-06">CID-01-06</a>
* <a href="#cid-01-07">CID-01-07</a>
* <a href="#cid-01-08">CID-01-08</a>
* <a href="#cid-01-09">CID-01-09</a>
* <a href="#cid-01-10">CID-01-10</a>
* <a href="#cid-01-11">CID-01-11</a>
* <a href="#cid-01-12">CID-01-12</a>
* <a href="#cid-01-13">CID-01-13</a>
* <a href="#cid-01-14">CID-01-14</a>
* <a href="#cid-01-15">CID-01-15</a>
* <a href="#cid-01-16">CID-01-16</a>
* <a href="#cid-01-17">CID-01-17</a>
* <a href="#cid-01-18">CID-01-18</a>
* <a href="#cid-01-19">CID-01-19</a>
* <a href="#cid-01-20">CID-01-20</a>
* <a href="#cid-01-21">CID-01-21</a>
* <a href="#cid-01-22">CID-01-22</a>
* <a href="#cid-01-23">CID-01-23</a>
* <a href="#cid-01-24">CID-01-24</a>
* <a href="#cid-01-25">CID-01-25</a>
* <a href="#cid-01-26">CID-01-26</a>
* <a href="#cid-01-27">CID-01-27</a>
* <a href="#cid-01-28">CID-01-28</a>
* <a href="#cid-01-29">CID-01-29</a>
* <a href="#cid-01-30">CID-01-30</a>
* <a href="#cid-01-31">CID-01-31</a>
* <a href="#cid-01-32">CID-01-32</a>
* <a href="#cid-01-33">CID-01-33</a>
* <a href="#cid-01-34">CID-01-34</a>
* <a href="#cid-01-35">CID-01-35</a>
* <a href="#cid-01-36">CID-01-36</a>
* <a href="#cid-01-37">CID-01-37</a>
* <a href="#cid-01-38">CID-01-38</a>
* <a href="#cid-01-39">CID-01-39</a>
* <a href="#cid-01-40">CID-01-40</a>
* <a href="#cid-01-41">CID-01-41</a>
* <a href="#cid-01-42">CID-01-42</a>
* <a href="#cid-01-43">CID-01-43</a>
* <a href="#cid-01-44">CID-01-44</a>

---

### <a id="cid-01-01"></a>CID-01-01

**Qué hace:**  
Incluye las cabeceras base del sistema y de la biblioteca estándar que necesita el punto de entrada del motor para trabajar con Windows, cadenas y contenedores simples.

**Cómo funciona:**  
Este bloque habilita el acceso a la API Win32 y a tipos estándar usados en el resto del archivo, como `std::wstring`. No contiene lógica ejecutable, pero define dependencias mínimas necesarias para compilar el arranque del motor.

**Pseudocódigo:**  
```text
incluir API de Windows
incluir soporte de cadenas
incluir soporte de vectores
````

**Relaciones:**

* Prepara el entorno de compilación para todo <a href="#cid-01">CID-01</a>.
* Da soporte indirecto a <a href="#cid-01-04">CID-01-04</a>, <a href="#cid-01-05">CID-01-05</a>, <a href="#cid-01-06">CID-01-06</a> y el resto de bloques con lógica Win32.

---

### <a id="cid-01-02"></a>CID-01-02

**Qué hace:**
Incluye los módulos internos del proyecto que el punto de entrada necesita para ensamblar el motor completo.

**Cómo funciona:**
Este bloque conecta `main.cpp` con los subsistemas principales: teclado, detector de acordes, bitácora, gestor de asentado, diccionario, superposición, calibración, setup y panel contextual. A partir de estas inclusiones, el punto de entrada puede iniciar, detener y conectar dichos componentes.

**Pseudocódigo:**

```text
incluir módulos internos del motor
habilitar acceso a arranque, parada y conexión entre subsistemas
```

**Relaciones:**

* Da acceso a <a href="#cid-01-11">CID-01-11</a>, <a href="#cid-01-16">CID-01-16</a>, <a href="#cid-01-17">CID-01-17</a>, <a href="#cid-01-22">CID-01-22</a>, <a href="#cid-01-23">CID-01-23</a>, <a href="#cid-01-32">CID-01-32</a>, <a href="#cid-01-33">CID-01-33</a>, <a href="#cid-01-34">CID-01-34</a> y <a href="#cid-01-35">CID-01-35</a>.
* Enlaza con archivos como <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>, <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.h"><code>detector_acorde.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.

---

### <a id="cid-01-03"></a>CID-01-03

**Qué hace:**
Define los identificadores internos usados para registrar y diferenciar las dos hotkeys globales principales del motor.

**Cómo funciona:**
Se asignan dos constantes enteras estables que luego se usan al registrar las hotkeys y al interpretar los mensajes `WM_HOTKEY` en el bucle principal. De este modo, cada combinación de teclado puede mapearse a una acción distinta sin ambigüedad.

**Pseudocódigo:**

```text
definir ID de hotkey de salida
definir ID de hotkey de cambio de modo
```

**Relaciones:**

* Usado por <a href="#cid-01-14">CID-01-14</a>, <a href="#cid-01-15">CID-01-15</a>, <a href="#cid-01-39">CID-01-39</a>, <a href="#cid-01-40">CID-01-40</a> y <a href="#cid-01-43">CID-01-43</a>.

---

### <a id="cid-01-04"></a>CID-01-04

**Qué hace:**
Proporciona una función auxiliar mínima para escribir mensajes de depuración en la salida del depurador de Windows.

**Cómo funciona:**
Recibe una cadena ancha, la envía mediante `OutputDebugStringW` y añade un salto de línea como segunda escritura. Con esto unifica el registro básico del archivo sin repetir código de depuración cada vez.

**Pseudocódigo:**

```text
enviar texto al depurador
enviar salto de línea
```

**Relaciones:**

* Usado por <a href="#cid-01-13">CID-01-13</a>, <a href="#cid-01-21">CID-01-21</a>, <a href="#cid-01-24">CID-01-24</a>, <a href="#cid-01-29">CID-01-29</a>, <a href="#cid-01-39">CID-01-39</a> y <a href="#cid-01-44">CID-01-44</a>.

---

### <a id="cid-01-05"></a>CID-01-05

**Qué hace:**
Valida si una ruta existe y corresponde a un archivo real, no a un directorio.

**Cómo funciona:**
Consulta los atributos del sistema de archivos con `GetFileAttributesW`. Si la consulta falla, la ruta no existe. Si la consulta tiene éxito pero el atributo indica directorio, la ruta tampoco se acepta como archivo válido.

**Pseudocódigo:**

```text
leer atributos de la ruta
si la ruta no existe:
    devolver falso
si la ruta es un directorio:
    devolver falso
devolver verdadero
```

**Relaciones:**

* Usado por <a href="#cid-01-08">CID-01-08</a>, <a href="#cid-01-20">CID-01-20</a> y <a href="#cid-01-22">CID-01-22</a>.

---

### <a id="cid-01-06"></a>CID-01-06

**Qué hace:**
Resuelve la carpeta base desde la que se ejecuta el motor.

**Cómo funciona:**
Obtiene la ruta completa del ejecutable actual con `GetModuleFileNameW`, la convierte en `std::wstring` y elimina el nombre del archivo para quedarse solo con el directorio contenedor. Esa carpeta sirve como base para construir rutas relativas a recursos críticos.

**Pseudocódigo:**

```text
obtener ruta completa del ejecutable
quedarse con el directorio padre
devolver directorio
```

**Relaciones:**

* Usado por <a href="#cid-01-08">CID-01-08</a>, <a href="#cid-01-09">CID-01-09</a>, <a href="#cid-01-10">CID-01-10</a> y <a href="#cid-01-28">CID-01-28</a>.

---

### <a id="cid-01-07"></a>CID-01-07

**Qué hace:**
Construye rutas completas a partir de dos fragmentos, asegurando que el separador entre ambos sea correcto.

**Cómo funciona:**
Si la primera parte está vacía devuelve directamente la segunda. Si la primera ya termina en barra o contrabarra, concatena sin añadir nada. En caso contrario inserta una contrabarra intermedia.

**Pseudocódigo:**

```text
si la primera parte está vacía:
    devolver la segunda
si la primera parte ya termina en separador:
    devolver concatenación directa
devolver primera parte + separador + segunda parte
```

**Relaciones:**

* Usado por <a href="#cid-01-08">CID-01-08</a>, <a href="#cid-01-09">CID-01-09</a> y <a href="#cid-01-10">CID-01-10</a>.

---

### <a id="cid-01-08"></a>CID-01-08

**Qué hace:**
Intenta localizar el diccionario base del motor en la ruta esperada y, opcionalmente, registra qué ruta se ha probado.

**Cómo funciona:**
Parte del directorio del ejecutable, construye la ruta `Diccionarios\cid0.cid` y la escribe en el buffer de trazado si este existe. Después comprueba si el archivo está presente. Si lo está, devuelve la ruta válida; si no, devuelve una cadena vacía.

**Pseudocódigo:**

```text
obtener directorio del ejecutable
construir ruta a Diccionarios/cid0.cid
si hay buffer de trazado:
    guardar ruta probada
si el archivo existe:
    devolver ruta
devolver vacío
```

**Relaciones:**

* Usa <a href="#cid-01-05">CID-01-05</a>, <a href="#cid-01-06">CID-01-06</a> y <a href="#cid-01-07">CID-01-07</a>.
* Es llamado desde <a href="#cid-01-27">CID-01-27</a>.

---

### <a id="cid-01-09"></a>CID-01-09

**Qué hace:**
Construye la ruta esperada del archivo `keyboard-layout.json`.

**Cómo funciona:**
Toma como base el directorio del ejecutable y concatena el nombre del archivo de layout. No valida su existencia; solo resuelve la ubicación esperada.

**Pseudocódigo:**

```text
obtener directorio del ejecutable
unir con keyboard-layout.json
devolver ruta
```

**Relaciones:**

* Usa <a href="#cid-01-06">CID-01-06</a> y <a href="#cid-01-07">CID-01-07</a>.
* Es llamado desde <a href="#cid-01-19">CID-01-19</a>.

---

### <a id="cid-01-10"></a>CID-01-10

**Qué hace:**
Construye la ruta esperada del archivo `keyboard-calibration.json`.

**Cómo funciona:**
Usa el directorio del ejecutable como base y concatena el nombre del archivo de calibración persistente. Su cometido es centralizar la ruta para evitar duplicación dentro del arranque.

**Pseudocódigo:**

```text
obtener directorio del ejecutable
unir con keyboard-calibration.json
devolver ruta
```

**Relaciones:**

* Usa <a href="#cid-01-06">CID-01-06</a> y <a href="#cid-01-07">CID-01-07</a>.
* Es llamado desde <a href="#cid-01-19">CID-01-19</a>.

---

### <a id="cid-01-11"></a>CID-01-11

**Qué hace:**
Centraliza la secuencia de limpieza de emergencia usada cuando el arranque falla tras haber iniciado parcialmente algunos módulos.

**Cómo funciona:**
Detiene explícitamente los subsistemas que pueden haber quedado activos y luego libera las hotkeys registradas, pero solo si cada una se registró correctamente. Así evita fugas de estado parcial antes de abandonar el proceso.

**Pseudocódigo:**

```text
detener teclado
detener detector
detener gestor de asentado
detener panel contextual
detener superposición
si la hotkey de salida existe:
    liberarla
si la hotkey de cambio de modo existe:
    liberarla
```

**Relaciones:**

* Llama a funciones de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>, <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.h"><code>detector_acorde.h</code></a>, <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/gestor_asentado.h"><code>gestor_asentado.h</code></a>, <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.h"><code>panel_contexto_texto.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Es usado por <a href="#cid-01-20">CID-01-20</a>, <a href="#cid-01-22">CID-01-22</a>, <a href="#cid-01-23">CID-01-23</a>, <a href="#cid-01-28">CID-01-28</a>, <a href="#cid-01-31">CID-01-31</a>, <a href="#cid-01-32">CID-01-32</a>, <a href="#cid-01-33">CID-01-33</a> y <a href="#cid-01-35">CID-01-35</a>.

---

### <a id="cid-01-12"></a>CID-01-12

**Qué hace:**
Define el punto de entrada real del proceso y concentra toda la secuencia de arranque, operación y cierre del motor CID.

**Cómo funciona:**
La función `wWinMain` ejecuta el flujo completo del proceso: registra trazas iniciales, intenta reservar hotkeys, inicia la UI de soporte, comprueba recursos obligatorios, ejecuta setup si hace falta, carga calibración y diccionario, arranca los subsistemas principales, entra en el bucle de mensajes y, al salir, detiene y libera todo de forma ordenada.

**Pseudocódigo:**

```text
registrar estado inicial
registrar hotkeys
iniciar superposición y panel
validar layout y calibración
cargar bitácora y diccionario
iniciar gestor, detector y teclado
entrar en bucle de mensajes
al salir:
    detener módulos
    liberar hotkeys
    terminar
```

**Relaciones:**

* Contiene internamente <a href="#cid-01-13">CID-01-13</a> a <a href="#cid-01-44">CID-01-44</a>.
* Usa como helpers previos <a href="#cid-01-04">CID-01-04</a> a <a href="#cid-01-11">CID-01-11</a>.

---

### <a id="cid-01-13"></a>CID-01-13

**Qué hace:**
Emite las primeras trazas de depuración del proceso para dejar constancia del arranque y de los atajos principales disponibles.

**Cómo funciona:**
Llama varias veces al helper de log con mensajes fijos que describen el inicio del motor, la hotkey de salida, la hotkey de cambio de modo y la ruta usual para ver la salida de depuración.

**Pseudocódigo:**

```text
escribir mensaje de arranque
escribir hotkey de salida
escribir hotkey de cambio de modo
escribir dónde ver logs
```

**Relaciones:**

* Usa <a href="#cid-01-04">CID-01-04</a>.
* Está dentro de <a href="#cid-01-12">CID-01-12</a>.

---

### <a id="cid-01-14"></a>CID-01-14

**Qué hace:**
Intenta registrar la combinación global de salida del motor.

**Cómo funciona:**
Llama a `RegisterHotKey` con el identificador de salida y la combinación `Ctrl + Shift + F9`. Guarda el resultado en una bandera booleana y, si falla, registra una advertencia pero no aborta el arranque.

**Pseudocódigo:**

```text
intentar registrar hotkey de salida
si falla:
    escribir advertencia
```

**Relaciones:**

* Usa <a href="#cid-01-03">CID-01-03</a> y <a href="#cid-01-04">CID-01-04</a>.
* Su resultado se usa en <a href="#cid-01-11">CID-01-11</a>, <a href="#cid-01-16">CID-01-16</a>, <a href="#cid-01-17">CID-01-17</a>, <a href="#cid-01-39">CID-01-39</a> y <a href="#cid-01-43">CID-01-43</a>.

---

### <a id="cid-01-15"></a>CID-01-15

**Qué hace:**
Intenta registrar la combinación global que alterna entre modo CID y modo QWERTY.

**Cómo funciona:**
Registra la hotkey `Ctrl + Shift + F11`, almacena el resultado y, si no puede reservarla, emite una advertencia pero permite que el motor siga arrancando.

**Pseudocódigo:**

```text
intentar registrar hotkey de cambio de modo
si falla:
    escribir advertencia
```

**Relaciones:**

* Usa <a href="#cid-01-03">CID-01-03</a> y <a href="#cid-01-04">CID-01-04</a>.
* Su resultado se usa en <a href="#cid-01-11">CID-01-11</a>, <a href="#cid-01-16">CID-01-16</a>, <a href="#cid-01-17">CID-01-17</a>, <a href="#cid-01-40">CID-01-40</a> y <a href="#cid-01-43">CID-01-43</a>.

---

### <a id="cid-01-16"></a>CID-01-16

**Qué hace:**
Arranca la superposición visual principal del motor y detiene el inicio si ese componente no puede crearse.

**Cómo funciona:**
Invoca `IniciarSuperposicionCID` con la instancia del proceso. Si el arranque falla, muestra un mensaje de error, libera las hotkeys que se hubieran reservado y termina el proceso con código de error.

**Pseudocódigo:**

```text
si no se puede iniciar la superposición:
    mostrar error
    liberar hotkeys si existen
    salir con error
```

**Relaciones:**

* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Usa resultados de <a href="#cid-01-14">CID-01-14</a> y <a href="#cid-01-15">CID-01-15</a>.
* Precede a <a href="#cid-01-17">CID-01-17</a>.

---

### <a id="cid-01-17"></a>CID-01-17

**Qué hace:**
Arranca el panel contextual de texto, que complementa a la superposición principal.

**Cómo funciona:**
Llama a `IniciarPanelContextoTexto`. Si falla, muestra un mensaje de error, detiene la superposición ya iniciada, libera hotkeys y termina el proceso con error.

**Pseudocódigo:**

```text
si no se puede iniciar el panel contextual:
    mostrar error
    detener superposición
    liberar hotkeys si existen
    salir con error
```

**Relaciones:**

* Usa <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.h"><code>panel_contexto_texto.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Depende de que <a href="#cid-01-16">CID-01-16</a> haya tenido éxito.

---

### <a id="cid-01-18"></a>CID-01-18

**Qué hace:**
Establece el estado visual inicial que la superposición debe mostrar justo después de arrancar.

**Cómo funciona:**
Inicializa la bitácora visual como vacía, actualiza el texto del último asentado con el modo actual y sincroniza la bandera visual de modo QWERTY según el estado interno del sistema.

**Pseudocódigo:**

```text
mostrar bitácora vacía
mostrar modo actual
actualizar bandera visual de modo QWERTY
```

**Relaciones:**

* Usa funciones de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Consulta el estado de modo del teclado.
* Prepara el estado antes de <a href="#cid-01-19">CID-01-19</a>.

---

### <a id="cid-01-19"></a>CID-01-19

**Qué hace:**
Obtiene las rutas base necesarias para trabajar con el layout visual del teclado y su calibración persistente.

**Cómo funciona:**
Llama a los helpers de resolución de rutas y guarda los resultados en constantes locales que se reutilizan en los bloques posteriores de validación, setup y carga de calibración.

**Pseudocódigo:**

```text
resolver ruta del layout
resolver ruta de la calibración
guardar ambas rutas
```

**Relaciones:**

* Usa <a href="#cid-01-09">CID-01-09</a> y <a href="#cid-01-10">CID-01-10</a>.
* Alimenta a <a href="#cid-01-20">CID-01-20</a>, <a href="#cid-01-21">CID-01-21</a>, <a href="#cid-01-22">CID-01-22</a>, <a href="#cid-01-23">CID-01-23</a> y <a href="#cid-01-24">CID-01-24</a>.

---

### <a id="cid-01-20"></a>CID-01-20

**Qué hace:**
Comprueba que el archivo `keyboard-layout.json` exista antes de intentar cualquier operación de setup o calibración.

**Cómo funciona:**
Valida la ruta resuelta del layout. Si el archivo falta, construye un mensaje detallado con la ruta esperada, informa al usuario y ejecuta una limpieza fatal antes de abortar el arranque.

**Pseudocódigo:**

```text
si no existe el layout:
    construir mensaje con ruta esperada
    mostrar error
    ejecutar limpieza fatal
    salir con error
```

**Relaciones:**

* Usa <a href="#cid-01-05">CID-01-05</a>, <a href="#cid-01-11">CID-01-11</a> y datos de <a href="#cid-01-19">CID-01-19</a>.
* Precede a <a href="#cid-01-21">CID-01-21</a>.

---

### <a id="cid-01-21"></a>CID-01-21

**Qué hace:**
Deja constancia en la salida de depuración de la ruta exacta del layout visual encontrado.

**Cómo funciona:**
Compone un mensaje con la ruta ya validada y lo envía al helper de log. Sirve como traza útil para inspección y diagnóstico del arranque.

**Pseudocódigo:**

```text
construir mensaje con ruta de layout
escribir log
```

**Relaciones:**

* Usa <a href="#cid-01-04">CID-01-04</a>.
* Se apoya en la ruta validada por <a href="#cid-01-20">CID-01-20</a>.

---

### <a id="cid-01-22"></a>CID-01-22

**Qué hace:**
Lanza el proceso de setup del teclado cuando todavía no existe una calibración persistente.

**Cómo funciona:**
Comprueba si `keyboard-calibration.json` existe. Si no existe, llama al módulo de setup con la ruta objetivo de calibración y un buffer de error. Si el setup falla, informa al usuario, ejecuta limpieza fatal y aborta.

**Pseudocódigo:**

```text
si no existe archivo de calibración:
    ejecutar setup de teclado
    si falla:
        mostrar error
        ejecutar limpieza fatal
        salir con error
```

**Relaciones:**

* Usa <a href="#cid-01-05">CID-01-05</a>, <a href="#cid-01-11">CID-01-11</a> y datos de <a href="#cid-01-19">CID-01-19</a>.
* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/setup_teclado_cid.h"><code>setup_teclado_cid.h</code></a>.
* Precede a <a href="#cid-01-23">CID-01-23</a>.

---

### <a id="cid-01-23"></a>CID-01-23

**Qué hace:**
Carga la calibración persistida del teclado y detiene el arranque si el archivo no puede interpretarse correctamente.

**Cómo funciona:**
Llama a `CargarCalibracionTeclado` con la ruta de calibración y un buffer de error. Si la operación falla, construye un mensaje completo con ruta y motivo, lo muestra y ejecuta la limpieza fatal.

**Pseudocódigo:**

```text
intentar cargar calibración
si falla:
    construir mensaje con ruta y error
    mostrar error
    ejecutar limpieza fatal
    salir con error
```

**Relaciones:**

* Usa <a href="#cid-01-11">CID-01-11</a> y datos de <a href="#cid-01-19">CID-01-19</a>.
* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a>.
* Precede a <a href="#cid-01-24">CID-01-24</a>.

---

### <a id="cid-01-24"></a>CID-01-24

**Qué hace:**
Emite una traza de depuración indicando desde qué archivo se cargó la calibración válida.

**Cómo funciona:**
Compone un mensaje con la ruta de calibración y lo envía al helper de log. Da visibilidad al origen efectivo de la configuración cargada.

**Pseudocódigo:**

```text
construir mensaje con ruta de calibración
escribir log
```

**Relaciones:**

* Usa <a href="#cid-01-04">CID-01-04</a>.
* Se apoya en el éxito de <a href="#cid-01-23">CID-01-23</a>.

---

### <a id="cid-01-25"></a>CID-01-25

**Qué hace:**
Crea la bitácora principal del motor y la configura con sus límites iniciales.

**Cómo funciona:**
Instancia un objeto `BitacoraCID`, ajusta el máximo de entradas almacenadas y el número máximo de líneas visibles para la representación en pantalla.

**Pseudocódigo:**

```text
crear bitácora
configurar máximo de historial
configurar máximo de líneas visuales
```

**Relaciones:**

* Usa <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.h"><code>bitacora_cid.h</code></a>.
* Su objeto se usa en <a href="#cid-01-26">CID-01-26</a>, <a href="#cid-01-32">CID-01-32</a> y <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-01-26"></a>CID-01-26

**Qué hace:**
Actualiza la superposición con el estado visual inicial de la bitácora recién creada.

**Cómo funciona:**
Consulta el estado visual actual de la bitácora y lo envía a la superposición para que ambos sistemas arranquen sincronizados desde el principio.

**Pseudocódigo:**

```text
obtener estado visual de la bitácora
enviarlo a la superposición
```

**Relaciones:**

* Depende de <a href="#cid-01-25">CID-01-25</a>.
* Usa funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.

---

### <a id="cid-01-27"></a>CID-01-27

**Qué hace:**
Recupera la ruta efectiva del diccionario base y conserva la información de trazado usada para diagnosticar fallos.

**Cómo funciona:**
Declara buffers locales de trazado y ruta, y delega la resolución al helper específico del diccionario base.

**Pseudocódigo:**

```text
crear buffer de trazado
resolver ruta de cid0
guardar ruta y trazado
```

**Relaciones:**

* Usa <a href="#cid-01-08">CID-01-08</a>.
* Sus resultados se usan en <a href="#cid-01-28">CID-01-28</a>, <a href="#cid-01-29">CID-01-29</a> y <a href="#cid-01-31">CID-01-31</a>.

---

### <a id="cid-01-28"></a>CID-01-28

**Qué hace:**
Interrumpe el arranque cuando no se puede encontrar el diccionario base obligatorio.

**Cómo funciona:**
Comprueba si la ruta resuelta del diccionario está vacía. Si lo está, construye un mensaje detallado con el directorio del ejecutable y el trazado intentado, lo muestra y ejecuta limpieza fatal.

**Pseudocódigo:**

```text
si la ruta del diccionario está vacía:
    construir mensaje con directorio y trazado
    mostrar error
    ejecutar limpieza fatal
    salir con error
```

**Relaciones:**

* Usa datos de <a href="#cid-01-27">CID-01-27</a>, <a href="#cid-01-06">CID-01-06</a> y <a href="#cid-01-11">CID-01-11</a>.
* Precede a <a href="#cid-01-29">CID-01-29</a> y <a href="#cid-01-31">CID-01-31</a>.

---

### <a id="cid-01-29"></a>CID-01-29

**Qué hace:**
Emite una traza de depuración con la ruta final del diccionario base encontrado.

**Cómo funciona:**
Compone un mensaje informativo a partir de la ruta válida y lo envía al sistema de log.

**Pseudocódigo:**

```text
construir mensaje con ruta del diccionario
escribir log
```

**Relaciones:**

* Usa <a href="#cid-01-04">CID-01-04</a>.
* Se apoya en el éxito de <a href="#cid-01-28">CID-01-28</a>.

---

### <a id="cid-01-30"></a>CID-01-30

**Qué hace:**
Crea el objeto de diccionario que se usará durante la ejecución y prepara un buffer para posibles errores de carga.

**Cómo funciona:**
Instancia `DiccionarioCID` y declara una cadena ancha para recibir mensajes de error procedentes del proceso de carga desde archivo.

**Pseudocódigo:**

```text
crear objeto diccionario
crear buffer de error
```

**Relaciones:**

* Usa <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/diccionario_cid.h"><code>diccionario_cid.h</code></a>.
* Precede a <a href="#cid-01-31">CID-01-31</a> y <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-01-31"></a>CID-01-31

**Qué hace:**
Carga el diccionario base desde disco y detiene el arranque si el archivo existe pero no puede interpretarse correctamente.

**Cómo funciona:**
Invoca `CargarDesdeArchivo` sobre el objeto diccionario. Si la operación falla, muestra un mensaje con la ruta y el error recibido, ejecuta limpieza fatal y termina el proceso.

**Pseudocódigo:**

```text
intentar cargar diccionario desde archivo
si falla:
    construir mensaje con ruta y error
    mostrar error
    ejecutar limpieza fatal
    salir con error
```

**Relaciones:**

* Depende de <a href="#cid-01-27">CID-01-27</a> y <a href="#cid-01-30">CID-01-30</a>.
* Usa <a href="#cid-01-11">CID-01-11</a>.
* Precede a <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-01-32"></a>CID-01-32

**Qué hace:**
Arranca el gestor de asentado con una configuración inicial de retardo y acceso a la bitácora principal.

**Cómo funciona:**
Llama a `IniciarGestorAsentado` con un retardo base de 400 ms y la referencia a la bitácora. Si el módulo no puede iniciarse, muestra un error, ejecuta limpieza fatal y aborta.

**Pseudocódigo:**

```text
iniciar gestor de asentado con retardo y bitácora
si falla:
    mostrar error
    ejecutar limpieza fatal
    salir con error
```

**Relaciones:**

* Usa la bitácora creada en <a href="#cid-01-25">CID-01-25</a>.
* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/gestor_asentado.h"><code>gestor_asentado.h</code></a>.
* Precede a <a href="#cid-01-33">CID-01-33</a>.

---

### <a id="cid-01-33"></a>CID-01-33

**Qué hace:**
Arranca el detector de acordes con la ventana temporal usada para agrupar pulsaciones.

**Cómo funciona:**
Llama a `IniciarDetectorAcorde` con un valor de 60 ms. Si falla, informa al usuario, ejecuta limpieza fatal y detiene el arranque.

**Pseudocódigo:**

```text
iniciar detector de acordes con ventana temporal
si falla:
    mostrar error
    ejecutar limpieza fatal
    salir con error
```

**Relaciones:**

* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.h"><code>detector_acorde.h</code></a>.
* Usa <a href="#cid-01-11">CID-01-11</a>.
* Precede a <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-01-34"></a>CID-01-34

**Qué hace:**
Enlaza los objetos y callbacks principales necesarios para que el flujo del motor funcione de forma integrada.

**Cómo funciona:**
Entrega al sistema el puntero a la bitácora, el puntero al diccionario cargado y el callback que debe recibir los eventos de teclado CID. Este bloque no arranca módulos nuevos, pero establece las conexiones lógicas entre los ya preparados.

**Pseudocódigo:**

```text
conectar bitácora al sistema
conectar diccionario al sistema
registrar callback de teclado
```

**Relaciones:**

* Usa la bitácora de <a href="#cid-01-25">CID-01-25</a> y el diccionario de <a href="#cid-01-30">CID-01-30</a>.
* Llama a funciones de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.h"><code>bitacora_cid.h</code></a>, <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/diccionario_cid.h"><code>diccionario_cid.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>.
* Precede a <a href="#cid-01-35">CID-01-35</a>.

---

### <a id="cid-01-35"></a>CID-01-35

**Qué hace:**
Arranca el subsistema de teclado CID, último paso principal antes de entrar en el bucle de mensajes.

**Cómo funciona:**
Invoca `IniciarTecladoCID`. Si el módulo no puede iniciar la captura de entrada, informa al usuario, ejecuta limpieza fatal y aborta.

**Pseudocódigo:**

```text
iniciar módulo de teclado CID
si falla:
    mostrar error
    ejecutar limpieza fatal
    salir con error
```

**Relaciones:**

* Usa funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>.
* Depende de la conexión previa realizada en <a href="#cid-01-34">CID-01-34</a>.
* Precede a <a href="#cid-01-36">CID-01-36</a>.

---

### <a id="cid-01-36"></a>CID-01-36

**Qué hace:**
Reserva la estructura `MSG` que se utilizará durante el bucle principal de mensajes.

**Cómo funciona:**
Declara una variable local `MSG msg;` que actuará como contenedor de cada mensaje recuperado por `GetMessageW`.

**Pseudocódigo:**

```text
declarar estructura de mensaje de Windows
```

**Relaciones:**

* Prepara <a href="#cid-01-37">CID-01-37</a>.

---

### <a id="cid-01-37"></a>CID-01-37

**Qué hace:**
Ejecuta el bucle principal del proceso Windows mientras existan mensajes válidos por procesar.

**Cómo funciona:**
Llama repetidamente a `GetMessageW`. Mientras esta función devuelva un valor positivo, el motor procesa el mensaje, primero verificando si es una hotkey propia y, en caso contrario, reenviándolo al sistema.

**Pseudocódigo:**

```text
mientras haya mensajes válidos:
    revisar si es hotkey del motor
    si no lo es:
        traducir y despachar mensaje
```

**Relaciones:**

* Contiene internamente <a href="#cid-01-38">CID-01-38</a>, <a href="#cid-01-39">CID-01-39</a>, <a href="#cid-01-40">CID-01-40</a> y <a href="#cid-01-41">CID-01-41</a>.
* Precede al cierre ordenado de <a href="#cid-01-42">CID-01-42</a>.

---

### <a id="cid-01-38"></a>CID-01-38

**Qué hace:**
Detecta dentro del bucle principal si el mensaje actual corresponde a una hotkey del motor.

**Cómo funciona:**
Comprueba si el tipo de mensaje es `WM_HOTKEY`. Si lo es, entra en la rama de gestión propia del motor, donde se evaluará si la hotkey corresponde a salida o a cambio de modo.

**Pseudocódigo:**

```text
si el mensaje es una hotkey:
    procesar ramas internas del motor
```

**Relaciones:**

* Forma parte de <a href="#cid-01-37">CID-01-37</a>.
* Da paso a <a href="#cid-01-39">CID-01-39</a> y <a href="#cid-01-40">CID-01-40</a>.

---

### <a id="cid-01-39"></a>CID-01-39

**Qué hace:**
Cierra el motor cuando se activa la hotkey de salida registrada.

**Cómo funciona:**
Comprueba que la hotkey de salida se haya registrado correctamente y que el identificador del mensaje coincida con el de salida. Si ambas condiciones se cumplen, registra una traza y rompe el bucle principal.

**Pseudocódigo:**

```text
si existe hotkey de salida y el mensaje es esa hotkey:
    escribir log
    salir del bucle
```

**Relaciones:**

* Usa <a href="#cid-01-03">CID-01-03</a>, <a href="#cid-01-04">CID-01-04</a> y el resultado de <a href="#cid-01-14">CID-01-14</a>.
* Está dentro de <a href="#cid-01-38">CID-01-38</a>.

---

### <a id="cid-01-40"></a>CID-01-40

**Qué hace:**
Gestiona la hotkey que alterna el modo de entrada y sincroniza el cambio con la UI.

**Cómo funciona:**
Comprueba que la hotkey de cambio de modo exista y que el mensaje actual corresponda a ella. Si es así, alterna el modo interno, actualiza el texto de estado mostrado por la superposición y refresca la bandera visual de modo QWERTY. Finalmente consume el mensaje con `continue`.

**Pseudocódigo:**

```text
si existe hotkey de cambio de modo y el mensaje es esa hotkey:
    alternar modo interno
    actualizar texto visual del modo
    actualizar bandera visual QWERTY
    continuar bucle
```

**Relaciones:**

* Usa <a href="#cid-01-03">CID-01-03</a> y el resultado de <a href="#cid-01-15">CID-01-15</a>.
* Llama a funciones visuales de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Está dentro de <a href="#cid-01-38">CID-01-38</a>.

---

### <a id="cid-01-41"></a>CID-01-41

**Qué hace:**
Permite que el resto de mensajes del proceso sigan el flujo estándar de Windows cuando no corresponden a hotkeys propias o no han sido consumidos.

**Cómo funciona:**
Llama a `TranslateMessage` y `DispatchMessageW` con el mensaje actual. Así mantiene el comportamiento normal del bucle de mensajes para todo lo que no sea lógica específica del motor.

**Pseudocódigo:**

```text
traducir mensaje
despachar mensaje
```

**Relaciones:**

* Forma parte de <a href="#cid-01-37">CID-01-37</a>.
* Se ejecuta cuando <a href="#cid-01-38">CID-01-38</a> no consume el mensaje.

---

### <a id="cid-01-42"></a>CID-01-42

**Qué hace:**
Ejecuta la secuencia normal de apagado de los módulos activos cuando el proceso abandona el bucle principal.

**Cómo funciona:**
Detiene explícitamente el teclado, el detector, el gestor de asentado, el panel contextual y la superposición. A diferencia de la limpieza fatal, aquí se trata del camino normal de cierre del proceso.

**Pseudocódigo:**

```text
detener teclado
detener detector
detener gestor de asentado
detener panel contextual
detener superposición
```

**Relaciones:**

* Usa los mismos subsistemas que <a href="#cid-01-11">CID-01-11</a>, pero en el cierre normal.
* Precede a <a href="#cid-01-43">CID-01-43</a>.

---

### <a id="cid-01-43"></a>CID-01-43

**Qué hace:**
Libera las hotkeys globales al final del cierre normal del proceso.

**Cómo funciona:**
Comprueba las banderas de registro de cada hotkey y llama a `UnregisterHotKey` solo cuando la reserva correspondiente se realizó con éxito.

**Pseudocódigo:**

```text
si la hotkey de salida existe:
    liberarla
si la hotkey de cambio de modo existe:
    liberarla
```

**Relaciones:**

* Usa resultados de <a href="#cid-01-14">CID-01-14</a> y <a href="#cid-01-15">CID-01-15</a>.
* Precede a <a href="#cid-01-44">CID-01-44</a>.

---

### <a id="cid-01-44"></a>CID-01-44

**Qué hace:**
Cierra formalmente la ejecución del motor registrando una traza final y devolviendo un código de salida exitoso.

**Cómo funciona:**
Escribe un último mensaje de depuración indicando que el motor ha terminado y devuelve `0` como señal de finalización correcta del proceso.

**Pseudocódigo:**

```text
escribir log de cierre
devolver éxito
```

**Relaciones:**

* Usa <a href="#cid-01-04">CID-01-04</a>.
* Es el cierre final de <a href="#cid-01-12">CID-01-12</a>.


## CID-02

La referencia <a href="#cid-02">CID-02</a> corresponde al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.cpp"><code>teclado_cid.cpp</code></a>. Este archivo implementa el módulo de captura global de teclado de CID. Su responsabilidad principal es instalar el hook de bajo nivel, filtrar los eventos recibidos, decidir qué teclas deben dejarse pasar y cuáles deben interceptarse, y reenviar al resto del sistema únicamente los eventos relevantes para el flujo de entrada CID.

Dentro de <a href="#cid-02">CID-02</a> también se mantiene el estado interno necesario para distinguir entre modo CID y modo QWERTY, controlar autorepeticiones, evitar interferencias con texto inyectado por el propio sistema y notificar actividad escribible al panel contextual. En términos prácticos, <a href="#cid-02">CID-02</a> es la capa que se sienta entre el teclado físico y el resto del motor, decidiendo en tiempo real cómo debe tratarse cada pulsación.

### Índice interno de bloques

* <a href="#cid-02-01">CID-02-01</a>
* <a href="#cid-02-02">CID-02-02</a>
* <a href="#cid-02-03">CID-02-03</a>
* <a href="#cid-02-04">CID-02-04</a>
* <a href="#cid-02-05">CID-02-05</a>
* <a href="#cid-02-06">CID-02-06</a>
* <a href="#cid-02-07">CID-02-07</a>
* <a href="#cid-02-08">CID-02-08</a>
* <a href="#cid-02-09">CID-02-09</a>
* <a href="#cid-02-10">CID-02-10</a>
* <a href="#cid-02-11">CID-02-11</a>
* <a href="#cid-02-12">CID-02-12</a>
* <a href="#cid-02-13">CID-02-13</a>
* <a href="#cid-02-14">CID-02-14</a>
* <a href="#cid-02-15">CID-02-15</a>
* <a href="#cid-02-16">CID-02-16</a>
* <a href="#cid-02-17">CID-02-17</a>
* <a href="#cid-02-18">CID-02-18</a>
* <a href="#cid-02-19">CID-02-19</a>
* <a href="#cid-02-20">CID-02-20</a>
* <a href="#cid-02-21">CID-02-21</a>
* <a href="#cid-02-22">CID-02-22</a>
* <a href="#cid-02-23">CID-02-23</a>
* <a href="#cid-02-24">CID-02-24</a>
* <a href="#cid-02-25">CID-02-25</a>
* <a href="#cid-02-26">CID-02-26</a>
* <a href="#cid-02-27">CID-02-27</a>
* <a href="#cid-02-28">CID-02-28</a>
* <a href="#cid-02-29">CID-02-29</a>
* <a href="#cid-02-30">CID-02-30</a>
* <a href="#cid-02-31">CID-02-31</a>
* <a href="#cid-02-32">CID-02-32</a>
* <a href="#cid-02-33">CID-02-33</a>
* <a href="#cid-02-34">CID-02-34</a>
* <a href="#cid-02-35">CID-02-35</a>
* <a href="#cid-02-36">CID-02-36</a>
* <a href="#cid-02-37">CID-02-37</a>
* <a href="#cid-02-38">CID-02-38</a>
* <a href="#cid-02-39">CID-02-39</a>
* <a href="#cid-02-40">CID-02-40</a>
* <a href="#cid-02-41">CID-02-41</a>
* <a href="#cid-02-42">CID-02-42</a>
* <a href="#cid-02-43">CID-02-43</a>
* <a href="#cid-02-44">CID-02-44</a>
* <a href="#cid-02-45">CID-02-45</a>
* <a href="#cid-02-46">CID-02-46</a>
* <a href="#cid-02-47">CID-02-47</a>
* <a href="#cid-02-48">CID-02-48</a>

---

### <a id="cid-02-01"></a>CID-02-01

**Qué hace:**  
Incluye la interfaz pública del propio módulo de teclado CID.

**Cómo funciona:**  
Este bloque importa la cabecera que declara las funciones públicas del módulo, permitiendo que la implementación de <a href="#cid-02">CID-02</a> coincida con la interfaz expuesta al resto del proyecto.

**Pseudocódigo:**  
```text
incluir interfaz pública del teclado CID
````

**Relaciones:**

* Prepara la implementación de todo <a href="#cid-02">CID-02</a>.
* Se corresponde con <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>.

---

### <a id="cid-02-02"></a>CID-02-02

**Qué hace:**
Incluye módulos auxiliares necesarios para el filtrado de entrada y la interacción con otros subsistemas.

**Cómo funciona:**
Este bloque enlaza la captura de teclado con la calibración cargada, la detección de texto inyectado y la activación del panel contextual. Gracias a estas inclusiones, el hook puede tomar decisiones apoyándose en el resto del motor.

**Pseudocódigo:**

```text
incluir calibración del teclado
incluir control de inyección de texto
incluir panel contextual
```

**Relaciones:**

* Da soporte a <a href="#cid-02-13">CID-02-13</a>, <a href="#cid-02-24">CID-02-24</a>, <a href="#cid-02-27">CID-02-27</a> y <a href="#cid-02-32">CID-02-32</a>.
* Enlaza con <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a>, <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/inyeccion_texto.h"><code>inyeccion_texto.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.h"><code>panel_contexto_texto.h</code></a>.

---

### <a id="cid-02-03"></a>CID-02-03

**Qué hace:**
Incluye las cabeceras del sistema y de texto necesarias para el hook global.

**Cómo funciona:**
Aporta acceso a la API Win32 y a `std::wstring`, que se usan para instalar el hook y para generar mensajes de depuración del módulo.

**Pseudocódigo:**

```text
incluir API de Windows
incluir soporte de cadenas
```

**Relaciones:**

* Prepara el entorno de compilación para <a href="#cid-02-06">CID-02-06</a>, <a href="#cid-02-20">CID-02-20</a> y <a href="#cid-02-39">CID-02-39</a>.

---

### <a id="cid-02-04"></a>CID-02-04

**Qué hace:**
Define el estado global principal del módulo: hook instalado, callback registrado y modo activo.

**Cómo funciona:**
Mantiene tres variables estáticas persistentes. `g_hook` guarda el identificador del hook global, `g_callback` almacena la función que recibirá los eventos CID ya filtrados y `g_modo_cid` conserva si el sistema está en modo CID o en modo QWERTY.

**Pseudocódigo:**

```text
guardar referencia al hook global
guardar callback de eventos
guardar modo activo del teclado
```

**Relaciones:**

* Usado por <a href="#cid-02-20">CID-02-20</a>, <a href="#cid-02-36">CID-02-36</a>, <a href="#cid-02-42">CID-02-42</a>, <a href="#cid-02-45">CID-02-45</a>, <a href="#cid-02-46">CID-02-46</a>, <a href="#cid-02-47">CID-02-47</a> y <a href="#cid-02-48">CID-02-48</a>.

---

### <a id="cid-02-05"></a>CID-02-05

**Qué hace:**
Mantiene el estado de teclas pulsadas para detectar autorepeticiones por virtual key y por scan code.

**Cómo funciona:**
Define dos buffers booleanos de 256 posiciones. Uno indexa por virtual key y otro por scan code. Estos estados permiten distinguir entre una pulsación nueva y una repetición automática generada por mantener una tecla presionada.

**Pseudocódigo:**

```text
crear buffer de estado por virtual key
crear buffer de estado por scan code
```

**Relaciones:**

* Usado por <a href="#cid-02-17">CID-02-17</a>, <a href="#cid-02-18">CID-02-18</a>, <a href="#cid-02-19">CID-02-19</a>, <a href="#cid-02-28">CID-02-28</a>, <a href="#cid-02-29">CID-02-29</a>, <a href="#cid-02-30">CID-02-30</a>, <a href="#cid-02-34">CID-02-34</a> y <a href="#cid-02-35">CID-02-35</a>.

---

### <a id="cid-02-06"></a>CID-02-06

**Qué hace:**
Envía mensajes de depuración del módulo de teclado al visor de salida de Windows.

**Cómo funciona:**
Recibe una cadena `std::wstring`, le añade un salto de línea y la envía a `OutputDebugStringW`. Sirve como helper interno para registrar arranques, cierres y errores del módulo.

**Pseudocódigo:**

```text
añadir salto de línea al mensaje
enviar mensaje al depurador
```

**Relaciones:**

* Usado por <a href="#cid-02-40">CID-02-40</a>, <a href="#cid-02-41">CID-02-41</a>, <a href="#cid-02-44">CID-02-44</a>, <a href="#cid-02-47">CID-02-47</a> y <a href="#cid-02-48">CID-02-48</a>.

---

### <a id="cid-02-07"></a>CID-02-07

**Qué hace:**
Comprueba si una virtual key cabe dentro del rango de indexación de los buffers internos.

**Cómo funciona:**
Verifica que el valor de la virtual key sea menor que 256. Esto permite usarla con seguridad como índice sobre el buffer `g_vk_abajo`.

**Pseudocódigo:**

```text
si la virtual key es menor que 256:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usado por <a href="#cid-02-17">CID-02-17</a>, <a href="#cid-02-28">CID-02-28</a>, <a href="#cid-02-29">CID-02-29</a>, <a href="#cid-02-30">CID-02-30</a>, <a href="#cid-02-34">CID-02-34</a> y <a href="#cid-02-35">CID-02-35</a>.

---

### <a id="cid-02-08"></a>CID-02-08

**Qué hace:**
Comprueba si un scan code cabe dentro del rango de indexación de los buffers internos.

**Cómo funciona:**
Valida que el scan code sea menor que 256 para poder usarlo con seguridad como índice sobre `g_sc_abajo`.

**Pseudocódigo:**

```text
si el scan code es menor que 256:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usado por <a href="#cid-02-13">CID-02-13</a>, <a href="#cid-02-18">CID-02-18</a>, <a href="#cid-02-29">CID-02-29</a> y <a href="#cid-02-35">CID-02-35</a>.

---

### <a id="cid-02-09"></a>CID-02-09

**Qué hace:**
Detecta si la tecla Control está activa en el instante actual.

**Cómo funciona:**
Consulta `GetAsyncKeyState` sobre `VK_CONTROL` y comprueba el bit alto para saber si Control está presionado en tiempo real.

**Pseudocódigo:**

```text
consultar estado asíncrono de Control
devolver si está activo
```

**Relaciones:**

* Usado por <a href="#cid-02-25">CID-02-25</a>.

---

### <a id="cid-02-10"></a>CID-02-10

**Qué hace:**
Detecta si la tecla Alt está activa en el instante actual.

**Cómo funciona:**
Consulta `GetAsyncKeyState` sobre `VK_MENU` y comprueba el bit alto para decidir si Alt está presionado.

**Pseudocódigo:**

```text
consultar estado asíncrono de Alt
devolver si está activo
```

**Relaciones:**

* Usado por <a href="#cid-02-25">CID-02-25</a>.

---

### <a id="cid-02-11"></a>CID-02-11

**Qué hace:**
Detecta si alguna tecla Windows está activa en el instante actual.

**Cómo funciona:**
Consulta el estado asíncrono de `VK_LWIN` y `VK_RWIN`. Si cualquiera de ambas aparece activa, el bloque devuelve verdadero.

**Pseudocódigo:**

```text
consultar tecla Windows izquierda
consultar tecla Windows derecha
devolver si alguna está activa
```

**Relaciones:**

* Usado por <a href="#cid-02-25">CID-02-25</a>.

---

### <a id="cid-02-12"></a>CID-02-12

**Qué hace:**
Identifica si la virtual key recibida corresponde al pedal principal físico de CID.

**Cómo funciona:**
Compara directamente la virtual key con `VK_SPACE`. En la configuración actual del sistema, la barra espaciadora actúa como pedal principal.

**Pseudocódigo:**

```text
si la virtual key es espacio:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usado por <a href="#cid-02-14">CID-02-14</a> y <a href="#cid-02-31">CID-02-31</a>.

---

### <a id="cid-02-13"></a>CID-02-13

**Qué hace:**
Comprueba si un scan code corresponde a una tecla CID reconocida por la calibración cargada.

**Cómo funciona:**
Primero valida que el scan code sea indexable. Después consulta `NombreTeclaCID_PorScanCode`. Si esta función devuelve un nombre válido, el scan code pertenece a una tecla CID calibrada.

**Pseudocódigo:**

```text
si el scan code no es válido:
    devolver falso
consultar nombre CID por scan code
si existe nombre:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usa <a href="#cid-02-08">CID-02-08</a>.
* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a>.
* Es usado por <a href="#cid-02-14">CID-02-14</a>.

---

### <a id="cid-02-14"></a>CID-02-14

**Qué hace:**
Determina si una tecla física pertenece al conjunto operativo de entrada CID.

**Cómo funciona:**
Primero comprueba si la tecla es el pedal principal físico. Si no lo es, delega en la validación por scan code calibrado. Con esto cubre tanto el pedal como el resto de teclas CID reconocidas por la calibración actual.

**Pseudocódigo:**

```text
si la tecla es el pedal principal:
    devolver verdadero
devolver si el scan code está calibrado como tecla CID
```

**Relaciones:**

* Usa <a href="#cid-02-12">CID-02-12</a> y <a href="#cid-02-13">CID-02-13</a>.
* Es usado por <a href="#cid-02-31">CID-02-31</a>.

---

### <a id="cid-02-15"></a>CID-02-15

**Qué hace:**
Permite pasar ciertas teclas de formato incluso cuando CID está activo.

**Cómo funciona:**
Evalúa la virtual key contra un conjunto cerrado de teclas permitidas, como retroceso, enter, tabulador y shift. Estas teclas no se bloquean en modo CID porque forman parte de la edición o del formato básico.

**Pseudocódigo:**

```text
si la tecla está en la lista de formato permitido:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usado por <a href="#cid-02-30">CID-02-30</a>.

---

### <a id="cid-02-16"></a>CID-02-16

**Qué hace:**
Determina si una virtual key pertenece al conjunto de entrada escribible normal de QWERTY.

**Cómo funciona:**
Acepta letras, números y un conjunto de teclas de puntuación y operadores habituales. Sirve para distinguir teclas que normalmente generan texto de otras que no son escribibles.

**Pseudocódigo:**

```text
si la tecla es letra o número:
    devolver verdadero
si la tecla está en la lista de signos escribibles:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usado por <a href="#cid-02-26">CID-02-26</a> y <a href="#cid-02-34">CID-02-34</a>.

---

### <a id="cid-02-17"></a>CID-02-17

**Qué hace:**
Detecta autorepetición por virtual key y actualiza su estado de pulsación.

**Cómo funciona:**
Si la tecla sale del rango indexable, no detecta repetición. Si el evento es de liberación, limpia el estado y devuelve falso. Si es pulsación, comprueba si ya estaba marcada como abajo, marca la tecla como pulsada y devuelve si era repetida.

**Pseudocódigo:**

```text
si la tecla no está en rango:
    devolver falso
si el evento es liberación:
    limpiar estado
    devolver falso
leer si ya estaba abajo
marcar como abajo
devolver si era repetida
```

**Relaciones:**

* Usa <a href="#cid-02-07">CID-02-07</a>.
* Es usado por <a href="#cid-02-27">CID-02-27</a> y <a href="#cid-02-31">CID-02-31</a>.

---

### <a id="cid-02-18"></a>CID-02-18

**Qué hace:**
Detecta autorepetición por scan code y actualiza su estado de pulsación.

**Cómo funciona:**
Aplica la misma lógica que el control por virtual key, pero sobre el buffer indexado por scan code. Esto es útil para teclas CID físicas reconocidas por su calibración concreta.

**Pseudocódigo:**

```text
si el scan code no está en rango:
    devolver falso
si el evento es liberación:
    limpiar estado
    devolver falso
leer si ya estaba abajo
marcar como abajo
devolver si era repetida
```

**Relaciones:**

* Usa <a href="#cid-02-08">CID-02-08</a>.
* Es usado por <a href="#cid-02-31">CID-02-31</a>.

---

### <a id="cid-02-19"></a>CID-02-19

**Qué hace:**
Reinicia por completo el estado interno de teclas pulsadas del módulo.

**Cómo funciona:**
Recorre ambos buffers de 256 posiciones y marca todas las entradas como no pulsadas. Se usa al arrancar el módulo y al cambiar de modo para evitar estados residuales.

**Pseudocódigo:**

```text
para cada posición de los buffers:
    marcar virtual key como arriba
    marcar scan code como arriba
```

**Relaciones:**

* Usa el estado definido en <a href="#cid-02-05">CID-02-05</a>.
* Es usado por <a href="#cid-02-38">CID-02-38</a>, <a href="#cid-02-44">CID-02-44</a>, <a href="#cid-02-47">CID-02-47</a> y <a href="#cid-02-48">CID-02-48</a>.

---

### <a id="cid-02-20"></a>CID-02-20

**Qué hace:**
Procesa cada evento recibido por el hook global y decide si dejar pasar, notificar o interceptar la tecla.

**Cómo funciona:**
`HookProc` es el núcleo del módulo. Valida el evento, clasifica si es pulsación o liberación, ignora inyección propia, calcula el estado de modificadores, diferencia entre modo QWERTY y modo CID y aplica reglas distintas para teclas CID, teclas QWERTY normales, teclas de formato y teclas no escribibles. Finalmente puede reenviar el evento al sistema o consumirlo devolviendo `1`.

**Pseudocódigo:**

```text
validar evento del hook
extraer tipo de evento y datos de tecla
ignorar inyección propia
leer modificadores
si el modo es QWERTY:
    aplicar reglas QWERTY
si el modo es CID:
    aplicar reglas CID
dejar pasar o bloquear según el caso
```

**Relaciones:**

* Contiene internamente <a href="#cid-02-21">CID-02-21</a> a <a href="#cid-02-35">CID-02-35</a>.
* Usa el estado de <a href="#cid-02-04">CID-02-04</a> y <a href="#cid-02-05">CID-02-05</a>.

---

### <a id="cid-02-21"></a>CID-02-21

**Qué hace:**
Reenvía inmediatamente al siguiente hook cualquier evento inválido o no accionable.

**Cómo funciona:**
Comprueba si `nCode` es negativo, distinto de `HC_ACTION` o si la estructura de teclado es nula. En cualquiera de esos casos no intenta procesar la tecla y delega el evento al siguiente hook del sistema.

**Pseudocódigo:**

```text
si el código del hook no es válido:
    reenviar evento
si el tipo de acción no es procesable:
    reenviar evento
si no existe estructura de teclado:
    reenviar evento
```

**Relaciones:**

* Forma parte de <a href="#cid-02-20">CID-02-20</a>.
* Precede a <a href="#cid-02-22">CID-02-22</a>.

---

### <a id="cid-02-22"></a>CID-02-22

**Qué hace:**
Clasifica el evento como pulsación o liberación y descarta cualquier otro tipo.

**Cómo funciona:**
Compara `wParam` con los mensajes de pulsación y liberación del sistema. Si el evento no es ni una cosa ni la otra, se reenvía sin procesar.

**Pseudocódigo:**

```text
detectar si el evento es pulsación
detectar si el evento es liberación
si no es ninguno:
    reenviar evento
```

**Relaciones:**

* Forma parte de <a href="#cid-02-20">CID-02-20</a>.
* Precede a <a href="#cid-02-23">CID-02-23</a>.

---

### <a id="cid-02-23"></a>CID-02-23

**Qué hace:**
Extrae la virtual key y el scan code de la tecla recibida.

**Cómo funciona:**
Lee ambos valores desde la estructura `KBDLLHOOKSTRUCT` y los guarda en variables locales para reutilizarlos en todas las ramas posteriores del filtrado.

**Pseudocódigo:**

```text
leer virtual key de la estructura
leer scan code de la estructura
guardar ambos valores
```

**Relaciones:**

* Forma parte de <a href="#cid-02-20">CID-02-20</a>.
* Alimenta a casi todos los bloques posteriores del hook, especialmente <a href="#cid-02-24">CID-02-24</a> a <a href="#cid-02-35">CID-02-35</a>.

---

### <a id="cid-02-24"></a>CID-02-24

**Qué hace:**
Evita interceptar eventos generados por la propia inyección de texto del sistema CID.

**Cómo funciona:**
Consulta `InyeccionActiva()`. Si el sistema está inyectando texto, el hook deja pasar inmediatamente el evento para no recapturarlo como si fuese entrada física del usuario.

**Pseudocódigo:**

```text
si la inyección de texto está activa:
    reenviar evento
```

**Relaciones:**

* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/inyeccion_texto.h"><code>inyeccion_texto.h</code></a>.
* Forma parte de <a href="#cid-02-20">CID-02-20</a>.

---

### <a id="cid-02-25"></a>CID-02-25

**Qué hace:**
Calcula el estado actual de modificadores del sistema para evitar interferencias con atajos globales.

**Cómo funciona:**
Lee el estado de Control, Alt y Windows mediante helpers específicos y combina el resultado en una bandera general llamada `hay_modificador_sistema`.

**Pseudocódigo:**

```text
leer estado de Control
leer estado de Alt
leer estado de Windows
combinar si hay algún modificador activo
```

**Relaciones:**

* Usa <a href="#cid-02-09">CID-02-09</a>, <a href="#cid-02-10">CID-02-10</a> y <a href="#cid-02-11">CID-02-11</a>.
* Alimenta a <a href="#cid-02-26">CID-02-26</a> y <a href="#cid-02-29">CID-02-29</a>.

---

### <a id="cid-02-26"></a>CID-02-26

**Qué hace:**
Gestiona el comportamiento del hook cuando el sistema está en modo QWERTY.

**Cómo funciona:**
Si `g_modo_cid` está desactivado, el bloque permite pasar toda la entrada. Solo añade lógica adicional para despertar el panel contextual al detectar pulsaciones escribibles reales sin modificadores, y para limpiar estados internos al liberar teclas.

**Pseudocódigo:**

```text
si el modo actual es QWERTY:
    si es pulsación escribible sin modificadores:
        procesar notificación de actividad
    si es liberación:
        limpiar estado interno
    reenviar evento
```

**Relaciones:**

* Depende de <a href="#cid-02-04">CID-02-04</a>, <a href="#cid-02-16">CID-02-16</a> y <a href="#cid-02-25">CID-02-25</a>.
* Contiene internamente <a href="#cid-02-27">CID-02-27</a> y <a href="#cid-02-28">CID-02-28</a>.

---

### <a id="cid-02-27"></a>CID-02-27

**Qué hace:**
Notifica actividad escribible al panel contextual solo en pulsaciones nuevas y sin modificadores de sistema en modo QWERTY.

**Cómo funciona:**
Cuando se detecta una pulsación escribible, el bloque consulta si es autorepetida mediante la virtual key. Solo si no es repetida dispara la notificación al panel contextual.

**Pseudocódigo:**

```text
si es pulsación escribible válida:
    comprobar si es repetida
    si no es repetida:
        notificar actividad al panel
```

**Relaciones:**

* Usa <a href="#cid-02-16">CID-02-16</a>, <a href="#cid-02-17">CID-02-17</a> y <a href="#cid-02-25">CID-02-25</a>.
* Llama a <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.h"><code>panel_contexto_texto.h</code></a>.
* Forma parte de <a href="#cid-02-26">CID-02-26</a>.

---

### <a id="cid-02-28"></a>CID-02-28

**Qué hace:**
Limpia el estado interno de una tecla al liberarse en modo QWERTY.

**Cómo funciona:**
Si el evento es de liberación y la virtual key es indexable, marca la tecla como no presionada en el buffer de virtual keys.

**Pseudocódigo:**

```text
si la tecla se libera y está en rango:
    limpiar estado de virtual key
```

**Relaciones:**

* Usa <a href="#cid-02-07">CID-02-07</a> y el estado de <a href="#cid-02-05">CID-02-05</a>.
* Forma parte de <a href="#cid-02-26">CID-02-26</a>.

---

### <a id="cid-02-29"></a>CID-02-29

**Qué hace:**
En modo CID deja pasar combinaciones con modificadores del sistema para no romper atajos externos.

**Cómo funciona:**
Si hay Control, Alt o Windows activos, el módulo no intercepta la tecla. Solo limpia estados internos al liberarse y reenvía el evento al sistema.

**Pseudocódigo:**

```text
si hay modificador del sistema activo:
    si el evento es liberación:
        limpiar estados internos
    reenviar evento
```

**Relaciones:**

* Usa <a href="#cid-02-25">CID-02-25</a>, <a href="#cid-02-07">CID-02-07</a> y <a href="#cid-02-08">CID-02-08</a>.
* Forma parte de <a href="#cid-02-20">CID-02-20</a>.

---

### <a id="cid-02-30"></a>CID-02-30

**Qué hace:**
En modo CID deja pasar ciertas teclas de formato permitidas y limpia su estado al liberarse.

**Cómo funciona:**
Si la virtual key corresponde a una tecla de formato permitida, el hook no la bloquea. Solo actualiza el buffer interno cuando la tecla se libera y luego deja pasar el evento.

**Pseudocódigo:**

```text
si la tecla es de formato permitido:
    si el evento es liberación:
        limpiar estado de virtual key
    reenviar evento
```

**Relaciones:**

* Usa <a href="#cid-02-15">CID-02-15</a> y <a href="#cid-02-07">CID-02-07</a>.
* Forma parte de <a href="#cid-02-20">CID-02-20</a>.

---

### <a id="cid-02-31"></a>CID-02-31

**Qué hace:**
Captura las teclas físicas de CID, detecta autorepetición y las reenvía al flujo del sistema CID.

**Cómo funciona:**
Cuando la tecla pertenece al conjunto físico de CID, el bloque decide si la repetición debe medirse por virtual key o por scan code según sea el pedal principal o una tecla calibrada. Después puede notificar actividad, llamar al callback y finalmente consume el evento devolviendo `1`.

**Pseudocódigo:**

```text
si la tecla física es una tecla CID:
    detectar si es repetida
    si es pulsación nueva:
        notificar actividad
    si existe callback:
        reenviar evento filtrado
    bloquear evento al sistema
```

**Relaciones:**

* Usa <a href="#cid-02-12">CID-02-12</a>, <a href="#cid-02-14">CID-02-14</a>, <a href="#cid-02-17">CID-02-17</a> y <a href="#cid-02-18">CID-02-18</a>.
* Contiene internamente <a href="#cid-02-32">CID-02-32</a> y <a href="#cid-02-33">CID-02-33</a>.
* Es la rama central de captura dentro de <a href="#cid-02-20">CID-02-20</a>.

---

### <a id="cid-02-32"></a>CID-02-32

**Qué hace:**
Notifica actividad escribible al panel contextual solo en pulsaciones nuevas de teclas CID.

**Cómo funciona:**
Si el evento corresponde a una pulsación y no a una autorepetición, despierta el panel contextual para indicar que existe actividad escribible relevante.

**Pseudocódigo:**

```text
si la tecla CID es una pulsación nueva:
    notificar actividad al panel
```

**Relaciones:**

* Usa el resultado de repetición calculado en <a href="#cid-02-31">CID-02-31</a>.
* Llama a <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.h"><code>panel_contexto_texto.h</code></a>.

---

### <a id="cid-02-33"></a>CID-02-33

**Qué hace:**
Llama al callback registrado evitando reenviar pulsaciones autorepetidas innecesarias.

**Cómo funciona:**
Si existe callback, el bloque lo ejecuta para liberar eventos o para pulsaciones nuevas. Las pulsaciones autorepetidas se suprimen para no saturar al detector o al consumidor del evento.

**Pseudocódigo:**

```text
si existe callback:
    si el evento no es repetición bloqueable:
        llamar al callback con los datos de tecla
```

**Relaciones:**

* Usa el callback guardado en <a href="#cid-02-04">CID-02-04</a>.
* Forma parte de <a href="#cid-02-31">CID-02-31</a>.
* Conecta con el callback registrado desde <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-02-34"></a>CID-02-34

**Qué hace:**
Bloquea teclas escribibles QWERTY normales para evitar texto accidental mientras CID está activo.

**Cómo funciona:**
Si en modo CID llega una tecla escribible típica de QWERTY que no pertenece al conjunto permitido, el bloque la consume devolviendo `1`. Solo limpia el estado de la virtual key cuando el evento es de liberación.

**Pseudocódigo:**

```text
si la tecla es escribible QWERTY normal:
    si el evento es liberación:
        limpiar estado
    bloquear evento
```

**Relaciones:**

* Usa <a href="#cid-02-16">CID-02-16</a> y <a href="#cid-02-07">CID-02-07</a>.
* Forma parte de <a href="#cid-02-20">CID-02-20</a>.

---

### <a id="cid-02-35"></a>CID-02-35

**Qué hace:**
Deja pasar el resto de teclas no escribibles y limpia sus estados internos al liberarse.

**Cómo funciona:**
Para teclas que no encajan en las ramas anteriores, el bloque solo limpia buffers si el evento es liberación y luego reenvía normalmente el mensaje al sistema.

**Pseudocódigo:**

```text
si el evento es liberación:
    limpiar estado de virtual key si aplica
    limpiar estado de scan code si aplica
reenviar evento
```

**Relaciones:**

* Usa <a href="#cid-02-07">CID-02-07</a>, <a href="#cid-02-08">CID-02-08</a> y el estado de <a href="#cid-02-05">CID-02-05</a>.
* Es la salida final de <a href="#cid-02-20">CID-02-20</a> cuando no se consumió la tecla.

---

### <a id="cid-02-36"></a>CID-02-36

**Qué hace:**
Instala el hook global de teclado CID si todavía no está activo.

**Cómo funciona:**
Funciona como punto público de arranque del módulo. Comprueba si el hook ya existe, reinicia estados internos, intenta instalar el hook global de bajo nivel y registra trazas de éxito o error.

**Pseudocódigo:**

```text
si el hook ya existe:
    devolver éxito
reiniciar estados internos
instalar hook global
si falla:
    registrar error
    devolver falso
registrar inicio correcto
devolver verdadero
```

**Relaciones:**

* Contiene internamente <a href="#cid-02-37">CID-02-37</a> a <a href="#cid-02-41">CID-02-41</a>.
* Es llamado desde <a href="#cid-01-35">CID-01-35</a>.

---

### <a id="cid-02-37"></a>CID-02-37

**Qué hace:**
Evita reinstalar el hook si el módulo ya se encuentra iniciado.

**Cómo funciona:**
Comprueba si `g_hook` ya contiene un identificador válido. Si es así, considera que el módulo ya está operativo y devuelve éxito inmediato.

**Pseudocódigo:**

```text
si el hook ya está instalado:
    devolver verdadero
```

**Relaciones:**

* Usa el estado global de <a href="#cid-02-04">CID-02-04</a>.
* Forma parte de <a href="#cid-02-36">CID-02-36</a>.

---

### <a id="cid-02-38"></a>CID-02-38

**Qué hace:**
Reinicia el estado interno de teclas antes de enganchar la captura global.

**Cómo funciona:**
Llama al helper de reinicio completo para asegurarse de que no existan estados residuales previos a la instalación del hook.

**Pseudocódigo:**

```text
reiniciar estados de teclas
```

**Relaciones:**

* Usa <a href="#cid-02-19">CID-02-19</a>.
* Forma parte de <a href="#cid-02-36">CID-02-36</a>.

---

### <a id="cid-02-39"></a>CID-02-39

**Qué hace:**
Instala el hook de bajo nivel para interceptar eventos de teclado en todo el sistema.

**Cómo funciona:**
Llama a `SetWindowsHookExW` con `WH_KEYBOARD_LL`, pasando `HookProc` como callback y el módulo actual como referencia. Si la llamada tiene éxito, el sistema empezará a enviar eventos de teclado a este módulo.

**Pseudocódigo:**

```text
llamar a instalación de hook global de teclado
guardar identificador devuelto
```

**Relaciones:**

* Usa <a href="#cid-02-20">CID-02-20</a>.
* Forma parte de <a href="#cid-02-36">CID-02-36</a>.

---

### <a id="cid-02-40"></a>CID-02-40

**Qué hace:**
Registra error y falla el arranque si no se pudo instalar el hook global.

**Cómo funciona:**
Comprueba si el identificador de hook quedó nulo tras el intento de instalación. Si es así, emite una traza de error y devuelve falso al llamador.

**Pseudocódigo:**

```text
si el hook no se instaló:
    escribir error
    devolver falso
```

**Relaciones:**

* Usa <a href="#cid-02-06">CID-02-06</a>.
* Forma parte de <a href="#cid-02-36">CID-02-36</a>.

---

### <a id="cid-02-41"></a>CID-02-41

**Qué hace:**
Registra el arranque correcto del hook global de teclado.

**Cómo funciona:**
Emite una traza informando de que la instalación del hook fue correcta y devuelve éxito al llamador.

**Pseudocódigo:**

```text
escribir log de arranque correcto
devolver verdadero
```

**Relaciones:**

* Usa <a href="#cid-02-06">CID-02-06</a>.
* Forma parte de <a href="#cid-02-36">CID-02-36</a>.

---

### <a id="cid-02-42"></a>CID-02-42

**Qué hace:**
Desinstala el hook global de teclado y limpia el estado interno del módulo.

**Cómo funciona:**
Funciona como punto público de parada. Si el hook está activo lo desengancha, después reinicia todos los estados residuales y registra el cierre del módulo.

**Pseudocódigo:**

```text
si el hook está activo:
    desinstalar hook
reiniciar estados internos
registrar cierre del módulo
```

**Relaciones:**

* Contiene internamente <a href="#cid-02-43">CID-02-43</a> y <a href="#cid-02-44">CID-02-44</a>.
* Es llamado desde <a href="#cid-01-11">CID-01-11</a> y <a href="#cid-01-42">CID-01-42</a>.

---

### <a id="cid-02-43"></a>CID-02-43

**Qué hace:**
Desengancha el hook solo si actualmente estaba activo.

**Cómo funciona:**
Comprueba si `g_hook` contiene un identificador válido. Si lo contiene, llama a `UnhookWindowsHookEx` y deja el puntero nulo.

**Pseudocódigo:**

```text
si el hook existe:
    desinstalarlo
    limpiar referencia global
```

**Relaciones:**

* Usa el estado global de <a href="#cid-02-04">CID-02-04</a>.
* Forma parte de <a href="#cid-02-42">CID-02-42</a>.

---

### <a id="cid-02-44"></a>CID-02-44

**Qué hace:**
Reinicia estados residuales y registra el cierre del módulo de teclado.

**Cómo funciona:**
Llama al reinicio completo de estados y emite una traza indicando que el hook global fue detenido.

**Pseudocódigo:**

```text
reiniciar estados de teclas
escribir log de cierre
```

**Relaciones:**

* Usa <a href="#cid-02-19">CID-02-19</a> y <a href="#cid-02-06">CID-02-06</a>.
* Forma parte de <a href="#cid-02-42">CID-02-42</a>.

---

### <a id="cid-02-45"></a>CID-02-45

**Qué hace:**
Registra el callback que recibirá los eventos de teclas CID ya filtrados por el hook.

**Cómo funciona:**
Asigna a `g_callback` la función proporcionada por el llamador. A partir de ese momento, el hook podrá reenviar eventos válidos a ese callback.

**Pseudocódigo:**

```text
guardar callback recibido
```

**Relaciones:**

* Usa el estado global de <a href="#cid-02-04">CID-02-04</a>.
* El callback registrado se usa en <a href="#cid-02-33">CID-02-33</a>.
* Es llamado desde <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-02-46"></a>CID-02-46

**Qué hace:**
Devuelve si el módulo se encuentra actualmente operando en modo CID.

**Cómo funciona:**
Retorna directamente el valor de `g_modo_cid`, sin lógica adicional.

**Pseudocódigo:**

```text
devolver modo CID actual
```

**Relaciones:**

* Usa el estado global de <a href="#cid-02-04">CID-02-04</a>.
* Es consultado desde <a href="#cid-01-18">CID-01-18</a> y <a href="#cid-01-40">CID-01-40</a>.

---

### <a id="cid-02-47"></a>CID-02-47

**Qué hace:**
Alterna entre modo CID y modo QWERTY y reinicia el estado interno del teclado.

**Cómo funciona:**
Invierte el valor de `g_modo_cid`, reinicia el estado de teclas para evitar arrastres entre modos y registra una traza indicando el nuevo estado.

**Pseudocódigo:**

```text
invertir modo actual
reiniciar estados internos
escribir log del nuevo modo
```

**Relaciones:**

* Usa <a href="#cid-02-04">CID-02-04</a>, <a href="#cid-02-19">CID-02-19</a> y <a href="#cid-02-06">CID-02-06</a>.
* Es llamado desde <a href="#cid-01-40">CID-01-40</a>.

---

### <a id="cid-02-48"></a>CID-02-48

**Qué hace:**
Establece explícitamente el modo de funcionamiento del teclado y reinicia sus estados internos.

**Cómo funciona:**
Asigna directamente el valor recibido a `g_modo_cid`, limpia el estado del módulo y registra el modo resultante. A diferencia del bloque anterior, no alterna, sino que fija el modo indicado.

**Pseudocódigo:**

```text
establecer modo recibido
reiniciar estados internos
escribir log del modo fijado
```

**Relaciones:**

* Usa <a href="#cid-02-04">CID-02-04</a>, <a href="#cid-02-19">CID-02-19</a> y <a href="#cid-02-06">CID-02-06</a>.
* Expone una operación pública complementaria a <a href="#cid-02-47">CID-02-47</a>.


## CID-03

La referencia <a href="#cid-03">CID-03</a> corresponde al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>. Este archivo define la interfaz pública del módulo de captura de teclado CID. Su responsabilidad es exponer al resto del proyecto las funciones necesarias para iniciar y detener el hook global, registrar el callback de eventos filtrados y consultar o modificar el modo operativo del teclado.

Dentro de <a href="#cid-03">CID-03</a> no hay lógica de ejecución como tal. Su función es fijar el contrato público que implementa <a href="#cid-02">CID-02</a>, manteniendo separada la declaración de la interfaz y la implementación del comportamiento. En términos prácticos, <a href="#cid-03">CID-03</a> es la puerta de entrada formal al módulo de teclado CID desde el resto del motor.

### Índice interno de bloques

* <a href="#cid-03-01">CID-03-01</a>
* <a href="#cid-03-02">CID-03-02</a>
* <a href="#cid-03-03">CID-03-03</a>
* <a href="#cid-03-04">CID-03-04</a>
* <a href="#cid-03-05">CID-03-05</a>
* <a href="#cid-03-06">CID-03-06</a>

---

### <a id="cid-03-01"></a>CID-03-01

**Qué hace:**  
Evita inclusiones múltiples de la interfaz pública del módulo de teclado CID.

**Cómo funciona:**  
Usa `#pragma once` para indicar al compilador que esta cabecera solo debe procesarse una vez por unidad de traducción. Esto previene redefiniciones y conflictos cuando el archivo es incluido desde varios puntos del proyecto.

**Pseudocódigo:**  
```text
marcar esta cabecera para inclusión única
````

**Relaciones:**

* Protege toda la interfaz declarada en <a href="#cid-03">CID-03</a>.
* Afecta indirectamente a <a href="#cid-03-03">CID-03-03</a>, <a href="#cid-03-04">CID-03-04</a>, <a href="#cid-03-05">CID-03-05</a> y <a href="#cid-03-06">CID-03-06</a>.

---

### <a id="cid-03-02"></a>CID-03-02

**Qué hace:**
Incluye los tipos base de Windows usados por la interfaz del módulo.

**Cómo funciona:**
Importa `windows.h`, que aporta definiciones como `DWORD`, necesarias para declarar correctamente el tipo de callback y las funciones públicas del módulo.

**Pseudocódigo:**

```text
incluir tipos base de Windows
```

**Relaciones:**

* Da soporte a <a href="#cid-03-03">CID-03-03</a>.
* Se apoya en <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a> como cabecera base del módulo.

---

### <a id="cid-03-03"></a>CID-03-03

**Qué hace:**
Define el tipo de callback que recibirá eventos filtrados de teclas CID.

**Cómo funciona:**
Declara un puntero a función llamado `CallbackTeclaCID`. Este callback recibe la virtual key, el scan code y el estado de pulsación, y se usa para que el módulo de captura pueda reenviar eventos ya filtrados a otra parte del sistema.

**Pseudocódigo:**

```text
definir tipo de función callback
recibe virtual key, scan code y estado de pulsación
```

**Relaciones:**

* Usa los tipos disponibles gracias a <a href="#cid-03-02">CID-03-02</a>.
* Es consumido por <a href="#cid-03-05">CID-03-05</a>.
* Se implementa realmente en <a href="#cid-02-45">CID-02-45</a> y se usa en <a href="#cid-02-33">CID-02-33</a>.

---

### <a id="cid-03-04"></a>CID-03-04

**Qué hace:**
Declara las funciones públicas de arranque y parada del hook global de teclado del sistema CID.

**Cómo funciona:**
Expone dos funciones: una para iniciar la captura global de teclado y otra para detenerla. Estas declaraciones permiten que otros módulos arranquen o apaguen el subsistema sin depender de su implementación interna.

**Pseudocódigo:**

```text
declarar función para iniciar teclado CID
declarar función para detener teclado CID
```

**Relaciones:**

* Se implementa en <a href="#cid-02-36">CID-02-36</a> y <a href="#cid-02-42">CID-02-42</a>.
* Es usado desde <a href="#cid-01-11">CID-01-11</a>, <a href="#cid-01-35">CID-01-35</a> y <a href="#cid-01-42">CID-01-42</a>.

---

### <a id="cid-03-05"></a>CID-03-05

**Qué hace:**
Declara la función que registra el callback receptor de eventos del teclado CID.

**Cómo funciona:**
Expone una operación pública que permite al resto del sistema entregar al módulo una función callback compatible con `CallbackTeclaCID`. A partir de ese registro, el módulo podrá reenviar los eventos filtrados al consumidor correspondiente.

**Pseudocódigo:**

```text
declarar función para registrar callback de teclado CID
```

**Relaciones:**

* Usa el tipo definido en <a href="#cid-03-03">CID-03-03</a>.
* Se implementa en <a href="#cid-02-45">CID-02-45</a>.
* Es usado desde <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-03-06"></a>CID-03-06

**Qué hace:**
Declara la consulta y la modificación del modo operativo entre CID y QWERTY.

**Cómo funciona:**
Expone tres funciones públicas: una para consultar el modo actual, otra para alternarlo y otra para fijarlo explícitamente. Estas declaraciones permiten que otros módulos sincronicen la lógica del sistema con el estado actual del teclado.

**Pseudocódigo:**

```text
declarar función para consultar modo actual
declarar función para alternar modo
declarar función para fijar modo explícito
```

**Relaciones:**

* Se implementa en <a href="#cid-02-46">CID-02-46</a>, <a href="#cid-02-47">CID-02-47</a> y <a href="#cid-02-48">CID-02-48</a>.
* Es usado desde <a href="#cid-01-18">CID-01-18</a> y <a href="#cid-01-40">CID-01-40</a>.


## CID-04

La referencia <a href="#cid-04">CID-04</a> corresponde al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.cpp"><code>detector_acorde.cpp</code></a>. Este archivo implementa el detector de acordes de CID. Su responsabilidad principal es recibir los eventos filtrados por el módulo de teclado, agrupar las teclas dentro de una ventana temporal, convertir esa agrupación en un acorde textual, resolverlo contra el diccionario y aplicar el resultado sobre la bitácora y la superposición visual.

Dentro de <a href="#cid-04">CID-04</a> también se mantiene el estado interno necesario para sincronizar accesos concurrentes, gestionar la ventana temporal del acorde, distinguir pedales de teclas normales, aplicar el modificador D10, evitar capturas erróneas durante la inyección de texto y coordinarse con el gestor de asentado y con el panel contextual. En términos prácticos, <a href="#cid-04">CID-04</a> es el módulo que transforma pulsaciones físicas CID en piezas lingüísticas reconocidas por el sistema.

### Índice interno de bloques

* <a href="#cid-04-01">CID-04-01</a>
* <a href="#cid-04-02">CID-04-02</a>
* <a href="#cid-04-03">CID-04-03</a>
* <a href="#cid-04-04">CID-04-04</a>
* <a href="#cid-04-05">CID-04-05</a>
* <a href="#cid-04-06">CID-04-06</a>
* <a href="#cid-04-07">CID-04-07</a>
* <a href="#cid-04-08">CID-04-08</a>
* <a href="#cid-04-09">CID-04-09</a>
* <a href="#cid-04-10">CID-04-10</a>
* <a href="#cid-04-11">CID-04-11</a>
* <a href="#cid-04-12">CID-04-12</a>
* <a href="#cid-04-13">CID-04-13</a>
* <a href="#cid-04-14">CID-04-14</a>
* <a href="#cid-04-15">CID-04-15</a>
* <a href="#cid-04-16">CID-04-16</a>
* <a href="#cid-04-17">CID-04-17</a>
* <a href="#cid-04-18">CID-04-18</a>
* <a href="#cid-04-19">CID-04-19</a>
* <a href="#cid-04-20">CID-04-20</a>
* <a href="#cid-04-21">CID-04-21</a>
* <a href="#cid-04-22">CID-04-22</a>
* <a href="#cid-04-23">CID-04-23</a>
* <a href="#cid-04-24">CID-04-24</a>
* <a href="#cid-04-25">CID-04-25</a>
* <a href="#cid-04-26">CID-04-26</a>
* <a href="#cid-04-27">CID-04-27</a>
* <a href="#cid-04-28">CID-04-28</a>
* <a href="#cid-04-29">CID-04-29</a>
* <a href="#cid-04-30">CID-04-30</a>
* <a href="#cid-04-31">CID-04-31</a>
* <a href="#cid-04-32">CID-04-32</a>
* <a href="#cid-04-33">CID-04-33</a>
* <a href="#cid-04-34">CID-04-34</a>
* <a href="#cid-04-35">CID-04-35</a>
* <a href="#cid-04-36">CID-04-36</a>
* <a href="#cid-04-37">CID-04-37</a>
* <a href="#cid-04-38">CID-04-38</a>
* <a href="#cid-04-39">CID-04-39</a>
* <a href="#cid-04-40">CID-04-40</a>
* <a href="#cid-04-41">CID-04-41</a>
* <a href="#cid-04-42">CID-04-42</a>
* <a href="#cid-04-43">CID-04-43</a>
* <a href="#cid-04-44">CID-04-44</a>
* <a href="#cid-04-45">CID-04-45</a>
* <a href="#cid-04-46">CID-04-46</a>
* <a href="#cid-04-47">CID-04-47</a>
* <a href="#cid-04-48">CID-04-48</a>
* <a href="#cid-04-49">CID-04-49</a>
* <a href="#cid-04-50">CID-04-50</a>
* <a href="#cid-04-51">CID-04-51</a>
* <a href="#cid-04-52">CID-04-52</a>
* <a href="#cid-04-53">CID-04-53</a>
* <a href="#cid-04-54">CID-04-54</a>
* <a href="#cid-04-55">CID-04-55</a>
* <a href="#cid-04-56">CID-04-56</a>
* <a href="#cid-04-57">CID-04-57</a>
* <a href="#cid-04-58">CID-04-58</a>
* <a href="#cid-04-59">CID-04-59</a>
* <a href="#cid-04-60">CID-04-60</a>
* <a href="#cid-04-61">CID-04-61</a>
* <a href="#cid-04-62">CID-04-62</a>
* <a href="#cid-04-63">CID-04-63</a>
* <a href="#cid-04-64">CID-04-64</a>
* <a href="#cid-04-65">CID-04-65</a>
* <a href="#cid-04-66">CID-04-66</a>
* <a href="#cid-04-67">CID-04-67</a>
* <a href="#cid-04-68">CID-04-68</a>
* <a href="#cid-04-69">CID-04-69</a>
* <a href="#cid-04-70">CID-04-70</a>

---

### <a id="cid-04-01"></a>CID-04-01

**Qué hace:**  
Incluye la interfaz pública del detector de acordes.

**Cómo funciona:**  
Importa la cabecera del propio módulo para que la implementación de este archivo coincida con las declaraciones públicas que expone al resto del sistema.

**Pseudocódigo:**  
```text
incluir interfaz pública del detector de acordes
````

**Relaciones:**

* Prepara la implementación completa de <a href="#cid-04">CID-04</a>.
* Se corresponde con <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.h"><code>detector_acorde.h</code></a>.

---

### <a id="cid-04-02"></a>CID-04-02

**Qué hace:**
Incluye módulos del motor usados para bitácora, diccionario, mapas, calibración y asentado.

**Cómo funciona:**
Este bloque conecta el detector con los subsistemas que necesita para resolver acordes, consultar nombres CID, aplicar resultados sobre la bitácora y coordinar el flujo con el asentado.

**Pseudocódigo:**

```text
incluir bitácora
incluir diccionario
incluir mapa de teclas CID
incluir calibración
incluir gestor de asentado
```

**Relaciones:**

* Da soporte a <a href="#cid-04-11">CID-04-11</a>, <a href="#cid-04-16">CID-04-16</a>, <a href="#cid-04-18">CID-04-18</a>, <a href="#cid-04-19">CID-04-19</a>, <a href="#cid-04-25">CID-04-25</a>, <a href="#cid-04-30">CID-04-30</a>, <a href="#cid-04-32">CID-04-32</a>, <a href="#cid-04-49">CID-04-49</a>, <a href="#cid-04-51">CID-04-51</a>, <a href="#cid-04-52">CID-04-52</a> y <a href="#cid-04-61">CID-04-61</a>.

---

### <a id="cid-04-03"></a>CID-04-03

**Qué hace:**
Incluye módulos auxiliares para inyección, superposición, modo de teclado y panel contextual.

**Cómo funciona:**
Permite que el detector evite procesar texto inyectado por el propio sistema, actualice la superposición visual, consulte o coordine el modo del teclado y despierte el panel contextual cuando detecta actividad escribible.

**Pseudocódigo:**

```text
incluir inyección de texto
incluir superposición
incluir teclado CID
incluir panel contextual
```

**Relaciones:**

* Da soporte a <a href="#cid-04-23">CID-04-23</a>, <a href="#cid-04-24">CID-04-24</a>, <a href="#cid-04-26">CID-04-26</a>, <a href="#cid-04-28">CID-04-28</a>, <a href="#cid-04-29">CID-04-29</a>, <a href="#cid-04-57">CID-04-57</a> y <a href="#cid-04-58">CID-04-58</a>.

---

### <a id="cid-04-04"></a>CID-04-04

**Qué hace:**
Incluye cabeceras del sistema y utilidades necesarias para temporización, vectores y texto.

**Cómo funciona:**
Aporta acceso a la API de Windows, al manejo de vectores, a algoritmos de ordenación y a cadenas anchas, que son la base del temporizador, el formateo de acordes y el registro interno del detector.

**Pseudocódigo:**

```text
incluir API de Windows
incluir vectores
incluir algoritmos
incluir cadenas
```

**Relaciones:**

* Da soporte general a todo <a href="#cid-04">CID-04</a>, especialmente a <a href="#cid-04-05">CID-04-05</a>, <a href="#cid-04-19">CID-04-19</a>, <a href="#cid-04-39">CID-04-39</a> y <a href="#cid-04-44">CID-04-44</a>.

---

### <a id="cid-04-05"></a>CID-04-05

**Qué hace:**
Envía mensajes de depuración del detector de acordes al visor de salida de Windows.

**Cómo funciona:**
Recibe una cadena `std::wstring`, añade un salto de línea y la manda al depurador mediante `OutputDebugStringW`. Sirve para registrar errores, arranques y acordes rechazados.

**Pseudocódigo:**

```text
añadir salto de línea al mensaje
enviar mensaje al depurador
```

**Relaciones:**

* Usado por <a href="#cid-04-38">CID-04-38</a>, <a href="#cid-04-39">CID-04-39</a>, <a href="#cid-04-48">CID-04-48</a>, <a href="#cid-04-50">CID-04-50</a>, <a href="#cid-04-51">CID-04-51</a>, <a href="#cid-04-68">CID-04-68</a> y <a href="#cid-04-69">CID-04-69</a>.

---

### <a id="cid-04-06"></a>CID-04-06

**Qué hace:**
Define el estado global de sincronización que protege el acceso concurrente al detector.

**Cómo funciona:**
Mantiene una sección crítica y una bandera que indica si esa sección ya fue inicializada. Toda la lógica sensible del detector usa esta sincronización para evitar estados inconsistentes entre el hook de teclado y el temporizador.

**Pseudocódigo:**

```text
crear sección crítica global
guardar bandera de inicialización
```

**Relaciones:**

* Usado por <a href="#cid-04-30">CID-04-30</a>, <a href="#cid-04-32">CID-04-32</a>, <a href="#cid-04-34">CID-04-34</a>, <a href="#cid-04-40">CID-04-40</a>, <a href="#cid-04-44">CID-04-44</a> y <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-07"></a>CID-04-07

**Qué hace:**
Mantiene el estado interno de teclas físicas presionadas y de teclas acumuladas dentro de la ventana del acorde.

**Cómo funciona:**
Usa dos buffers booleanos de 256 posiciones. `g_presionada` representa el estado físico actual de las teclas; `g_enVentana` representa las teclas candidatas acumuladas dentro de la ventana temporal del acorde.

**Pseudocódigo:**

```text
crear buffer de teclas físicamente presionadas
crear buffer de teclas acumuladas en la ventana
```

**Relaciones:**

* Usado por <a href="#cid-04-13">CID-04-13</a>, <a href="#cid-04-14">CID-04-14</a>, <a href="#cid-04-18">CID-04-18</a>, <a href="#cid-04-19">CID-04-19</a>, <a href="#cid-04-36">CID-04-36</a>, <a href="#cid-04-45">CID-04-45</a>, <a href="#cid-04-46">CID-04-46</a>, <a href="#cid-04-54">CID-04-54</a>, <a href="#cid-04-64">CID-04-64</a>, <a href="#cid-04-65">CID-04-65</a>, <a href="#cid-04-67">CID-04-67</a> y <a href="#cid-04-70">CID-04-70</a>.

---

### <a id="cid-04-08"></a>CID-04-08

**Qué hace:**
Guarda la duración configurada de la ventana temporal usada para capturar cada acorde.

**Cómo funciona:**
Mantiene en milisegundos el tiempo máximo durante el cual se acumulan teclas dentro de una misma ventana de acorde antes de cerrar y resolver la captura.

**Pseudocódigo:**

```text
guardar duración de ventana de acorde en milisegundos
```

**Relaciones:**

* Se establece en <a href="#cid-04-36">CID-04-36</a>.
* Se usa en <a href="#cid-04-39">CID-04-39</a> y <a href="#cid-04-67">CID-04-67</a>.

---

### <a id="cid-04-09"></a>CID-04-09

**Qué hace:**
Mantiene el estado de actividad de la ventana de acorde y del bloqueo hasta liberar todas las teclas.

**Cómo funciona:**
`g_ventana_activa` indica si el detector está acumulando teclas dentro de una ventana abierta. `g_esperando_liberacion` bloquea la apertura de una nueva ventana hasta que se hayan soltado todas las teclas del acorde anterior.

**Pseudocódigo:**

```text
guardar si la ventana del acorde está activa
guardar si el detector espera liberación completa
```

**Relaciones:**

* Usado por <a href="#cid-04-36">CID-04-36</a>, <a href="#cid-04-45">CID-04-45</a>, <a href="#cid-04-54">CID-04-54</a>, <a href="#cid-04-65">CID-04-65</a>, <a href="#cid-04-67">CID-04-67</a>, <a href="#cid-04-68">CID-04-68</a> y <a href="#cid-04-69">CID-04-69</a>.

---

### <a id="cid-04-10"></a>CID-04-10

**Qué hace:**
Define los recursos de temporización usados para disparar el cierre de la ventana de acorde.

**Cómo funciona:**
Mantiene una cola de temporizadores global y un temporizador concreto. Estos recursos permiten que la ventana del acorde se cierre automáticamente cuando transcurre el tiempo configurado.

**Pseudocódigo:**

```text
guardar cola global de temporizadores
guardar temporizador activo de la ventana
```

**Relaciones:**

* Usado por <a href="#cid-04-37">CID-04-37</a>, <a href="#cid-04-38">CID-04-38</a>, <a href="#cid-04-41">CID-04-41</a>, <a href="#cid-04-42">CID-04-42</a>, <a href="#cid-04-54">CID-04-54</a> y <a href="#cid-04-67">CID-04-67</a>.

---

### <a id="cid-04-11"></a>CID-04-11

**Qué hace:**
Guarda referencias globales a la bitácora activa y al diccionario conectado.

**Cómo funciona:**
Mantiene un puntero a la bitácora y un puntero constante al diccionario. El detector usa estas referencias para aplicar resultados reconocidos y para resolver acordes en el momento del cierre de la ventana.

**Pseudocódigo:**

```text
guardar referencia global a bitácora
guardar referencia global a diccionario
```

**Relaciones:**

* Usado por <a href="#cid-04-23">CID-04-23</a>, <a href="#cid-04-25">CID-04-25</a>, <a href="#cid-04-30">CID-04-30</a>, <a href="#cid-04-32">CID-04-32</a>, <a href="#cid-04-50">CID-04-50</a>, <a href="#cid-04-51">CID-04-51</a>, <a href="#cid-04-52">CID-04-52</a> y <a href="#cid-04-60">CID-04-60</a>.

---

### <a id="cid-04-12"></a>CID-04-12

**Qué hace:**
Mantiene el estado del doble toque del pedal principal para borrar el último asentado con bitácora vacía.

**Cómo funciona:**
Guarda el instante del último `up` del pedal principal y una ventana fija de doble toque de 250 ms. Esto permite detectar dos liberaciones consecutivas rápidas del pedal para ejecutar una acción especial de borrado.

**Pseudocódigo:**

```text
guardar instante del último pedal principal liberado
definir ventana temporal de doble toque
```

**Relaciones:**

* Usado por <a href="#cid-04-36">CID-04-36</a> y <a href="#cid-04-60">CID-04-60</a>.

---

### <a id="cid-04-13"></a>CID-04-13

**Qué hace:**
Comprueba si queda alguna tecla física pulsada dentro del estado interno actual del detector.

**Cómo funciona:**
Recorre el buffer `g_presionada` y devuelve verdadero en cuanto encuentra una tecla marcada como activa. Se usa para saber si ya es seguro salir del bloqueo de liberación o si hay que seguir esperando.

**Pseudocódigo:**

```text
recorrer buffer de teclas presionadas
si alguna sigue activa:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-07">CID-04-07</a>.
* Es usado por <a href="#cid-04-49">CID-04-49</a>, <a href="#cid-04-54">CID-04-54</a> y <a href="#cid-04-65">CID-04-65</a>.

---

### <a id="cid-04-14"></a>CID-04-14

**Qué hace:**
Limpia por completo la ventana temporal donde se acumulan teclas candidatas a formar un acorde.

**Cómo funciona:**
Recorre el buffer `g_enVentana` y marca todas sus posiciones como falsas. Esto vacía la captura temporal antes de abrir una nueva ventana o tras haber resuelto una anterior.

**Pseudocódigo:**

```text
recorrer buffer de ventana
marcar todas las teclas como fuera de la ventana
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-07">CID-04-07</a>.
* Es usado por <a href="#cid-04-46">CID-04-46</a> y <a href="#cid-04-67">CID-04-67</a>.

---

### <a id="cid-04-15"></a>CID-04-15

**Qué hace:**
Identifica si la tecla recibida corresponde al pedal principal físico de CID.

**Cómo funciona:**
Compara la virtual key con `VK_SPACE`. En la configuración actual del sistema, la barra espaciadora representa el pedal principal.

**Pseudocódigo:**

```text
si la virtual key es espacio:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usado por <a href="#cid-04-17">CID-04-17</a>, <a href="#cid-04-31">CID-04-31</a>, <a href="#cid-04-59">CID-04-59</a> y <a href="#cid-04-60">CID-04-60</a>.

---

### <a id="cid-04-16"></a>CID-04-16

**Qué hace:**
Identifica si un scan code corresponde a un pedal auxiliar calibrado.

**Cómo funciona:**
Consulta el nombre CID asociado al scan code y, si existe, comprueba si ese nombre pertenece a un pedal auxiliar según el mapa lógico CID.

**Pseudocódigo:**

```text
consultar nombre CID por scan code
si existe nombre y es pedal auxiliar:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usa <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/mapa_teclas_cid.h"><code>mapa_teclas_cid.h</code></a>.
* Es usado por <a href="#cid-04-17">CID-04-17</a>.

---

### <a id="cid-04-17"></a>CID-04-17

**Qué hace:**
Determina si una entrada física corresponde a cualquier pedal operativo del sistema CID.

**Cómo funciona:**
Combina la detección del pedal principal y del pedal auxiliar. Devuelve verdadero si la tecla evaluada pertenece a cualquiera de ambos grupos.

**Pseudocódigo:**

```text
devolver si es pedal principal o pedal auxiliar
```

**Relaciones:**

* Usa <a href="#cid-04-15">CID-04-15</a> y <a href="#cid-04-16">CID-04-16</a>.
* Es usado por <a href="#cid-04-59">CID-04-59</a>.

---

### <a id="cid-04-18"></a>CID-04-18

**Qué hace:**
Repesca el estado físico actual de las teclas CID calibradas para completar la ventana del acorde.

**Cómo funciona:**
Obtiene las asignaciones calibradas, recorre sus scan codes válidos y consulta el estado físico real de cada tecla. Si alguna sigue pulsada en el momento de cierre de la ventana, la marca dentro de `g_enVentana` para no perderla.

**Pseudocódigo:**

```text
obtener asignaciones calibradas
para cada asignación válida:
    consultar estado físico de la tecla
    si sigue pulsada:
        marcarla en la ventana
```

**Relaciones:**

* Usa <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a>.
* Usa el estado de <a href="#cid-04-07">CID-04-07</a>.
* Es llamado desde <a href="#cid-04-45">CID-04-45</a>.

---

### <a id="cid-04-19"></a>CID-04-19

**Qué hace:**
Construye la representación textual ordenada del acorde actual y devuelve sus teclas físicas válidas.

**Cómo funciona:**
Limpia el vector de salida, recoge las teclas presentes en la ventana, elimina pedales, ordena las teclas según el orden lógico CID y finalmente une sus nombres con `+` para producir la clave textual del acorde.

**Pseudocódigo:**

```text
vaciar salida de teclas
recoger teclas CID válidas de la ventana
ordenarlas según orden lógico CID
unir sus nombres con "+"
devolver acorde textual
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-20">CID-04-20</a>, <a href="#cid-04-21">CID-04-21</a> y <a href="#cid-04-22">CID-04-22</a>.
* Es llamado desde <a href="#cid-04-46">CID-04-46</a>.

---

### <a id="cid-04-20"></a>CID-04-20

**Qué hace:**
Recorre la ventana temporal y recoge solo teclas CID no pedales para formar el acorde normal.

**Cómo funciona:**
Itera sobre todos los scan codes posibles, consulta su nombre CID y descarta cualquier elemento que no exista o que sea un pedal. Solo las teclas realmente presentes en `g_enVentana` y no pedales pasan al vector del acorde.

**Pseudocódigo:**

```text
recorrer todos los scan codes
consultar nombre CID
descartar teclas no CID
descartar pedales
si la tecla está en la ventana:
    añadirla al acorde
```

**Relaciones:**

* Usa <a href="#cid-04-07">CID-04-07</a>.
* Usa helpers de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/mapa_teclas_cid.h"><code>mapa_teclas_cid.h</code></a>.
* Forma parte de <a href="#cid-04-19">CID-04-19</a>.

---

### <a id="cid-04-21"></a>CID-04-21

**Qué hace:**
Ordena las teclas del acorde según el orden lógico definido por el mapa CID.

**Cómo funciona:**
Aplica `std::sort` sobre el vector de teclas usando un comparador que consulta el nombre CID de cada tecla y su orden lógico. Esto garantiza una representación textual estable del acorde independientemente del orden físico de pulsación.

**Pseudocódigo:**

```text
ordenar teclas del acorde
comparar usando orden lógico CID por nombre
```

**Relaciones:**

* Usa utilidades de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/mapa_teclas_cid.h"><code>mapa_teclas_cid.h</code></a>.
* Forma parte de <a href="#cid-04-19">CID-04-19</a>.

---

### <a id="cid-04-22"></a>CID-04-22

**Qué hace:**
Une los nombres de las teclas ordenadas para producir la clave textual de búsqueda del acorde.

**Cómo funciona:**
Recorre las teclas ya ordenadas, obtiene el nombre CID de cada una y construye una cadena unida por `+`. Esa cadena es la clave exacta que luego se buscará en el diccionario.

**Pseudocódigo:**

```text
crear cadena vacía
para cada tecla ordenada:
    consultar nombre CID
    añadir separador si hace falta
    añadir nombre a la cadena
devolver cadena final
```

**Relaciones:**

* Usa utilidades de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a>.
* Forma parte de <a href="#cid-04-19">CID-04-19</a>.
* Su salida se usa en <a href="#cid-04-48">CID-04-48</a>, <a href="#cid-04-50">CID-04-50</a> y <a href="#cid-04-51">CID-04-51</a>.

---

### <a id="cid-04-23"></a>CID-04-23

**Qué hace:**
Refresca la superposición visual usando el estado actual de la bitácora conectada.

**Cómo funciona:**
Si existe bitácora activa, consulta su estado visual y se lo entrega a la superposición. No modifica el contenido, solo sincroniza la representación visual con el estado actual.

**Pseudocódigo:**

```text
si no hay bitácora:
    salir
obtener estado visual de la bitácora
enviarlo a la superposición
```

**Relaciones:**

* Usa la referencia de <a href="#cid-04-11">CID-04-11</a>.
* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Es usado por <a href="#cid-04-29">CID-04-29</a> y <a href="#cid-04-52">CID-04-52</a>.

---

### <a id="cid-04-24"></a>CID-04-24

**Qué hace:**
Notifica visualmente a la superposición que el acorde actual produjo un error.

**Cómo funciona:**
Invoca la función específica de error visual de la superposición. Se usa para dar retroalimentación inmediata cuando el acorde no es válido o no existe en el diccionario.

**Pseudocódigo:**

```text
notificar error de acorde a la superposición
```

**Relaciones:**

* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Es usado por <a href="#cid-04-48">CID-04-48</a> y <a href="#cid-04-51">CID-04-51</a>.

---

### <a id="cid-04-25"></a>CID-04-25

**Qué hace:**
Aplica el modificador D10 sobre la última pieza asentada cuando la bitácora lo permite.

**Cómo funciona:**
Comprueba si existe una última pieza asentada, intenta aplicar el modificador D10 sobre ella y, si lo consigue, actualiza bitácora, superposición y actividad CID. Si no puede aplicarse, informa visualmente de ello sin modificar el estado.

**Pseudocódigo:**

```text
si no hay pieza asentada:
    informar que no hay nada que modificar
intentar aplicar D10
si no tiene efecto:
    informar visualmente
si se aplica:
    anotar token visual
    refrescar superposición
    notificar actividad CID
    informar aplicación correcta
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-26">CID-04-26</a>, <a href="#cid-04-27">CID-04-27</a>, <a href="#cid-04-28">CID-04-28</a> y <a href="#cid-04-29">CID-04-29</a>.
* Es usado por <a href="#cid-04-49">CID-04-49</a>.

---

### <a id="cid-04-26"></a>CID-04-26

**Qué hace:**
Rechaza el modificador si no hay nada asentado todavía y muestra un estado visual neutro.

**Cómo funciona:**
Comprueba si la bitácora no existe o está vacía. En ese caso actualiza la superposición con un mensaje de ausencia de pieza y devuelve falso.

**Pseudocódigo:**

```text
si no hay bitácora o está vacía:
    mostrar que no hay nada que modificar
    devolver falso
```

**Relaciones:**

* Usa la referencia de <a href="#cid-04-11">CID-04-11</a>.
* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Forma parte de <a href="#cid-04-25">CID-04-25</a>.

---

### <a id="cid-04-27"></a>CID-04-27

**Qué hace:**
Intenta aplicar el modificador D10 sobre la última pieza de la bitácora.

**Cómo funciona:**
Crea un buffer de error y delega la operación en la bitácora. El resultado de esa llamada determina si el modificador tuvo efecto real o no.

**Pseudocódigo:**

```text
crear buffer de error
pedir a la bitácora aplicar D10
guardar si la operación tuvo éxito
```

**Relaciones:**

* Usa la bitácora referenciada en <a href="#cid-04-11">CID-04-11</a>.
* Forma parte de <a href="#cid-04-25">CID-04-25</a>.

---

### <a id="cid-04-28"></a>CID-04-28

**Qué hace:**
Informa visualmente cuando D10 no produce ningún efecto sobre la pieza actual.

**Cómo funciona:**
Si la operación anterior devuelve falso, el bloque actualiza el texto del último asentado con un mensaje de “sin efecto” y devuelve falso al llamador.

**Pseudocódigo:**

```text
si D10 no tuvo efecto:
    mostrar mensaje de sin efecto
    devolver falso
```

**Relaciones:**

* Usa la superposición de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/superposicion_cid.h"><code>superposicion_cid.h</code></a>.
* Forma parte de <a href="#cid-04-25">CID-04-25</a>.

---

### <a id="cid-04-29"></a>CID-04-29

**Qué hace:**
Registra el modificador aplicado, refresca la superposición y notifica actividad CID.

**Cómo funciona:**
Anota un token visual de modificación en la bitácora, sincroniza la superposición, notifica actividad CID al sistema y actualiza el mensaje del último asentado indicando aplicación correcta.

**Pseudocódigo:**

```text
anotar token visual de modificación
refrescar superposición
notificar actividad CID
mostrar mensaje de D10 aplicado
devolver verdadero
```

**Relaciones:**

* Usa la bitácora de <a href="#cid-04-11">CID-04-11</a>.
* Usa <a href="#cid-04-23">CID-04-23</a>.
* Llama a funcionalidad de asentado y superposición.
* Forma parte de <a href="#cid-04-25">CID-04-25</a>.

---

### <a id="cid-04-30"></a>CID-04-30

**Qué hace:**
Conecta la bitácora activa al detector y sincroniza la superposición con su estado visual actual.

**Cómo funciona:**
Comprueba primero si la sincronización del detector ya fue inicializada. Si lo fue, entra en sección crítica, guarda la nueva referencia de bitácora y sale. Después, fuera del lock, sincroniza la superposición con el estado visual de la bitácora si esta existe.

**Pseudocódigo:**

```text
si la sincronización no está lista:
    salir
entrar en sección crítica
guardar referencia a bitácora
salir de sección crítica
si existe bitácora:
    sincronizar superposición
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-31">CID-04-31</a>.
* Actualiza la referencia global de <a href="#cid-04-11">CID-04-11</a>.
* Es llamado desde <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-04-31"></a>CID-04-31

**Qué hace:**
Ignora la conexión de bitácora si la sincronización interna del detector aún no ha sido inicializada.

**Cómo funciona:**
Consulta la bandera `g_cs_iniciado`. Si la sección crítica aún no existe, el bloque aborta la operación para no trabajar sobre un estado de sincronización inválido.

**Pseudocódigo:**

```text
si la sección crítica no está iniciada:
    salir sin conectar
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-06">CID-04-06</a>.
* Forma parte de <a href="#cid-04-30">CID-04-30</a>.

---

### <a id="cid-04-32"></a>CID-04-32

**Qué hace:**
Conecta el diccionario activo que se usará para resolver acordes reconocidos.

**Cómo funciona:**
Comprueba primero que la sincronización del detector exista. Si existe, entra en sección crítica, actualiza la referencia global al diccionario y sale. No realiza validaciones adicionales.

**Pseudocódigo:**

```text
si la sincronización no está lista:
    salir
entrar en sección crítica
guardar referencia a diccionario
salir de sección crítica
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-33">CID-04-33</a>.
* Actualiza la referencia global de <a href="#cid-04-11">CID-04-11</a>.
* Es llamado desde <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-04-33"></a>CID-04-33

**Qué hace:**
Ignora la conexión de diccionario si la sincronización interna del detector aún no ha sido inicializada.

**Cómo funciona:**
Verifica la misma condición de seguridad que el bloque equivalente de bitácora: si la sección crítica no existe todavía, la conexión se descarta.

**Pseudocódigo:**

```text
si la sección crítica no está iniciada:
    salir sin conectar
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-06">CID-04-06</a>.
* Forma parte de <a href="#cid-04-32">CID-04-32</a>.

---

### <a id="cid-04-34"></a>CID-04-34

**Qué hace:**
Inicializa el detector de acordes, reinicia su estado interno y prepara la temporización base.

**Cómo funciona:**
Se asegura de que la sección crítica exista, entra en ella, configura la duración efectiva de la ventana, reinicia buffers y banderas, crea la cola de temporizadores si no existe, evalúa si la inicialización fue correcta y finalmente registra el resultado.

**Pseudocódigo:**

```text
inicializar sincronización si hace falta
entrar en sección crítica
configurar ventana temporal
reiniciar buffers y banderas
crear cola de temporizadores si no existe
salir de sección crítica
si falló:
    registrar error
    devolver falso
registrar arranque correcto
devolver verdadero
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-35">CID-04-35</a> a <a href="#cid-04-39">CID-04-39</a>.
* Es llamado desde <a href="#cid-01-33">CID-01-33</a>.

---

### <a id="cid-04-35"></a>CID-04-35

**Qué hace:**
Inicializa la sección crítica interna la primera vez que se arranca el detector.

**Cómo funciona:**
Comprueba la bandera `g_cs_iniciado` y, si todavía no se había creado la sección crítica, la inicializa y marca la bandera como activa.

**Pseudocódigo:**

```text
si la sección crítica no existe:
    inicializar sección crítica
    marcar sincronización como activa
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-06">CID-04-06</a>.
* Forma parte de <a href="#cid-04-34">CID-04-34</a>.

---

### <a id="cid-04-36"></a>CID-04-36

**Qué hace:**
Ajusta la duración efectiva de la ventana y reinicia buffers y banderas internas.

**Cómo funciona:**
Si el valor recibido es válido lo adopta; en caso contrario usa 60 ms. Después limpia `g_presionada`, `g_enVentana`, reinicia el estado de ventana, el bloqueo de liberación y el estado del doble toque del pedal principal.

**Pseudocódigo:**

```text
fijar duración efectiva de ventana
limpiar buffer de teclas presionadas
limpiar buffer de ventana
desactivar ventana
desactivar espera de liberación
reiniciar doble toque del pedal
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-07">CID-04-07</a>, <a href="#cid-04-08">CID-04-08</a>, <a href="#cid-04-09">CID-04-09</a> y <a href="#cid-04-12">CID-04-12</a>.
* Forma parte de <a href="#cid-04-34">CID-04-34</a>.

---

### <a id="cid-04-37"></a>CID-04-37

**Qué hace:**
Crea la cola de temporizadores del detector si todavía no existe.

**Cómo funciona:**
Comprueba si `g_timerQueue` está vacía y, si lo está, llama a `CreateTimerQueue`. Luego deja preparado el valor que permitirá decidir si la inicialización fue correcta.

**Pseudocódigo:**

```text
si no existe cola de temporizadores:
    crearla
comprobar si la cola quedó creada
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-10">CID-04-10</a>.
* Forma parte de <a href="#cid-04-34">CID-04-34</a>.

---

### <a id="cid-04-38"></a>CID-04-38

**Qué hace:**
Informa del fallo de inicialización si no pudo crearse la cola de temporizadores.

**Cómo funciona:**
Si la cola no quedó creada, registra un error en depuración y devuelve falso al llamador, impidiendo que el detector arranque en un estado incompleto.

**Pseudocódigo:**

```text
si no existe cola de temporizadores:
    escribir error
    devolver falso
```

**Relaciones:**

* Usa <a href="#cid-04-05">CID-04-05</a>.
* Forma parte de <a href="#cid-04-34">CID-04-34</a>.

---

### <a id="cid-04-39"></a>CID-04-39

**Qué hace:**
Registra el arranque correcto del detector y la ventana temporal configurada.

**Cómo funciona:**
Construye un mensaje con la duración efectiva de la ventana y lo envía al sistema de log, devolviendo después éxito al llamador.

**Pseudocódigo:**

```text
construir mensaje con ventana temporal
escribir log de arranque
devolver verdadero
```

**Relaciones:**

* Usa <a href="#cid-04-05">CID-04-05</a> y <a href="#cid-04-08">CID-04-08</a>.
* Forma parte de <a href="#cid-04-34">CID-04-34</a>.

---

### <a id="cid-04-40"></a>CID-04-40

**Qué hace:**
Detiene el detector liberando temporizadores, cola de temporización y sincronización interna.

**Cómo funciona:**
Elimina primero el temporizador activo si existe, después destruye la cola completa de temporizadores y por último libera la sección crítica si había sido inicializada.

**Pseudocódigo:**

```text
si existe temporizador:
    eliminarlo
si existe cola de temporizadores:
    eliminarla
si existe sincronización:
    destruirla
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-41">CID-04-41</a>, <a href="#cid-04-42">CID-04-42</a> y <a href="#cid-04-43">CID-04-43</a>.
* Es llamado desde <a href="#cid-01-11">CID-01-11</a> y <a href="#cid-01-42">CID-01-42</a>.

---

### <a id="cid-04-41"></a>CID-04-41

**Qué hace:**
Elimina el temporizador activo si todavía existe dentro de la cola del detector.

**Cómo funciona:**
Comprueba que tanto `g_timer` como `g_timerQueue` existan. Si existen, elimina el temporizador y limpia la referencia global.

**Pseudocódigo:**

```text
si existe temporizador activo y cola:
    eliminar temporizador
    limpiar referencia al temporizador
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-10">CID-04-10</a>.
* Forma parte de <a href="#cid-04-40">CID-04-40</a>.

---

### <a id="cid-04-42"></a>CID-04-42

**Qué hace:**
Elimina la cola de temporizadores completa cuando el detector se apaga.

**Cómo funciona:**
Si la cola existe, llama a `DeleteTimerQueueEx` y limpia la referencia global para dejar el detector completamente apagado.

**Pseudocódigo:**

```text
si existe cola de temporizadores:
    eliminar cola
    limpiar referencia global
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-10">CID-04-10</a>.
* Forma parte de <a href="#cid-04-40">CID-04-40</a>.

---

### <a id="cid-04-43"></a>CID-04-43

**Qué hace:**
Libera la sección crítica del detector si había sido inicializada previamente.

**Cómo funciona:**
Comprueba la bandera de sincronización y, si era verdadera, destruye la sección crítica y marca el detector como no inicializado a nivel de lock.

**Pseudocódigo:**

```text
si la sincronización estaba iniciada:
    destruir sección crítica
    marcar sincronización como apagada
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-06">CID-04-06</a>.
* Forma parte de <a href="#cid-04-40">CID-04-40</a>.

---

### <a id="cid-04-44"></a>CID-04-44

**Qué hace:**
Cierra la ventana temporal del acorde, resuelve su resultado y actualiza el estado del detector.

**Cómo funciona:**
Es el callback del temporizador. Entra en sección crítica, cierra la ventana, repesca teclas aún pulsadas, construye el acorde, limpia la ventana, procesa el resultado si hay teclas válidas, ajusta el bloqueo de liberación y marca el temporizador como consumido.

**Pseudocódigo:**

```text
entrar en sección crítica
cerrar ventana de acorde
repescar teclas aún pulsadas
construir acorde y limpiar ventana
si hay teclas válidas:
    procesar acorde
actualizar espera de liberación
marcar temporizador como consumido
salir de sección crítica
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-45">CID-04-45</a> a <a href="#cid-04-54">CID-04-54</a>.
* Es instalado desde <a href="#cid-04-67">CID-04-67</a>.

---

### <a id="cid-04-45"></a>CID-04-45

**Qué hace:**
Marca la ventana como cerrada y repesca las teclas físicas que sigan realmente pulsadas.

**Cómo funciona:**
Desactiva la bandera de ventana activa y llama al helper que recorre el estado físico actual de las teclas calibradas para completar la captura antes de resolver el acorde.

**Pseudocódigo:**

```text
marcar ventana como cerrada
repescar teclas aún presionadas físicamente
```

**Relaciones:**

* Usa <a href="#cid-04-09">CID-04-09</a> y <a href="#cid-04-18">CID-04-18</a>.
* Forma parte de <a href="#cid-04-44">CID-04-44</a>.

---

### <a id="cid-04-46"></a>CID-04-46

**Qué hace:**
Construye el acorde desde la ventana actual y limpia el buffer temporal de captura.

**Cómo funciona:**
Declara el vector de teclas, obtiene la cadena textual del acorde a partir de la ventana y luego limpia `g_enVentana` para dejar el detector preparado para futuras capturas.

**Pseudocódigo:**

```text
crear contenedor de teclas
formatear acorde desde la ventana
limpiar ventana temporal
```

**Relaciones:**

* Usa <a href="#cid-04-19">CID-04-19</a> y <a href="#cid-04-14">CID-04-14</a>.
* Forma parte de <a href="#cid-04-44">CID-04-44</a>.

---

### <a id="cid-04-47"></a>CID-04-47

**Qué hace:**
Procesa el acorde solo si la ventana llegó a contener teclas válidas.

**Cómo funciona:**
Comprueba si el vector `teclas` está vacío. Solo si contiene una o más teclas entra en las ramas de validación por tamaño, tratamiento especial de D10, comprobación de diccionario y reconocimiento normal.

**Pseudocódigo:**

```text
si el acorde tiene teclas válidas:
    procesar sus ramas de resolución
```

**Relaciones:**

* Forma parte de <a href="#cid-04-44">CID-04-44</a>.
* Contiene lógicamente <a href="#cid-04-48">CID-04-48</a> a <a href="#cid-04-53">CID-04-53</a>.

---

### <a id="cid-04-48"></a>CID-04-48

**Qué hace:**
Rechaza acordes de más de tres teclas y muestra un error visual al usuario.

**Cómo funciona:**
Si el acorde supera tres teclas, registra un mensaje de error, actualiza el texto de la superposición y dispara la notificación visual de error. No intenta resolver ese acorde en el diccionario.

**Pseudocódigo:**

```text
si el acorde tiene más de tres teclas:
    escribir log de rechazo
    mostrar mensaje visual de acorde demasiado grande
    notificar error visual
```

**Relaciones:**

* Usa <a href="#cid-04-05">CID-04-05</a> y <a href="#cid-04-24">CID-04-24</a>.
* Forma parte de <a href="#cid-04-47">CID-04-47</a>.

---

### <a id="cid-04-49"></a>CID-04-49

**Qué hace:**
Trata una D10 solitaria como modificador sobre la última pieza asentada.

**Cómo funciona:**
Si el acorde tiene exactamente una tecla, obtiene su nombre CID y comprueba si es la marcadora de tilde. Si lo es, aplica el modificador D10, actualiza el bloqueo de liberación, consume el temporizador y sale de forma temprana del callback.

**Pseudocódigo:**

```text
si el acorde tiene una sola tecla:
    consultar nombre CID
    si es D10:
        aplicar modificador D10
        actualizar espera de liberación
        consumir temporizador
        salir del callback
```

**Relaciones:**

* Usa <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/mapa_teclas_cid.h"><code>mapa_teclas_cid.h</code></a>.
* Usa <a href="#cid-04-25">CID-04-25</a> y <a href="#cid-04-13">CID-04-13</a>.
* Forma parte de <a href="#cid-04-47">CID-04-47</a>.

---

### <a id="cid-04-50"></a>CID-04-50

**Qué hace:**
Informa error si el acorde llegó a resolverse sin un diccionario conectado.

**Cómo funciona:**
Comprueba si la referencia global al diccionario está vacía. Si lo está, registra un error y actualiza la superposición con un mensaje indicando que el diccionario no está conectado.

**Pseudocódigo:**

```text
si no existe diccionario conectado:
    escribir error
    mostrar mensaje visual de diccionario no conectado
```

**Relaciones:**

* Usa la referencia de <a href="#cid-04-11">CID-04-11</a>.
* Usa <a href="#cid-04-05">CID-04-05</a>.
* Forma parte de <a href="#cid-04-47">CID-04-47</a>.

---

### <a id="cid-04-51"></a>CID-04-51

**Qué hace:**
Busca el acorde en el diccionario y rechaza visualmente los no reconocidos.

**Cómo funciona:**
Declara una entrada de diccionario y consulta la clave textual del acorde. Si la búsqueda falla, registra el acorde desconocido y dispara la notificación visual de error. Si la búsqueda tiene éxito, deja preparada la entrada para la aplicación normal.

**Pseudocódigo:**

```text
crear contenedor de entrada de diccionario
buscar acorde textual
si no existe:
    escribir log de acorde desconocido
    notificar error visual
si existe:
    continuar con aplicación del resultado
```

**Relaciones:**

* Usa la referencia al diccionario de <a href="#cid-04-11">CID-04-11</a>.
* Usa <a href="#cid-04-05">CID-04-05</a> y <a href="#cid-04-24">CID-04-24</a>.
* Precede a <a href="#cid-04-52">CID-04-52</a>.
* Forma parte de <a href="#cid-04-47">CID-04-47</a>.

---

### <a id="cid-04-52"></a>CID-04-52

**Qué hace:**
Anota la pieza reconocida en la bitácora y refresca la superposición visual.

**Cómo funciona:**
Si existe bitácora conectada, añade la pieza reconocida, registra su token visual y sincroniza la superposición con el nuevo estado. Este bloque solo se ejecuta cuando el acorde fue reconocido correctamente por el diccionario.

**Pseudocódigo:**

```text
si existe bitácora:
    anotar resultado crudo
    anotar token visual de pieza
    refrescar superposición
```

**Relaciones:**

* Usa la referencia de <a href="#cid-04-11">CID-04-11</a>.
* Usa <a href="#cid-04-23">CID-04-23</a>.
* Forma parte de <a href="#cid-04-47">CID-04-47</a>.

---

### <a id="cid-04-53"></a>CID-04-53

**Qué hace:**
Notifica actividad CID tras reconocer y aplicar correctamente un acorde válido.

**Cómo funciona:**
Llama a la notificación de actividad CID una vez que el acorde ya fue reconocido y, en su caso, aplicado sobre la bitácora. Sirve para mantener sincronizado el resto del flujo de asentado o actividad reciente.

**Pseudocódigo:**

```text
notificar actividad CID
```

**Relaciones:**

* Forma parte de <a href="#cid-04-47">CID-04-47</a>.
* Se apoya en el éxito de <a href="#cid-04-51">CID-04-51</a> y <a href="#cid-04-52">CID-04-52</a>.

---

### <a id="cid-04-54"></a>CID-04-54

**Qué hace:**
Activa el bloqueo hasta liberar teclas y marca el temporizador como ya consumido.

**Cómo funciona:**
Calcula si aún quedan teclas físicas pulsadas, usa ese resultado para fijar `g_esperando_liberacion` y limpia la referencia al temporizador activo. Con esto impide abrir una nueva ventana de acorde demasiado pronto.

**Pseudocódigo:**

```text
calcular si aún hay teclas presionadas
actualizar espera de liberación
limpiar referencia al temporizador
```

**Relaciones:**

* Usa <a href="#cid-04-13">CID-04-13</a>, <a href="#cid-04-09">CID-04-09</a> y <a href="#cid-04-10">CID-04-10</a>.
* Forma parte de <a href="#cid-04-44">CID-04-44</a>.

---

### <a id="cid-04-55"></a>CID-04-55

**Qué hace:**
Recibe eventos filtrados del módulo de teclado y alimenta la lógica de captura de acordes.

**Cómo funciona:**
Es el punto de entrada del detector desde el módulo de teclado. Valida el evento, ignora inyección propia, despierta el panel contextual, trata pedales con ruta especial, resuelve el nombre CID de teclas calibradas y, para teclas normales, gestiona la apertura y acumulación dentro de la ventana temporal del acorde.

**Pseudocódigo:**

```text
validar evento recibido
ignorar inyección propia
notificar actividad escribible
si la tecla es un pedal:
    procesar ruta de pedal
si no es pedal:
    resolver nombre CID
    descartar no calibradas
    actualizar estado físico
    gestionar bloqueo de liberación
    abrir o ampliar ventana de acorde
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-56">CID-04-56</a> a <a href="#cid-04-70">CID-04-70</a>.
* Es registrado como callback desde <a href="#cid-01-34">CID-01-34</a> a través de <a href="#cid-02-45">CID-02-45</a> y llamado desde <a href="#cid-02-33">CID-02-33</a>.

---

### <a id="cid-04-56"></a>CID-04-56

**Qué hace:**
Descarta eventos si el detector aún no está listo o si el scan code no es utilizable.

**Cómo funciona:**
Primero comprueba si la sincronización interna sigue sin inicializarse. Después valida que el scan code esté en rango, salvo para la barra espaciadora, que se permite como pedal principal aunque no dependa del scan code.

**Pseudocódigo:**

```text
si el detector no está iniciado:
    salir
si el scan code no es válido y no es espacio:
    salir
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-06">CID-04-06</a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-57"></a>CID-04-57

**Qué hace:**
Ignora cualquier evento generado por la propia inyección de texto del sistema CID.

**Cómo funciona:**
Consulta `InyeccionActiva()` y, si la respuesta es positiva, sale inmediatamente sin dejar que el detector procese esos eventos como si fueran pulsaciones físicas reales.

**Pseudocódigo:**

```text
si la inyección de texto está activa:
    salir
```

**Relaciones:**

* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/inyeccion_texto.h"><code>inyeccion_texto.h</code></a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-58"></a>CID-04-58

**Qué hace:**
Notifica actividad escribible al panel contextual al recibir una nueva pulsación física.

**Cómo funciona:**
Cuando el evento recibido es una pulsación, informa al panel contextual de que existe actividad escribible. Esta notificación ocurre antes de decidir si la tecla es pedal o tecla normal.

**Pseudocódigo:**

```text
si el evento es pulsación:
    notificar actividad escribible al panel
```

**Relaciones:**

* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/panel_contexto_texto.h"><code>panel_contexto_texto.h</code></a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-59"></a>CID-04-59

**Qué hace:**
Procesa los pedales CID con tratamiento especial para espacio y doble toque de borrado.

**Cómo funciona:**
Si la entrada física corresponde a cualquier pedal, el bloque deriva la lógica hacia la ruta de pedales. En el caso del pedal principal, además habilita el tratamiento específico de doble toque para borrado cuando la bitácora está vacía.

**Pseudocódigo:**

```text
si la tecla es un pedal CID:
    si es el pedal principal:
        procesar lógica especial de doble toque
    reenviar evento al gestor de pedal
    terminar
```

**Relaciones:**

* Usa <a href="#cid-04-17">CID-04-17</a> y <a href="#cid-04-15">CID-04-15</a>.
* Contiene internamente <a href="#cid-04-60">CID-04-60</a> y <a href="#cid-04-61">CID-04-61</a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-60"></a>CID-04-60

**Qué hace:**
Gestiona el doble toque del pedal principal para borrar el último asentado con bitácora vacía.

**Cómo funciona:**
Cuando se libera el pedal principal, obtiene el instante actual y, si la bitácora existe y está vacía, compara ese instante con el último `up` registrado. Si ambos eventos están dentro de la ventana permitida, notifica el evento de pedal al gestor, borra el último asentado y consume la secuencia especial.

**Pseudocódigo:**

```text
si el evento es liberación del pedal principal:
    leer tiempo actual
    si la bitácora está vacía:
        si hubo liberación previa reciente:
            reenviar evento de pedal
            borrar último asentado
            reiniciar doble toque
            salir
    guardar instante actual como último up
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-11">CID-04-11</a> y <a href="#cid-04-12">CID-04-12</a>.
* Llama a funcionalidad del gestor/asentado.
* Forma parte de <a href="#cid-04-59">CID-04-59</a>.

---

### <a id="cid-04-61"></a>CID-04-61

**Qué hace:**
Reenvía la pulsación o liberación del pedal al gestor correspondiente y termina la ruta.

**Cómo funciona:**
Invoca el gestor del pedal principal con el estado de pulsación recibido y sale inmediatamente de la función, evitando que el evento continúe por la ruta normal de teclas de acorde.

**Pseudocódigo:**

```text
reenviar estado del pedal al gestor correspondiente
salir de la función
```

**Relaciones:**

* Llama a funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/gestor_asentado.h"><code>gestor_asentado.h</code></a>.
* Forma parte de <a href="#cid-04-59">CID-04-59</a>.

---

### <a id="cid-04-62"></a>CID-04-62

**Qué hace:**
Resuelve el nombre CID del scan code recibido y descarta teclas no calibradas.

**Cómo funciona:**
Consulta el nombre CID asociado al scan code. Si no existe nombre, la tecla no pertenece al conjunto calibrado y se descarta.

**Pseudocódigo:**

```text
consultar nombre CID por scan code
si no existe nombre:
    salir
```

**Relaciones:**

* Usa funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/calibracion_teclado.h"><code>calibracion_teclado.h</code></a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.
* Precede a <a href="#cid-04-63">CID-04-63</a>.

---

### <a id="cid-04-63"></a>CID-04-63

**Qué hace:**
Excluye del acorde normal cualquier tecla calibrada que realmente sea un pedal.

**Cómo funciona:**
Aunque la tecla tenga nombre CID, este bloque comprueba si el nombre corresponde a un pedal principal o auxiliar. Si es así, la descarta para que no forme parte del acorde textual normal.

**Pseudocódigo:**

```text
si la tecla calibrada es un pedal:
    salir
```

**Relaciones:**

* Usa funcionalidad de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/mapa_teclas_cid.h"><code>mapa_teclas_cid.h</code></a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-64"></a>CID-04-64

**Qué hace:**
Actualiza el estado físico de la tecla recibida dentro del detector.

**Cómo funciona:**
Una vez dentro de la sección crítica, marca en `g_presionada` si la tecla asociada al scan code está actualmente pulsada o liberada.

**Pseudocódigo:**

```text
guardar en buffer si la tecla está presionada o no
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-07">CID-04-07</a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-65"></a>CID-04-65

**Qué hace:**
Mantiene el bloqueo hasta que todas las teclas hayan sido liberadas tras el acorde anterior.

**Cómo funciona:**
Si el detector está en modo de espera de liberación, comprueba si ya no queda ninguna tecla pulsada. Si todavía quedan teclas, conserva el bloqueo; en cualquier caso, sale sin abrir ni ampliar ninguna ventana nueva.

**Pseudocódigo:**

```text
si el detector espera liberación:
    si ya no hay teclas presionadas:
        quitar bloqueo
    salir sin procesar más
```

**Relaciones:**

* Usa <a href="#cid-04-09">CID-04-09</a> y <a href="#cid-04-13">CID-04-13</a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-66"></a>CID-04-66

**Qué hace:**
En una nueva pulsación abre la ventana de acorde o añade la tecla a la ya existente.

**Cómo funciona:**
Solo actúa en eventos de pulsación. Si no había ventana abierta, inicia el proceso de apertura y temporización. Si la ventana ya estaba activa, simplemente añade la nueva tecla al buffer temporal.

**Pseudocódigo:**

```text
si el evento es pulsación:
    si no hay ventana activa:
        abrir nueva ventana
    si ya hay ventana activa:
        añadir tecla a la ventana
```

**Relaciones:**

* Contiene internamente <a href="#cid-04-67">CID-04-67</a> a <a href="#cid-04-70">CID-04-70</a>.
* Forma parte de <a href="#cid-04-55">CID-04-55</a>.

---

### <a id="cid-04-67"></a>CID-04-67

**Qué hace:**
Abre una nueva ventana de acorde con temporizador si todavía no había una activa.

**Cómo funciona:**
Activa la bandera de ventana, limpia el buffer temporal, marca la tecla actual dentro de la ventana y, si existe cola de temporizadores, intenta crear un temporizador que disparará el cierre tras `g_ventana_ms`.

**Pseudocódigo:**

```text
activar ventana de acorde
limpiar ventana temporal
añadir tecla actual a la ventana
si existe cola de temporizadores:
    crear temporizador de cierre
```

**Relaciones:**

* Usa <a href="#cid-04-09">CID-04-09</a>, <a href="#cid-04-14">CID-04-14</a>, <a href="#cid-04-10">CID-04-10</a> y <a href="#cid-04-08">CID-04-08</a>.
* Instala <a href="#cid-04-44">CID-04-44</a> como callback del temporizador.
* Forma parte de <a href="#cid-04-66">CID-04-66</a>.

---

### <a id="cid-04-68"></a>CID-04-68

**Qué hace:**
Revierte la apertura de ventana si no pudo crearse el temporizador del acorde.

**Cómo funciona:**
Si `CreateTimerQueueTimer` falla, desactiva la ventana recién abierta, limpia la referencia al temporizador y registra el error en depuración.

**Pseudocódigo:**

```text
si falla la creación del temporizador:
    desactivar ventana
    limpiar referencia al temporizador
    escribir error
```

**Relaciones:**

* Usa <a href="#cid-04-05">CID-04-05</a>, <a href="#cid-04-09">CID-04-09</a> y <a href="#cid-04-10">CID-04-10</a>.
* Forma parte de <a href="#cid-04-67">CID-04-67</a>.

---

### <a id="cid-04-69"></a>CID-04-69

**Qué hace:**
Revierte la apertura de ventana si la cola de temporizadores no existe.

**Cómo funciona:**
Si el detector intenta abrir una ventana pero no tiene cola de temporizadores disponible, cancela la apertura y registra el fallo como error interno.

**Pseudocódigo:**

```text
si no existe cola de temporizadores:
    desactivar ventana
    escribir error
```

**Relaciones:**

* Usa <a href="#cid-04-05">CID-04-05</a> y <a href="#cid-04-09">CID-04-09</a>.
* Forma parte de <a href="#cid-04-67">CID-04-67</a>.

---

### <a id="cid-04-70"></a>CID-04-70

**Qué hace:**
Añade la tecla recién pulsada a la ventana de acorde ya abierta.

**Cómo funciona:**
Si la ventana ya estaba activa, marca el scan code actual dentro del buffer temporal `g_enVentana`, ampliando así el conjunto de teclas que formarán el acorde final.

**Pseudocódigo:**

```text
marcar tecla actual dentro de la ventana activa
```

**Relaciones:**

* Usa el estado de <a href="#cid-04-07">CID-04-07</a>.
* Forma parte de <a href="#cid-04-66">CID-04-66</a>.


## CID-05

La referencia <a href="#cid-05">CID-05</a> corresponde al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.h"><code>detector_acorde.h</code></a>. Este archivo define la interfaz pública del detector de acordes CID. Su responsabilidad es exponer al resto del proyecto las funciones necesarias para arrancar y detener el detector, conectar la bitácora y el diccionario activos, y recibir los eventos de teclado ya filtrados por el módulo de captura.

Dentro de <a href="#cid-05">CID-05</a> no hay lógica de ejecución directa. Su función es fijar el contrato público que implementa <a href="#cid-04">CID-04</a>, separando la interfaz del comportamiento interno. En términos prácticos, <a href="#cid-05">CID-05</a> es la puerta de entrada formal al detector de acordes desde el resto del motor.

### Índice interno de bloques

* <a href="#cid-05-01">CID-05-01</a>
* <a href="#cid-05-02">CID-05-02</a>
* <a href="#cid-05-03">CID-05-03</a>
* <a href="#cid-05-04">CID-05-04</a>
* <a href="#cid-05-05">CID-05-05</a>
* <a href="#cid-05-06">CID-05-06</a>

---

### <a id="cid-05-01"></a>CID-05-01

**Qué hace:**  
Evita inclusiones múltiples de la interfaz pública del detector de acordes CID.

**Cómo funciona:**  
Usa `#pragma once` para indicar al compilador que esta cabecera solo debe procesarse una vez por unidad de traducción. Esto previene redefiniciones cuando el archivo es incluido desde varios puntos del proyecto.

**Pseudocódigo:**  
```text
marcar esta cabecera para inclusión única
````

**Relaciones:**

* Protege toda la interfaz declarada en <a href="#cid-05">CID-05</a>.
* Afecta indirectamente a <a href="#cid-05-03">CID-05-03</a>, <a href="#cid-05-04">CID-05-04</a>, <a href="#cid-05-05">CID-05-05</a> y <a href="#cid-05-06">CID-05-06</a>.

---

### <a id="cid-05-02"></a>CID-05-02

**Qué hace:**
Incluye los tipos base de Windows usados por la interfaz del detector.

**Cómo funciona:**
Importa `windows.h`, que aporta definiciones como `DWORD`, necesarias para declarar correctamente la recepción de eventos de teclado y otras firmas públicas del detector.

**Pseudocódigo:**

```text
incluir tipos base de Windows
```

**Relaciones:**

* Da soporte a <a href="#cid-05-06">CID-05-06</a>.
* Se apoya en <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/detector_acorde.h"><code>detector_acorde.h</code></a> como cabecera base del módulo.

---

### <a id="cid-05-03"></a>CID-05-03

**Qué hace:**
Declara en adelantado los tipos conectables de bitácora y diccionario usados por el detector.

**Cómo funciona:**
Usa declaraciones adelantadas de `BitacoraCID` y `DiccionarioCID` para poder declarar punteros a estos tipos sin incluir todavía sus cabeceras completas. Esto reduce dependencias y evita acoplamientos innecesarios en la interfaz pública.

**Pseudocódigo:**

```text
declarar clase BitacoraCID
declarar clase DiccionarioCID
```

**Relaciones:**

* Da soporte a <a href="#cid-05-05">CID-05-05</a>.
* Se implementa realmente junto al uso de esos tipos en <a href="#cid-04-11">CID-04-11</a>, <a href="#cid-04-30">CID-04-30</a> y <a href="#cid-04-32">CID-04-32</a>.

---

### <a id="cid-05-04"></a>CID-05-04

**Qué hace:**
Declara el arranque y la detención del detector de acordes basado en ventana temporal.

**Cómo funciona:**
Expone dos funciones públicas: una para iniciar el detector con una duración de ventana determinada y otra para apagarlo y liberar sus recursos. Esto permite que el resto del sistema controle el ciclo de vida del detector sin depender de su implementación interna.

**Pseudocódigo:**

```text
declarar función para iniciar detector con ventana temporal
declarar función para detener detector
```

**Relaciones:**

* Se implementa en <a href="#cid-04-34">CID-04-34</a> y <a href="#cid-04-40">CID-04-40</a>.
* Es usado desde <a href="#cid-01-11">CID-01-11</a>, <a href="#cid-01-33">CID-01-33</a> y <a href="#cid-01-42">CID-01-42</a>.

---

### <a id="cid-05-05"></a>CID-05-05

**Qué hace:**
Declara la conexión de bitácora y diccionario al flujo interno del detector.

**Cómo funciona:**
Expone dos funciones públicas para entregar al detector una referencia a la bitácora activa y otra al diccionario conectado. A partir de esa conexión, el detector podrá resolver acordes y aplicar sus resultados sobre el estado del sistema.

**Pseudocódigo:**

```text
declarar función para conectar bitácora
declarar función para conectar diccionario
```

**Relaciones:**

* Usa los tipos adelantados en <a href="#cid-05-03">CID-05-03</a>.
* Se implementa en <a href="#cid-04-30">CID-04-30</a> y <a href="#cid-04-32">CID-04-32</a>.
* Es usado desde <a href="#cid-01-34">CID-01-34</a>.

---

### <a id="cid-05-06"></a>CID-05-06

**Qué hace:**
Declara la recepción de eventos de teclado ya filtrados desde el módulo `teclado_cid`.

**Cómo funciona:**
Expone la función pública que recibe virtual key, scan code y estado de pulsación desde el módulo de teclado. Esa función actúa como punto de entrada del detector para empezar a construir la lógica de acordes a partir de eventos físicos ya filtrados.

**Pseudocódigo:**

```text
declarar función para recibir evento de teclado filtrado
```

**Relaciones:**

* Usa los tipos base de <a href="#cid-05-02">CID-05-02</a>.
* Se implementa en <a href="#cid-04-55">CID-04-55</a>.
* Se conecta al flujo del teclado a través de <a href="#cid-03-05">CID-03-05</a>, <a href="#cid-02-45">CID-02-45</a> y <a href="#cid-02-33">CID-02-33</a>.


## CID-06

La referencia <a href="#cid-06">CID-06</a> corresponde al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.cpp"><code>bitacora_cid.cpp</code></a>. Este archivo implementa la bitácora lógica y visual del sistema CID. Su responsabilidad principal es almacenar las piezas pendientes, registrar sus operaciones asociadas, mantener la representación visual de la línea actual y de las líneas ya asentadas, y ofrecer operaciones de modificación, borrado, reapertura y consulta segura del estado.

Dentro de <a href="#cid-06">CID-06</a> también se concentra la lógica de tildado, la aplicación del modificador D10 sobre la última entrada, la gestión de snapshots para deshacer y reapertura, y la sincronización interna mediante sección crítica. En términos prácticos, <a href="#cid-06">CID-06</a> es la memoria viva del texto en construcción dentro de CID, tanto en su plano lógico como en su plano visual.

### Índice interno de bloques

* <a href="#cid-06-01">CID-06-01</a>
* <a href="#cid-06-02">CID-06-02</a>
* <a href="#cid-06-03">CID-06-03</a>
* <a href="#cid-06-04">CID-06-04</a>
* <a href="#cid-06-05">CID-06-05</a>
* <a href="#cid-06-06">CID-06-06</a>
* <a href="#cid-06-07">CID-06-07</a>
* <a href="#cid-06-08">CID-06-08</a>
* <a href="#cid-06-09">CID-06-09</a>
* <a href="#cid-06-10">CID-06-10</a>
* <a href="#cid-06-11">CID-06-11</a>
* <a href="#cid-06-12">CID-06-12</a>
* <a href="#cid-06-13">CID-06-13</a>
* <a href="#cid-06-14">CID-06-14</a>
* <a href="#cid-06-15">CID-06-15</a>
* <a href="#cid-06-16">CID-06-16</a>
* <a href="#cid-06-17">CID-06-17</a>
* <a href="#cid-06-18">CID-06-18</a>
* <a href="#cid-06-19">CID-06-19</a>
* <a href="#cid-06-20">CID-06-20</a>
* <a href="#cid-06-21">CID-06-21</a>
* <a href="#cid-06-22">CID-06-22</a>
* <a href="#cid-06-23">CID-06-23</a>
* <a href="#cid-06-24">CID-06-24</a>
* <a href="#cid-06-25">CID-06-25</a>
* <a href="#cid-06-26">CID-06-26</a>
* <a href="#cid-06-27">CID-06-27</a>
* <a href="#cid-06-28">CID-06-28</a>
* <a href="#cid-06-29">CID-06-29</a>
* <a href="#cid-06-30">CID-06-30</a>
* <a href="#cid-06-31">CID-06-31</a>
* <a href="#cid-06-32">CID-06-32</a>
* <a href="#cid-06-33">CID-06-33</a>
* <a href="#cid-06-34">CID-06-34</a>
* <a href="#cid-06-35">CID-06-35</a>
* <a href="#cid-06-36">CID-06-36</a>
* <a href="#cid-06-37">CID-06-37</a>
* <a href="#cid-06-38">CID-06-38</a>
* <a href="#cid-06-39">CID-06-39</a>
* <a href="#cid-06-40">CID-06-40</a>
* <a href="#cid-06-41">CID-06-41</a>
* <a href="#cid-06-42">CID-06-42</a>
* <a href="#cid-06-43">CID-06-43</a>
* <a href="#cid-06-44">CID-06-44</a>
* <a href="#cid-06-45">CID-06-45</a>
* <a href="#cid-06-46">CID-06-46</a>
* <a href="#cid-06-47">CID-06-47</a>
* <a href="#cid-06-48">CID-06-48</a>
* <a href="#cid-06-49">CID-06-49</a>
* <a href="#cid-06-50">CID-06-50</a>
* <a href="#cid-06-51">CID-06-51</a>
* <a href="#cid-06-52">CID-06-52</a>
* <a href="#cid-06-53">CID-06-53</a>
* <a href="#cid-06-54">CID-06-54</a>
* <a href="#cid-06-55">CID-06-55</a>
* <a href="#cid-06-56">CID-06-56</a>

---

### <a id="cid-06-01"></a>CID-06-01

**Qué hace:**  
Incluye la implementación de la bitácora lógica y visual del sistema CID.

**Cómo funciona:**  
Importa la cabecera pública del módulo para que la implementación de este archivo coincida con la interfaz y los tipos expuestos al resto del sistema.

**Pseudocódigo:**  
```text
incluir interfaz pública de la bitácora CID
````

**Relaciones:**

* Prepara toda la implementación de <a href="#cid-06">CID-06</a>.
* Se corresponde con <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.h"><code>bitacora_cid.h</code></a>.

---

### <a id="cid-06-02"></a>CID-06-02

**Qué hace:**
Incluye utilidades de clasificación de caracteres para vocales y tildes.

**Cómo funciona:**
Importa funciones de `<cwctype>` como `towlower` y `towupper`, necesarias para detectar vocales y aplicar tildes respetando mayúsculas y minúsculas.

**Pseudocódigo:**

```text
incluir utilidades de clasificación y transformación de caracteres anchos
```

**Relaciones:**

* Da soporte a <a href="#cid-06-05">CID-06-05</a> y <a href="#cid-06-06">CID-06-06</a>.

---

### <a id="cid-06-03"></a>CID-06-03

**Qué hace:**
Inicializa la bitácora creando su sección crítica para acceso concurrente seguro.

**Cómo funciona:**
El constructor crea la sección crítica interna y marca la bandera de sincronización como iniciada. A partir de ese momento, el resto de métodos puede usar `EnterCriticalSection` y `LeaveCriticalSection` de forma segura.

**Pseudocódigo:**

```text
inicializar sección crítica interna
marcar sincronización como iniciada
```

**Relaciones:**

* Prepara la sincronización usada por casi todos los métodos de <a href="#cid-06">CID-06</a>.
* Se complementa con <a href="#cid-06-04">CID-06-04</a>.

---

### <a id="cid-06-04"></a>CID-06-04

**Qué hace:**
Destruye la bitácora liberando su sección crítica si fue iniciada correctamente.

**Cómo funciona:**
El destructor comprueba si la sección crítica llegó a inicializarse. Si fue así, la libera y deja la bandera interna como apagada.

**Pseudocódigo:**

```text
si la sincronización estaba iniciada:
    destruir sección crítica
    marcar sincronización como apagada
```

**Relaciones:**

* Complementa a <a href="#cid-06-03">CID-06-03</a>.
* Cierra la sincronización general de <a href="#cid-06">CID-06</a>.

---

### <a id="cid-06-05"></a>CID-06-05

**Qué hace:**
Comprueba si un carácter es una vocal latina sin importar mayúsculas o minúsculas.

**Cómo funciona:**
Convierte el carácter a minúscula y lo compara con las cinco vocales latinas básicas. Devuelve verdadero solo si coincide con una de ellas.

**Pseudocódigo:**

```text
convertir carácter a minúscula
si es a, e, i, o o u:
    devolver verdadero
devolver falso
```

**Relaciones:**

* Usa utilidades de <a href="#cid-06-02">CID-06-02</a>.
* Es usado por <a href="#cid-06-07">CID-06-07</a>.

---

### <a id="cid-06-06"></a>CID-06-06

**Qué hace:**
Devuelve la versión acentuada de una vocal respetando la capitalización original.

**Cómo funciona:**
Detecta si el carácter original estaba en mayúscula, normaliza la base a minúscula, sustituye la vocal por su versión acentuada y, si era necesario, vuelve a elevar el resultado a mayúscula.

**Pseudocódigo:**

```text
detectar si la vocal original es mayúscula
convertir base a minúscula
sustituir por versión acentuada
si era mayúscula:
    convertir resultado a mayúscula
devolver resultado
```

**Relaciones:**

* Usa utilidades de <a href="#cid-06-02">CID-06-02</a>.
* Es usado por <a href="#cid-06-07">CID-06-07</a>.

---

### <a id="cid-06-07"></a>CID-06-07

**Qué hace:**
Aplica una tilde a la vocal indicada por número ordinal dentro de una cadena.

**Cómo funciona:**
Rechaza primero números tildales no válidos. Después recorre la cadena contando vocales hasta llegar a la posición indicada. Cuando la encuentra, reemplaza esa vocal por su variante acentuada. Si no se localiza la vocal buscada, devuelve error.

**Pseudocódigo:**

```text
si el número tildal no es válido:
    devolver error
recorrer cadena contando vocales
si se alcanza la vocal objetivo:
    acentuarla
    devolver éxito
si no se encuentra:
    devolver error
```

**Relaciones:**

* Usa <a href="#cid-06-05">CID-06-05</a> y <a href="#cid-06-06">CID-06-06</a>.
* Es usado por <a href="#cid-06-34">CID-06-34</a> y <a href="#cid-06-37">CID-06-37</a>.

---

### <a id="cid-06-08"></a>CID-06-08

**Qué hace:**
Compara dos líneas visuales completas para saber si sus tokens son exactamente iguales.

**Cómo funciona:**
Primero compara el tamaño de ambas listas de tokens. Si coincide, recorre cada posición y exige igualdad tanto en el tipo como en el texto del token.

**Pseudocódigo:**

```text
si el número de tokens no coincide:
    devolver falso
comparar token a token tipo y texto
si todos coinciden:
    devolver verdadero
devolver falso en cuanto haya diferencia
```

**Relaciones:**

* Es usado por <a href="#cid-06-54">CID-06-54</a>.

---

### <a id="cid-06-09"></a>CID-06-09

**Qué hace:**
Recorta el historial de líneas visuales cerradas para respetar el máximo configurado.

**Cómo funciona:**
Asegura primero que el máximo de líneas sea al menos uno. Después, si el historial supera ese límite, elimina las líneas más antiguas hasta quedar dentro del máximo.

**Pseudocódigo:**

```text
si el máximo visual es menor que uno:
    fijarlo a uno
si hay más líneas cerradas que el máximo:
    eliminar las más antiguas
```

**Relaciones:**

* Usa el estado visual interno de la bitácora.
* Es usado por <a href="#cid-06-15">CID-06-15</a> y <a href="#cid-06-48">CID-06-48</a>.

---

### <a id="cid-06-10"></a>CID-06-10

**Qué hace:**
Registra una operación modificadora pendiente guardando el snapshot previo de la última entrada.

**Cómo funciona:**
Construye una operación pendiente de tipo modificador, marca que contiene snapshot previo y almacena la versión anterior de la entrada para permitir un deshacer posterior.

**Pseudocódigo:**

```text
crear operación pendiente de tipo modificador
marcar que tiene snapshot previo
guardar snapshot de la entrada anterior
añadir operación a la lista pendiente
```

**Relaciones:**

* Es usado por <a href="#cid-06-28">CID-06-28</a>, <a href="#cid-06-34">CID-06-34</a>, <a href="#cid-06-37">CID-06-37</a>, <a href="#cid-06-38">CID-06-38</a>, <a href="#cid-06-39">CID-06-39</a>, <a href="#cid-06-40">CID-06-40</a> y <a href="#cid-06-41">CID-06-41</a>.

---

### <a id="cid-06-11"></a>CID-06-11

**Qué hace:**
Recorta la última pieza lógica junto a sus modificadores y tokens visuales asociados.

**Cómo funciona:**
Primero elimina todos los modificadores pendientes colocados al final y sus tokens visuales correspondientes. Después elimina la última pieza principal y su token visual si existe.

**Pseudocódigo:**

```text
eliminar modificadores finales y sus tokens
eliminar después la última pieza y su token
```

**Relaciones:**

* Contiene internamente <a href="#cid-06-12">CID-06-12</a> y <a href="#cid-06-13">CID-06-13</a>.
* Es usado por <a href="#cid-06-24">CID-06-24</a>.

---

### <a id="cid-06-12"></a>CID-06-12

**Qué hace:**
Elimina primero los modificadores finales asociados a la última pieza visual y lógica.

**Cómo funciona:**
Mientras la última operación pendiente sea de tipo modificador, la elimina. Además, si el último token visual es también de tipo modificador, lo elimina de la línea actual.

**Pseudocódigo:**

```text
mientras la última operación sea modificador:
    eliminar operación
    si el último token visual es modificador:
        eliminar token visual
```

**Relaciones:**

* Forma parte de <a href="#cid-06-11">CID-06-11</a>.

---

### <a id="cid-06-13"></a>CID-06-13

**Qué hace:**
Elimina después la última pieza principal de la línea visual y del historial lógico.

**Cómo funciona:**
Si tras limpiar modificadores la última operación pendiente es una pieza, la elimina y también recorta el último token visual si este corresponde a una pieza.

**Pseudocódigo:**

```text
si la última operación es una pieza:
    eliminar operación
    si el último token visual es una pieza:
        eliminar token visual
```

**Relaciones:**

* Forma parte de <a href="#cid-06-11">CID-06-11</a>.

---

### <a id="cid-06-14"></a>CID-06-14

**Qué hace:**
Configura el tamaño máximo del buffer lógico de entradas pendientes.

**Cómo funciona:**
Entra en sección crítica, ajusta el máximo a un valor mínimo de uno y, si el historial lógico excede ese tamaño, elimina las entradas más antiguas hasta respetar el nuevo límite.

**Pseudocódigo:**

```text
entrar en sección crítica
fijar máximo lógico válido
si hay más entradas que el máximo:
    eliminar las más antiguas
salir de la sección crítica
```

**Relaciones:**

* Ajusta el almacenamiento lógico de la bitácora.
* Es llamado desde <a href="#cid-01-25">CID-01-25</a>.

---

### <a id="cid-06-15"></a>CID-06-15

**Qué hace:**
Configura el máximo de líneas visuales cerradas conservadas por la bitácora.

**Cómo funciona:**
Entra en sección crítica, fija el máximo visual a un mínimo de uno y luego llama al helper que recorta el historial visual si fuera necesario.

**Pseudocódigo:**

```text
entrar en sección crítica
fijar máximo visual válido
recortar líneas visuales cerradas si hace falta
salir de la sección crítica
```

**Relaciones:**

* Usa <a href="#cid-06-09">CID-06-09</a>.
* Es llamado desde <a href="#cid-01-25">CID-01-25</a>.

---

### <a id="cid-06-16"></a>CID-06-16

**Qué hace:**
Limpia por completo el estado lógico, visual y de reapertura de la bitácora.

**Cómo funciona:**
Vacía entradas pendientes, operaciones, líneas cerradas, línea actual y snapshot de reapertura. Deja la bitácora en un estado completamente reinicializado.

**Pseudocódigo:**

```text
entrar en sección crítica
vaciar historial lógico
vaciar operaciones pendientes
vaciar historial visual
vaciar línea actual
borrar snapshot de última línea asentada
salir de la sección crítica
```

**Relaciones:**

* Reinicia todos los planos internos de <a href="#cid-06">CID-06</a>.

---

### <a id="cid-06-17"></a>CID-06-17

**Qué hace:**
Limpia solo las entradas y operaciones lógicas pendientes sin tocar el historial visual.

**Cómo funciona:**
Vacía `m_items` y `m_operaciones_pendientes`, manteniendo intactos la línea visual actual, las líneas cerradas y el snapshot de reapertura.

**Pseudocódigo:**

```text
entrar en sección crítica
vaciar entradas lógicas
vaciar operaciones pendientes
salir de la sección crítica
```

**Relaciones:**

* Afecta solo al plano lógico de <a href="#cid-06">CID-06</a>.

---

### <a id="cid-06-18"></a>CID-06-18

**Qué hace:**
Limpia solo el estado visual activo y el snapshot de la última línea asentada.

**Cómo funciona:**
Vacía el historial de líneas cerradas, la línea actual y el snapshot visual de reapertura, sin tocar las entradas lógicas pendientes.

**Pseudocódigo:**

```text
entrar en sección crítica
vaciar líneas cerradas
vaciar línea actual
borrar snapshot visual de reapertura
salir de la sección crítica
```

**Relaciones:**

* Afecta solo al plano visual de <a href="#cid-06">CID-06</a>.

---

### <a id="cid-06-19"></a>CID-06-19

**Qué hace:**
Devuelve el número de entradas lógicas pendientes actualmente almacenadas.

**Cómo funciona:**
Entra en sección crítica, lee el tamaño de `m_items`, sale del lock y devuelve ese valor.

**Pseudocódigo:**

```text
entrar en sección crítica
leer tamaño del buffer lógico
salir de la sección crítica
devolver tamaño
```

**Relaciones:**

* Es usado por <a href="#cid-06-20">CID-06-20</a>.
* Es consultado desde otros módulos como <a href="#cid-04-26">CID-04-26</a> y <a href="#cid-04-60">CID-04-60</a>.

---

### <a id="cid-06-20"></a>CID-06-20

**Qué hace:**
Indica si existen entradas pendientes comprobando el tamaño lógico actual.

**Cómo funciona:**
Llama a `Tamano()` y devuelve verdadero si el tamaño es mayor que cero.

**Pseudocódigo:**

```text
consultar tamaño lógico
devolver si es mayor que cero
```

**Relaciones:**

* Usa <a href="#cid-06-19">CID-06-19</a>.

---

### <a id="cid-06-21"></a>CID-06-21

**Qué hace:**
Añade una nueva pieza lógica a la bitácora y registra su operación pendiente asociada.

**Cómo funciona:**
Asegura el límite máximo de entradas, crea una nueva `Entrada` con su texto y metadatos de tilde, la añade al buffer lógico y registra una operación pendiente de tipo pieza.

**Pseudocódigo:**

```text
entrar en sección crítica
si se alcanza el máximo:
    eliminar la entrada más antigua
crear nueva entrada lógica
añadirla al buffer
registrar operación pendiente de pieza
salir de la sección crítica
```

**Relaciones:**

* Es usado desde <a href="#cid-04-52">CID-04-52</a>.
* Alimenta después a <a href="#cid-06-22">CID-06-22</a>, <a href="#cid-06-23">CID-06-23</a>, <a href="#cid-06-24">CID-06-24</a>, <a href="#cid-06-29">CID-06-29</a> y <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-22"></a>CID-06-22

**Qué hace:**
Devuelve una copia simple del contenido lógico pendiente en forma de textos planos.

**Cómo funciona:**
Recorre todas las entradas lógicas actuales y extrae únicamente su campo de texto a un nuevo vector que devuelve al llamador.

**Pseudocódigo:**

```text
entrar en sección crítica
crear vector de salida
para cada entrada lógica:
    copiar solo su texto
salir de la sección crítica
devolver copia
```

**Relaciones:**

* Consulta el estado generado por <a href="#cid-06-21">CID-06-21</a>.

---

### <a id="cid-06-23"></a>CID-06-23

**Qué hace:**
Obtiene el texto de la última entrada lógica pendiente si existe.

**Cómo funciona:**
Si la bitácora lógica está vacía devuelve falso y limpia la salida. Si no lo está, copia el texto de la última entrada y devuelve verdadero.

**Pseudocódigo:**

```text
entrar en sección crítica
si no hay entradas:
    salir con falso
copiar texto de la última entrada
salir con verdadero
```

**Relaciones:**

* Consulta el estado lógico actual de la bitácora.

---

### <a id="cid-06-24"></a>CID-06-24

**Qué hace:**
Borra la última entrada lógica y recorta también sus tokens visuales y modificadores asociados.

**Cómo funciona:**
Si no hay entradas, falla. Si existe una última entrada, opcionalmente devuelve su texto, la elimina del buffer lógico y luego llama al helper que recorta su operación y los tokens visuales relacionados.

**Pseudocódigo:**

```text
entrar en sección crítica
si no hay entradas:
    devolver falso
si se pidió texto borrado:
    copiar último texto
eliminar última entrada lógica
recortar operación y tokens visuales asociados
salir de la sección crítica
devolver verdadero
```

**Relaciones:**

* Usa <a href="#cid-06-11">CID-06-11</a>.
* Es una operación de borrado lógica y visual acoplada.

---

### <a id="cid-06-25"></a>CID-06-25

**Qué hace:**
Borra la última operación pendiente restaurando una modificación o eliminando la última pieza.

**Cómo funciona:**
Examina la última operación pendiente. Si es un modificador, intenta restaurar el snapshot previo. Si es una pieza, borra la última entrada y su token visual principal. Devuelve además información sobre lo borrado y si se trataba de un modificador.

**Pseudocódigo:**

```text
entrar en sección crítica
si no hay operaciones:
    devolver falso
leer última operación pendiente
si es modificador:
    revertir modificación si hay snapshot válido
si es pieza:
    borrar última pieza y su token
salir de la sección crítica
devolver resultado
```

**Relaciones:**

* Contiene internamente <a href="#cid-06-26">CID-06-26</a> y <a href="#cid-06-27">CID-06-27</a>.
* Implementa un deshacer fino a nivel de operación.

---

### <a id="cid-06-26"></a>CID-06-26

**Qué hace:**
Revierte la última operación si era un modificador con snapshot previo válido.

**Cómo funciona:**
Comprueba que exista al menos una entrada lógica y que la operación pendiente contenga un snapshot. Si ambas condiciones se cumplen, restaura la entrada anterior, elimina la operación de modificador y recorta el token visual de modificación.

**Pseudocódigo:**

```text
si no hay entrada o no hay snapshot válido:
    devolver falso
marcar que se borra un modificador
restaurar snapshot previo sobre la última entrada
eliminar operación pendiente
eliminar token visual de modificador si existe
devolver verdadero
```

**Relaciones:**

* Forma parte de <a href="#cid-06-25">CID-06-25</a>.
* Usa snapshots creados por <a href="#cid-06-10">CID-06-10</a>.

---

### <a id="cid-06-27"></a>CID-06-27

**Qué hace:**
Borra la última pieza lógica y su token visual cuando la última operación era una pieza.

**Cómo funciona:**
Si hay una entrada lógica válida, copia opcionalmente su texto, elimina tanto la entrada como la operación pendiente y recorta el último token visual de tipo pieza.

**Pseudocódigo:**

```text
si no hay entradas:
    devolver falso
marcar que se borra una pieza
copiar texto de la última entrada
eliminar entrada lógica
eliminar operación pendiente
eliminar token visual de pieza si existe
devolver verdadero
```

**Relaciones:**

* Forma parte de <a href="#cid-06-25">CID-06-25</a>.

---

### <a id="cid-06-28"></a>CID-06-28

**Qué hace:**
Reemplaza la última entrada solo si coincide con el valor esperado y registra la modificación.

**Cómo funciona:**
Comprueba que exista una última entrada y que su texto sea exactamente el esperado. Si coincide, guarda un snapshot previo, sustituye el texto, invalida su metadato de tilde y registra una operación modificadora para posible deshacer.

**Pseudocódigo:**

```text
entrar en sección crítica
si no hay entradas:
    devolver falso
si la última entrada no coincide con el esperado:
    devolver falso
guardar snapshot previo
reemplazar texto de la última entrada
invalidar metadatos de tilde
registrar operación modificadora
salir de la sección crítica
devolver verdadero
```

**Relaciones:**

* Usa <a href="#cid-06-10">CID-06-10</a>.
* Es una modificación lógica con soporte de deshacer.

---

### <a id="cid-06-29"></a>CID-06-29

**Qué hace:**
Aplica la tilde pendiente sobre la última entrada cuando su configuración lo permite.

**Cómo funciona:**
Valida que exista una entrada, que esta admita variante acentuada y que la tilde no haya sido aplicada ya. Si todo es correcto, intenta aplicar la tilde real sobre el texto y guarda un snapshot para deshacer.

**Pseudocódigo:**

```text
entrar en sección crítica
validar que exista última entrada
validar que admita tilde
si no requiere tilde o ya estaba aplicada:
    devolver éxito
guardar snapshot previo
intentar aplicar tilde real
si se aplica:
    marcar tilde aplicada
    registrar operación modificadora
devolver resultado
```

**Relaciones:**

* Contiene internamente <a href="#cid-06-30">CID-06-30</a> a <a href="#cid-06-34">CID-06-34</a>.
* Usa <a href="#cid-06-07">CID-06-07</a> y <a href="#cid-06-10">CID-06-10</a>.

---

### <a id="cid-06-30"></a>CID-06-30

**Qué hace:**
Rechaza la operación si no existe ninguna entrada lógica pendiente.

**Cómo funciona:**
Si `m_items` está vacío, escribe el error correspondiente y termina sin hacer cambios.

**Pseudocódigo:**

```text
si no hay entradas lógicas:
    devolver error de bitácora vacía
```

**Relaciones:**

* Forma parte de <a href="#cid-06-29">CID-06-29</a>.

---

### <a id="cid-06-31"></a>CID-06-31

**Qué hace:**
Rechaza la operación si la entrada actual no admite variante acentuada.

**Cómo funciona:**
Comprueba si `numero_tildal` vale `-1`. Ese valor significa que la entrada no tiene forma acentuable y, por tanto, la operación debe rechazarse.

**Pseudocódigo:**

```text
si la entrada no admite tilde:
    devolver error
```

**Relaciones:**

* Forma parte de <a href="#cid-06-29">CID-06-29</a>.

---

### <a id="cid-06-32"></a>CID-06-32

**Qué hace:**
Considera resuelta la operación cuando la entrada no requiere tilde real.

**Cómo funciona:**
Si `numero_tildal` es `0`, interpreta que la entrada admite la operación de forma neutra pero no necesita modificar su texto. Devuelve éxito sin cambios.

**Pseudocódigo:**

```text
si la entrada no requiere tilde real:
    devolver éxito sin cambios
```

**Relaciones:**

* Forma parte de <a href="#cid-06-29">CID-06-29</a>.

---

### <a id="cid-06-33"></a>CID-06-33

**Qué hace:**
Considera resuelta la operación si la tilde ya había sido aplicada anteriormente.

**Cómo funciona:**
Si la bandera `tilde_aplicada` ya está activa, no repite la transformación y devuelve éxito directamente.

**Pseudocódigo:**

```text
si la tilde ya estaba aplicada:
    devolver éxito
```

**Relaciones:**

* Forma parte de <a href="#cid-06-29">CID-06-29</a>.

---

### <a id="cid-06-34"></a>CID-06-34

**Qué hace:**
Intenta aplicar la tilde real y registra un snapshot para posible deshacer.

**Cómo funciona:**
Guarda la entrada previa, delega el tildado en el helper ordinal y, si tiene éxito, marca la tilde como aplicada y registra la operación modificadora.

**Pseudocódigo:**

```text
guardar snapshot previo
intentar aplicar tilde según número
si falla:
    devolver error
marcar tilde como aplicada
registrar operación modificadora
devolver éxito
```

**Relaciones:**

* Usa <a href="#cid-06-07">CID-06-07</a> y <a href="#cid-06-10">CID-06-10</a>.
* Forma parte de <a href="#cid-06-29">CID-06-29</a>.

---

### <a id="cid-06-35"></a>CID-06-35

**Qué hace:**
Aplica el modificador D10 sobre la última entrada siguiendo el orden oficial de transformaciones.

**Cómo funciona:**
Primero valida que exista una entrada. Después intenta aplicar la tilde pendiente si corresponde. Si eso no produce efecto, prueba una serie de transformaciones oficiales sobre signos y símbolos. Si ninguna encaja, informa que D10 no tuvo efecto.

**Pseudocódigo:**

```text
entrar en sección crítica
si no hay entrada:
    devolver error
guardar snapshot previo
intentar aplicar primero tilde
si no cambia nada:
    probar transformaciones especiales de signos
si alguna funciona:
    registrar operación modificadora
    devolver éxito
si ninguna funciona:
    devolver error sin efecto
```

**Relaciones:**

* Contiene internamente <a href="#cid-06-36">CID-06-36</a> a <a href="#cid-06-42">CID-06-42</a>.
* Es usado desde <a href="#cid-04-27">CID-04-27</a> a través de <a href="#cid-04-25">CID-04-25</a>.

---

### <a id="cid-06-36"></a>CID-06-36

**Qué hace:**
Rechaza D10 si la bitácora no contiene ninguna entrada sobre la que actuar.

**Cómo funciona:**
Si `m_items` está vacío, informa de que la bitácora está vacía y termina sin aplicar cambios.

**Pseudocódigo:**

```text
si la bitácora está vacía:
    devolver error
```

**Relaciones:**

* Forma parte de <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-37"></a>CID-06-37

**Qué hace:**
Intenta aplicar primero la tilde si todavía no fue aplicada y realmente cambia el texto.

**Cómo funciona:**
Solo cuando la entrada admite tilde y todavía no la tiene aplicada, prueba el tildado real. Si el texto cambia, marca la tilde como aplicada, registra snapshot y devuelve éxito inmediato.

**Pseudocódigo:**

```text
si la entrada admite tilde y aún no la tiene:
    intentar aplicar tilde
    si el texto cambia:
        marcar tilde aplicada
        registrar operación modificadora
        devolver éxito
```

**Relaciones:**

* Usa <a href="#cid-06-07">CID-06-07</a> y <a href="#cid-06-10">CID-06-10</a>.
* Forma parte de <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-38"></a>CID-06-38

**Qué hace:**
Convierte un cierre de interrogación en apertura cuando D10 actúa sobre un signo de pregunta.

**Cómo funciona:**
Si el texto actual es `?`, lo transforma en `¿`, invalida metadatos de tilde y registra la modificación.

**Pseudocódigo:**

```text
si el texto es ?:
    convertirlo en ¿
    invalidar metadatos de tilde
    registrar operación modificadora
    devolver éxito
```

**Relaciones:**

* Usa <a href="#cid-06-10">CID-06-10</a>.
* Forma parte de <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-39"></a>CID-06-39

**Qué hace:**
Convierte un cierre de exclamación en apertura cuando D10 actúa sobre un signo de admiración.

**Cómo funciona:**
Si el texto actual es `!`, lo transforma en `¡`, invalida metadatos de tilde y registra la modificación.

**Pseudocódigo:**

```text
si el texto es !:
    convertirlo en ¡
    invalidar metadatos de tilde
    registrar operación modificadora
    devolver éxito
```

**Relaciones:**

* Usa <a href="#cid-06-10">CID-06-10</a>.
* Forma parte de <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-40"></a>CID-06-40

**Qué hace:**
Convierte un guion simple en raya larga cuando D10 actúa sobre el símbolo correspondiente.

**Cómo funciona:**
Si el texto actual es `-`, lo transforma en `—`, invalida metadatos de tilde y registra la operación modificadora.

**Pseudocódigo:**

```text
si el texto es -:
    convertirlo en raya larga
    invalidar metadatos de tilde
    registrar operación modificadora
    devolver éxito
```

**Relaciones:**

* Usa <a href="#cid-06-10">CID-06-10</a>.
* Forma parte de <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-41"></a>CID-06-41

**Qué hace:**
Convierte una barra inclinada en barra invertida cuando D10 actúa sobre esa entrada.

**Cómo funciona:**
Si el texto actual es `/`, lo transforma en `\`, invalida metadatos de tilde y registra la modificación.

**Pseudocódigo:**

```text
si el texto es /:
    convertirlo en barra invertida
    invalidar metadatos de tilde
    registrar operación modificadora
    devolver éxito
```

**Relaciones:**

* Usa <a href="#cid-06-10">CID-06-10</a>.
* Forma parte de <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-42"></a>CID-06-42

**Qué hace:**
Informa que D10 no produjo ningún efecto sobre la última entrada disponible.

**Cómo funciona:**
Si ninguna transformación previa fue aplicable, escribe el error final y devuelve falso.

**Pseudocódigo:**

```text
escribir error de D10 sin efecto
devolver falso
```

**Relaciones:**

* Forma parte de <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-06-43"></a>CID-06-43

**Qué hace:**
Añade un token visual de pieza a la línea visual actualmente abierta.

**Cómo funciona:**
Construye un token visual de tipo pieza con el texto recibido y lo añade al final de la línea actual.

**Pseudocódigo:**

```text
entrar en sección crítica
crear token visual de pieza
añadirlo a la línea actual
salir de la sección crítica
```

**Relaciones:**

* Es usado desde <a href="#cid-04-52">CID-04-52</a>.

---

### <a id="cid-06-44"></a>CID-06-44

**Qué hace:**
Añade un token visual de modificador a la línea visual actualmente abierta.

**Cómo funciona:**
Construye un token visual de tipo modificador con el texto fijo `MOD.` y lo añade al final de la línea actual.

**Pseudocódigo:**

```text
entrar en sección crítica
crear token visual de modificador
añadirlo a la línea actual
salir de la sección crítica
```

**Relaciones:**

* Es usado desde <a href="#cid-04-29">CID-04-29</a>.

---

### <a id="cid-06-45"></a>CID-06-45

**Qué hace:**
Borra el último token visual de la línea abierta y devuelve cuál fue eliminado.

**Cómo funciona:**
Si la línea actual no tiene tokens devuelve falso. Si tiene al menos uno, opcionalmente lo devuelve al llamador, lo elimina de la línea actual y confirma el borrado.

**Pseudocódigo:**

```text
entrar en sección crítica
si la línea visual está vacía:
    devolver falso
si se pidió token borrado:
    copiar último token
eliminar último token de la línea
salir de la sección crítica
devolver verdadero
```

**Relaciones:**

* Opera solo sobre la línea visual actual de la bitácora.

---

### <a id="cid-06-46"></a>CID-06-46

**Qué hace:**
Cierra la línea actual por asentado y guarda un snapshot para posible reapertura posterior.

**Cómo funciona:**
Guarda primero un snapshot completo de la línea asentada, luego mueve la línea visual actual al historial de líneas cerradas si contiene tokens, recorta ese historial y finalmente limpia el estado lógico y visual pendiente para abrir una línea nueva vacía.

**Pseudocódigo:**

```text
entrar en sección crítica
guardar snapshot de la línea asentada
si la línea actual tiene contenido:
    moverla a líneas cerradas
    recortar historial visual
limpiar estado lógico pendiente
limpiar línea actual
salir de la sección crítica
```

**Relaciones:**

* Contiene internamente <a href="#cid-06-47">CID-06-47</a>, <a href="#cid-06-48">CID-06-48</a> y <a href="#cid-06-49">CID-06-49</a>.
* Se usa como cierre visual y lógico tras asentado.

---

### <a id="cid-06-47"></a>CID-06-47

**Qué hace:**
Guarda el snapshot completo de la línea asentada para permitir su reapertura posterior.

**Cómo funciona:**
Copia la línea visual actual, las entradas lógicas y las operaciones pendientes al snapshot de “última línea asentada” y marca si realmente había algo que poder reabrir.

**Pseudocódigo:**

```text
copiar línea visual actual al snapshot
copiar estado lógico al snapshot
copiar operaciones al snapshot
marcar si existe una última línea asentada válida
```

**Relaciones:**

* Forma parte de <a href="#cid-06-46">CID-06-46</a>.
* Da soporte a <a href="#cid-06-50">CID-06-50</a>.

---

### <a id="cid-06-48"></a>CID-06-48

**Qué hace:**
Mueve la línea visual activa al historial de líneas cerradas respetando el máximo configurado.

**Cómo funciona:**
Si la línea actual no está vacía, la añade al final del historial de líneas cerradas y luego aplica el recorte visual según el máximo configurado.

**Pseudocódigo:**

```text
si la línea actual tiene tokens:
    añadirla a líneas cerradas
    recortar historial visual
```

**Relaciones:**

* Usa <a href="#cid-06-09">CID-06-09</a>.
* Forma parte de <a href="#cid-06-46">CID-06-46</a>.

---

### <a id="cid-06-49"></a>CID-06-49

**Qué hace:**
Limpia el estado pendiente y deja abierta una nueva línea vacía tras el asentado.

**Cómo funciona:**
Vacía las entradas lógicas pendientes, las operaciones y los tokens de la línea actual, dejando la bitácora lista para empezar una nueva línea.

**Pseudocódigo:**

```text
vaciar entradas pendientes
vaciar operaciones pendientes
vaciar línea visual actual
```

**Relaciones:**

* Forma parte de <a href="#cid-06-46">CID-06-46</a>.

---

### <a id="cid-06-50"></a>CID-06-50

**Qué hace:**
Reabre la última línea asentada si no hay nada vivo actualmente en la bitácora.

**Cómo funciona:**
Comprueba primero que exista un snapshot válido y que no haya contenido activo actual. Si ambas condiciones se cumplen, restaura el estado lógico y visual previo, elimina del historial la línea cerrada correspondiente si coincide y limpia el snapshot para evitar reaperturas repetidas.

**Pseudocódigo:**

```text
entrar en sección crítica
validar que exista snapshot reabrible
validar que no haya contenido activo actual
restaurar estado lógico y visual del snapshot
retirar línea cerrada si coincide
limpiar snapshot de reapertura
salir de la sección crítica
devolver verdadero
```

**Relaciones:**

* Contiene internamente <a href="#cid-06-51">CID-06-51</a> a <a href="#cid-06-55">CID-06-55</a>.
* Se apoya en el snapshot creado por <a href="#cid-06-47">CID-06-47</a>.

---

### <a id="cid-06-51"></a>CID-06-51

**Qué hace:**
Rechaza la reapertura cuando no existe un snapshot válido de la última línea asentada.

**Cómo funciona:**
Comprueba la bandera interna de snapshot disponible y, si no está activa, rechaza la operación de reapertura.

**Pseudocódigo:**

```text
si no hay snapshot válido de última línea asentada:
    devolver falso
```

**Relaciones:**

* Forma parte de <a href="#cid-06-50">CID-06-50</a>.

---

### <a id="cid-06-52"></a>CID-06-52

**Qué hace:**
Rechaza la reapertura si ya hay contenido lógico o visual activo en la línea actual.

**Cómo funciona:**
Comprueba que no existan entradas lógicas activas ni tokens en la línea actual. Si alguno de esos dos planos contiene contenido, no permite reabrir.

**Pseudocódigo:**

```text
si ya hay contenido lógico o visual activo:
    devolver falso
```

**Relaciones:**

* Forma parte de <a href="#cid-06-50">CID-06-50</a>.

---

### <a id="cid-06-53"></a>CID-06-53

**Qué hace:**
Restaura el snapshot lógico y visual previamente asentado como línea activa otra vez.

**Cómo funciona:**
Copia al estado vivo actual las entradas lógicas, las operaciones pendientes y la línea visual almacenadas en el snapshot de última línea asentada.

**Pseudocódigo:**

```text
restaurar entradas lógicas desde snapshot
restaurar operaciones desde snapshot
restaurar línea visual desde snapshot
```

**Relaciones:**

* Forma parte de <a href="#cid-06-50">CID-06-50</a>.

---

### <a id="cid-06-54"></a>CID-06-54

**Qué hace:**
Retira del historial cerrado la línea restaurada si coincide con el último cierre visible.

**Cómo funciona:**
Comprueba si la última línea cerrada coincide exactamente con la línea restaurada. Si coincide, la elimina del historial cerrado para evitar duplicación visual.

**Pseudocódigo:**

```text
si existe una última línea cerrada y coincide con la restaurada:
    eliminarla del historial cerrado
```

**Relaciones:**

* Usa <a href="#cid-06-08">CID-06-08</a>.
* Forma parte de <a href="#cid-06-50">CID-06-50</a>.

---

### <a id="cid-06-55"></a>CID-06-55

**Qué hace:**
Limpia el snapshot de reapertura para evitar restauraciones repetidas de la misma línea.

**Cómo funciona:**
Desactiva la bandera de snapshot disponible y vacía sus estructuras asociadas, dejando la reapertura consumida.

**Pseudocódigo:**

```text
desactivar snapshot de reapertura
vaciar línea visual del snapshot
vaciar lógica del snapshot
vaciar operaciones del snapshot
```

**Relaciones:**

* Forma parte de <a href="#cid-06-50">CID-06-50</a>.

---

### <a id="cid-06-56"></a>CID-06-56

**Qué hace:**
Devuelve una copia del estado visual completo compuesto por líneas cerradas y línea actual.

**Cómo funciona:**
Entra en sección crítica, construye un `EstadoVisualBitacoraCID`, copia dentro de él las líneas cerradas y la línea actual, y devuelve esa estructura al llamador.

**Pseudocódigo:**

```text
entrar en sección crítica
crear estado visual de salida
copiar líneas cerradas
copiar línea actual
salir de la sección crítica
devolver estado visual
```

**Relaciones:**

* Es usado desde <a href="#cid-01-26">CID-01-26</a>, <a href="#cid-04-23">CID-04-23</a> y <a href="#cid-04-30">CID-04-30</a>.


## CID-07

La referencia <a href="#cid-07">CID-07</a> corresponde al archivo <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.h"><code>bitacora_cid.h</code></a>. Este archivo define la interfaz pública y los tipos base de la bitácora CID. Su responsabilidad principal es declarar la estructura lógica y visual con la que el sistema representa piezas, modificadores, líneas abiertas, líneas cerradas y snapshots de reapertura, además de exponer las operaciones públicas que implementa <a href="#cid-06">CID-06</a>.

Dentro de <a href="#cid-07">CID-07</a> no hay lógica de ejecución directa. Su función es fijar el contrato formal de la bitácora, tanto hacia el resto del motor como hacia la superposición visual. En términos prácticos, <a href="#cid-07">CID-07</a> es la definición estructural de cómo existe la bitácora CID por dentro y qué operaciones públicas ofrece.

### Índice interno de bloques

* <a href="#cid-07-01">CID-07-01</a>
* <a href="#cid-07-02">CID-07-02</a>
* <a href="#cid-07-03">CID-07-03</a>
* <a href="#cid-07-04">CID-07-04</a>
* <a href="#cid-07-05">CID-07-05</a>
* <a href="#cid-07-06">CID-07-06</a>
* <a href="#cid-07-07">CID-07-07</a>
* <a href="#cid-07-08">CID-07-08</a>
* <a href="#cid-07-09">CID-07-09</a>
* <a href="#cid-07-10">CID-07-10</a>
* <a href="#cid-07-11">CID-07-11</a>
* <a href="#cid-07-12">CID-07-12</a>
* <a href="#cid-07-13">CID-07-13</a>
* <a href="#cid-07-14">CID-07-14</a>
* <a href="#cid-07-15">CID-07-15</a>
* <a href="#cid-07-16">CID-07-16</a>
* <a href="#cid-07-17">CID-07-17</a>
* <a href="#cid-07-18">CID-07-18</a>
* <a href="#cid-07-19">CID-07-19</a>
* <a href="#cid-07-20">CID-07-20</a>
* <a href="#cid-07-21">CID-07-21</a>
* <a href="#cid-07-22">CID-07-22</a>
* <a href="#cid-07-23">CID-07-23</a>
* <a href="#cid-07-24">CID-07-24</a>
* <a href="#cid-07-25">CID-07-25</a>
* <a href="#cid-07-26">CID-07-26</a>
* <a href="#cid-07-27">CID-07-27</a>
* <a href="#cid-07-28">CID-07-28</a>
* <a href="#cid-07-29">CID-07-29</a>

---

### <a id="cid-07-01"></a>CID-07-01

**Qué hace:**  
Evita inclusiones múltiples de la interfaz pública de la bitácora CID.

**Cómo funciona:**  
Usa `#pragma once` para indicar al compilador que esta cabecera solo debe procesarse una vez por unidad de traducción. Esto previene redefiniciones de tipos, estructuras y la propia clase `BitacoraCID`.

**Pseudocódigo:**  
```text
marcar esta cabecera para inclusión única
````

**Relaciones:**

* Protege toda la interfaz declarada en <a href="#cid-07">CID-07</a>.
* Afecta indirectamente a <a href="#cid-07-04">CID-07-04</a> hasta <a href="#cid-07-29">CID-07-29</a>.

---

### <a id="cid-07-02"></a>CID-07-02

**Qué hace:**
Incluye los tipos base del sistema usados por la sincronización interna de la bitácora.

**Cómo funciona:**
Importa `windows.h`, que aporta tipos y utilidades como `CRITICAL_SECTION`, necesarios para declarar el mecanismo de sincronización interna de la clase.

**Pseudocódigo:**

```text
incluir tipos base de Windows
```

**Relaciones:**

* Da soporte a <a href="#cid-07-26">CID-07-26</a>.
* Se apoya en <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.h"><code>bitacora_cid.h</code></a> como cabecera base del módulo.

---

### <a id="cid-07-03"></a>CID-07-03

**Qué hace:**
Incluye los tipos de texto y contenedores usados por la interfaz lógica y visual de la bitácora.

**Cómo funciona:**
Importa `std::wstring` y `std::vector`, que se usan para definir tokens visuales, líneas visuales, entradas lógicas, estados completos y múltiples métodos públicos de la bitácora.

**Pseudocódigo:**

```text
incluir soporte de cadenas
incluir soporte de vectores
```

**Relaciones:**

* Da soporte a <a href="#cid-07-05">CID-07-05</a> hasta <a href="#cid-07-29">CID-07-29</a>.

---

### <a id="cid-07-04"></a>CID-07-04

**Qué hace:**
Define los tipos de tokens visuales que pueden aparecer en la representación de la bitácora.

**Cómo funciona:**
Declara una enumeración con dos valores posibles: `Pieza` y `Modificador`. Esta clasificación permite distinguir visualmente entre contenido normal asentable y marcas de modificación como `MOD.`.

**Pseudocódigo:**

```text
definir tipo visual Pieza
definir tipo visual Modificador
```

**Relaciones:**

* Es usado por <a href="#cid-07-05">CID-07-05</a>.
* Se implementa visualmente en <a href="#cid-06-43">CID-06-43</a> y <a href="#cid-06-44">CID-06-44</a>.

---

### <a id="cid-07-05"></a>CID-07-05

**Qué hace:**
Define un token visual individual compuesto por tipo y texto mostrado en pantalla.

**Cómo funciona:**
Declara una estructura simple con dos campos: el tipo visual del token y el texto que debe mostrarse. Cada elemento visual de la línea actual o del historial cerrado se representa mediante esta unidad.

**Pseudocódigo:**

```text
crear token visual
guardar tipo
guardar texto mostrado
```

**Relaciones:**

* Usa <a href="#cid-07-04">CID-07-04</a>.
* Se agrupa en <a href="#cid-07-06">CID-07-06</a>.
* Se manipula desde <a href="#cid-06-43">CID-06-43</a>, <a href="#cid-06-44">CID-06-44</a> y <a href="#cid-06-45">CID-06-45</a>.

---

### <a id="cid-07-06"></a>CID-07-06

**Qué hace:**
Define una línea visual como secuencia ordenada de tokens mostrables.

**Cómo funciona:**
Declara una estructura que contiene un vector de `TokenVisualCID`. Con ello, la bitácora puede representar una línea abierta o una línea cerrada como una secuencia visual ordenada.

**Pseudocódigo:**

```text
crear línea visual
guardar lista ordenada de tokens
```

**Relaciones:**

* Usa <a href="#cid-07-05">CID-07-05</a>.
* Se integra en <a href="#cid-07-07">CID-07-07</a> y <a href="#cid-07-28">CID-07-28</a>.
* Se compara desde <a href="#cid-06-08">CID-06-08</a>.

---

### <a id="cid-07-07"></a>CID-07-07

**Qué hace:**
Define el estado visual completo de la bitácora con historial cerrado y línea actual abierta.

**Cómo funciona:**
Declara una estructura que contiene un historial de líneas cerradas y la línea actual viva. Esta es la forma en que la bitácora expone su estado visual completo a la superposición.

**Pseudocódigo:**

```text
crear estado visual completo
guardar líneas cerradas
guardar línea actual
```

**Relaciones:**

* Usa <a href="#cid-07-06">CID-07-06</a>.
* Se devuelve desde <a href="#cid-07-19">CID-07-19</a>.
* Se construye en <a href="#cid-06-56">CID-06-56</a>.

---

### <a id="cid-07-08"></a>CID-07-08

**Qué hace:**
Declara la clase que gestiona el estado lógico, visual y reaperturas de la bitácora CID.

**Cómo funciona:**
Introduce la clase `BitacoraCID` y delimita sus zonas pública y privada. A partir de esta declaración se organiza toda la interfaz de la bitácora y todo su estado interno.

**Pseudocódigo:**

```text
declarar clase BitacoraCID
separar interfaz pública y estado privado
```

**Relaciones:**

* Agrupa <a href="#cid-07-09">CID-07-09</a> hasta <a href="#cid-07-29">CID-07-29</a>.
* Se implementa en <a href="#cid-06">CID-06</a>.

---

### <a id="cid-07-09"></a>CID-07-09

**Qué hace:**
Declara la construcción y destrucción segura de la bitácora con sincronización interna.

**Cómo funciona:**
Expone el constructor y el destructor de la clase. Estas operaciones inicializan y liberan el mecanismo de sincronización del objeto.

**Pseudocódigo:**

```text
declarar constructor de bitácora
declarar destructor de bitácora
```

**Relaciones:**

* Se implementa en <a href="#cid-06-03">CID-06-03</a> y <a href="#cid-06-04">CID-06-04</a>.

---

### <a id="cid-07-10"></a>CID-07-10

**Qué hace:**
Declara la configuración de límites para entradas lógicas y líneas visuales.

**Cómo funciona:**
Expone dos métodos públicos que permiten fijar el máximo de entradas lógicas pendientes y el máximo de líneas visuales cerradas conservadas.

**Pseudocódigo:**

```text
declarar configuración de máximo lógico
declarar configuración de máximo visual
```

**Relaciones:**

* Se implementa en <a href="#cid-06-14">CID-06-14</a> y <a href="#cid-06-15">CID-06-15</a>.
* Es usado desde <a href="#cid-01-25">CID-01-25</a>.

---

### <a id="cid-07-11"></a>CID-07-11

**Qué hace:**
Declara la limpieza total o parcial del estado lógico y visual de la bitácora.

**Cómo funciona:**
Expone tres métodos públicos: limpieza completa, limpieza solo lógica y limpieza solo visual. Esto permite reiniciar distintos planos de estado según el contexto.

**Pseudocódigo:**

```text
declarar limpieza total
declarar limpieza lógica parcial
declarar limpieza visual parcial
```

**Relaciones:**

* Se implementa en <a href="#cid-06-16">CID-06-16</a>, <a href="#cid-06-17">CID-06-17</a> y <a href="#cid-06-18">CID-06-18</a>.

---

### <a id="cid-07-12"></a>CID-07-12

**Qué hace:**
Declara las operaciones de consulta y anotación del estado lógico pendiente.

**Cómo funciona:**
Expone el tamaño lógico, la consulta de pendientes y la anotación de una nueva pieza lógica con su número tildal asociado.

**Pseudocódigo:**

```text
declarar consulta de tamaño lógico
declarar consulta de pendientes
declarar anotación de nueva pieza lógica
```

**Relaciones:**

* Se implementa en <a href="#cid-06-19">CID-06-19</a>, <a href="#cid-06-20">CID-06-20</a> y <a href="#cid-06-21">CID-06-21</a>.
* Es usado desde <a href="#cid-04-26">CID-04-26</a>, <a href="#cid-04-52">CID-04-52</a> y <a href="#cid-04-60">CID-04-60</a>.

---

### <a id="cid-07-13"></a>CID-07-13

**Qué hace:**
Declara la aplicación de tilde y del modificador D10 sobre la última entrada lógica.

**Cómo funciona:**
Expone dos operaciones públicas de transformación sobre la última pieza pendiente: una para aplicar tilde normal y otra para aplicar el modificador D10 con sus reglas oficiales.

**Pseudocódigo:**

```text
declarar aplicación de tilde
declarar aplicación de modificador D10
```

**Relaciones:**

* Se implementa en <a href="#cid-06-29">CID-06-29</a> y <a href="#cid-06-35">CID-06-35</a>.
* D10 se usa desde <a href="#cid-04-27">CID-04-27</a> dentro de <a href="#cid-04-25">CID-04-25</a>.

---

### <a id="cid-07-14"></a>CID-07-14

**Qué hace:**
Declara el borrado de la última entrada completa junto a modificadores asociados.

**Cómo funciona:**
Expone una operación pública que elimina la última pieza lógica y recorta también la parte visual y modificadora que dependa de ella.

**Pseudocódigo:**

```text
declarar borrado de última entrada completa
```

**Relaciones:**

* Se implementa en <a href="#cid-06-24">CID-06-24</a>.

---

### <a id="cid-07-15"></a>CID-07-15

**Qué hace:**
Declara el borrado o reversión de la última operación pendiente manteniendo la sincronía visual.

**Cómo funciona:**
Expone una operación pública de deshacer fino, capaz de revertir un modificador o eliminar una pieza según cuál fuera la última operación registrada.

**Pseudocódigo:**

```text
declarar deshacer de última operación pendiente
```

**Relaciones:**

* Se implementa en <a href="#cid-06-25">CID-06-25</a>.

---

### <a id="cid-07-16"></a>CID-07-16

**Qué hace:**
Declara la consulta, reemplazo y copia del contenido lógico pendiente de la bitácora.

**Cómo funciona:**
Expone métodos para obtener la última entrada, reemplazarla condicionalmente y devolver una copia plana del contenido lógico pendiente.

**Pseudocódigo:**

```text
declarar obtención de última entrada
declarar reemplazo condicional de última entrada
declarar copia lógica completa
```

**Relaciones:**

* Se implementa en <a href="#cid-06-22">CID-06-22</a>, <a href="#cid-06-23">CID-06-23</a> y <a href="#cid-06-28">CID-06-28</a>.

---

### <a id="cid-07-17"></a>CID-07-17

**Qué hace:**
Declara la anotación y borrado de tokens del estado visual de la línea actual.

**Cómo funciona:**
Expone operaciones visuales puras: añadir una pieza visual, añadir un modificador visual y borrar el último token visual de la línea actual.

**Pseudocódigo:**

```text
declarar anotación de token visual de pieza
declarar anotación de token visual de modificador
declarar borrado de último token visual
```

**Relaciones:**

* Se implementa en <a href="#cid-06-43">CID-06-43</a>, <a href="#cid-06-44">CID-06-44</a> y <a href="#cid-06-45">CID-06-45</a>.
* Es usado desde <a href="#cid-04-29">CID-04-29</a> y <a href="#cid-04-52">CID-04-52</a>.

---

### <a id="cid-07-18"></a>CID-07-18

**Qué hace:**
Declara el cierre por asentado y la posible reapertura de la última línea asentada.

**Cómo funciona:**
Expone dos operaciones públicas que permiten cerrar la línea viva actual como línea asentada y, más tarde, reabrirla si todavía no hay contenido nuevo activo.

**Pseudocódigo:**

```text
declarar cierre de línea por asentado
declarar reapertura de última línea asentada
```

**Relaciones:**

* Se implementa en <a href="#cid-06-46">CID-06-46</a> y <a href="#cid-06-50">CID-06-50</a>.

---

### <a id="cid-07-19"></a>CID-07-19

**Qué hace:**
Declara la obtención del estado visual completo expuesto hacia la superposición.

**Cómo funciona:**
Expone el método que construye y devuelve un `EstadoVisualBitacoraCID`, con las líneas cerradas y la línea actual.

**Pseudocódigo:**

```text
declarar obtención de estado visual completo
```

**Relaciones:**

* Usa el tipo definido en <a href="#cid-07-07">CID-07-07</a>.
* Se implementa en <a href="#cid-06-56">CID-06-56</a>.
* Es usado desde <a href="#cid-01-26">CID-01-26</a>, <a href="#cid-04-23">CID-04-23</a> y <a href="#cid-04-30">CID-04-30</a>.

---

### <a id="cid-07-20"></a>CID-07-20

**Qué hace:**
Define la estructura interna de una entrada lógica con texto, número tildal y estado de tilde.

**Cómo funciona:**
Declara una estructura privada que representa una pieza lógica viva de la bitácora. Guarda su texto, su número ordinal de tilde y si la tilde ya fue aplicada o no.

**Pseudocódigo:**

```text
crear entrada lógica interna
guardar texto
guardar número tildal
guardar bandera de tilde aplicada
```

**Relaciones:**

* Es usada por <a href="#cid-07-21">CID-07-21</a>, <a href="#cid-07-23">CID-07-23</a>, <a href="#cid-07-25">CID-07-25</a>, <a href="#cid-07-27">CID-07-27</a> y <a href="#cid-07-29">CID-07-29</a>.
* Se implementa y manipula en gran parte de <a href="#cid-06">CID-06</a>.

---

### <a id="cid-07-21"></a>CID-07-21

**Qué hace:**
Define la estructura interna de una operación pendiente para piezas y modificadores reversibles.

**Cómo funciona:**
Declara una estructura privada que representa una operación deshacible. Puede ser una pieza o un modificador y puede contener un snapshot previo para restaurar el estado anterior.

**Pseudocódigo:**

```text
crear operación pendiente interna
guardar tipo de operación
guardar datos de reversión si existen
```

**Relaciones:**

* Usa <a href="#cid-07-20">CID-07-20</a>.
* Contiene internamente <a href="#cid-07-22">CID-07-22</a> y <a href="#cid-07-23">CID-07-23</a>.
* Se usa en <a href="#cid-07-27">CID-07-27</a> y <a href="#cid-07-29">CID-07-29</a>.

---

### <a id="cid-07-22"></a>CID-07-22

**Qué hace:**
Define los tipos internos de operación pendiente manejados por la bitácora.

**Cómo funciona:**
Declara una enumeración privada con dos variantes: `Pieza` y `Modificador`. Esto permite distinguir entre operaciones normales de inserción y operaciones reversibles sobre una entrada ya existente.

**Pseudocódigo:**

```text
definir operación pendiente de tipo pieza
definir operación pendiente de tipo modificador
```

**Relaciones:**

* Forma parte de <a href="#cid-07-21">CID-07-21</a>.
* Se usa en <a href="#cid-06-10">CID-06-10</a>, <a href="#cid-06-11">CID-06-11</a>, <a href="#cid-06-25">CID-06-25</a> y <a href="#cid-06-21">CID-06-21</a>.

---

### <a id="cid-07-23"></a>CID-07-23

**Qué hace:**
Conserva el snapshot previo usado para deshacer operaciones modificadoras.

**Cómo funciona:**
Añade a la operación pendiente una bandera que indica si existe snapshot previo y una copia completa de la entrada anterior. Esto es lo que permite restaurar el valor previo al deshacer un modificador.

**Pseudocódigo:**

```text
guardar si existe snapshot previo
guardar copia de la entrada anterior
```

**Relaciones:**

* Usa <a href="#cid-07-20">CID-07-20</a>.
* Forma parte de <a href="#cid-07-21">CID-07-21</a>.
* Se rellena desde <a href="#cid-06-10">CID-06-10</a> y se consume en <a href="#cid-06-26">CID-06-26</a>.

---

### <a id="cid-07-24"></a>CID-07-24

**Qué hace:**
Declara helpers internos para tildado y comparación completa de líneas visuales.

**Cómo funciona:**
Expone como métodos privados estáticos dos utilidades internas: una para aplicar tildes según posición vocálica y otra para comparar líneas visuales completas.

**Pseudocódigo:**

```text
declarar helper de tilde por número
declarar helper de comparación de líneas visuales
```

**Relaciones:**

* Se implementa en <a href="#cid-06-07">CID-06-07</a> y <a href="#cid-06-08">CID-06-08</a>.

---

### <a id="cid-07-25"></a>CID-07-25

**Qué hace:**
Declara helpers internos sin lock para recorte visual y registro de operaciones modificadoras.

**Cómo funciona:**
Expone tres utilidades privadas que deben ejecutarse con el lock ya tomado: limitar líneas visuales, registrar un modificador con snapshot y recortar operación y tokens asociados a la última entrada.

**Pseudocódigo:**

```text
declarar helper de recorte visual sin lock
declarar helper de anotación modificadora sin lock
declarar helper de recorte lógico-visual sin lock
```

**Relaciones:**

* Se implementa en <a href="#cid-06-09">CID-06-09</a>, <a href="#cid-06-10">CID-06-10</a> y <a href="#cid-06-11">CID-06-11</a>.

---

### <a id="cid-07-26"></a>CID-07-26

**Qué hace:**
Define el estado interno de sincronización de acceso concurrente a la bitácora.

**Cómo funciona:**
Declara una sección crítica mutable y una bandera que indica si esta fue inicializada. Casi todos los métodos públicos de la bitácora dependen de este mecanismo para operar de forma segura.

**Pseudocódigo:**

```text
guardar sección crítica interna
guardar bandera de sincronización iniciada
```

**Relaciones:**

* Se inicializa en <a href="#cid-06-03">CID-06-03</a>.
* Se libera en <a href="#cid-06-04">CID-06-04</a>.
* Protege prácticamente toda la implementación de <a href="#cid-06">CID-06</a>.

---

### <a id="cid-07-27"></a>CID-07-27

**Qué hace:**
Define el estado lógico pendiente de la línea viva con límite máximo y operaciones deshacibles.

**Cómo funciona:**
Declara el máximo de entradas lógicas, el vector de entradas vivas y el vector de operaciones pendientes que permiten deshacer piezas y modificadores.

**Pseudocódigo:**

```text
guardar máximo lógico
guardar lista de entradas pendientes
guardar lista de operaciones pendientes
```

**Relaciones:**

* Usa <a href="#cid-07-20">CID-07-20</a> y <a href="#cid-07-21">CID-07-21</a>.
* Se manipula en <a href="#cid-06-14">CID-06-14</a>, <a href="#cid-06-16">CID-06-16</a>, <a href="#cid-06-17">CID-06-17</a>, <a href="#cid-06-21">CID-06-21</a>, <a href="#cid-06-24">CID-06-24</a>, <a href="#cid-06-25">CID-06-25</a>, <a href="#cid-06-29">CID-06-29</a> y <a href="#cid-06-35">CID-06-35</a>.

---

### <a id="cid-07-28"></a>CID-07-28

**Qué hace:**
Define el estado visual con historial de líneas cerradas y línea actual abierta.

**Cómo funciona:**
Declara el máximo visual, el vector de líneas cerradas y la línea actual viva. Este es el núcleo del plano visual de la bitácora.

**Pseudocódigo:**

```text
guardar máximo visual
guardar historial de líneas cerradas
guardar línea actual abierta
```

**Relaciones:**

* Usa <a href="#cid-07-06">CID-07-06</a>.
* Se manipula en <a href="#cid-06-09">CID-06-09</a>, <a href="#cid-06-15">CID-06-15</a>, <a href="#cid-06-18">CID-06-18</a>, <a href="#cid-06-43">CID-06-43</a>, <a href="#cid-06-44">CID-06-44</a>, <a href="#cid-06-45">CID-06-45</a>, <a href="#cid-06-46">CID-06-46</a>, <a href="#cid-06-48">CID-06-48</a> y <a href="#cid-06-56">CID-06-56</a>.

---

### <a id="cid-07-29"></a>CID-07-29

**Qué hace:**
Define el snapshot de la última línea asentada para permitir su reapertura posterior.

**Cómo funciona:**
Declara una bandera que indica si existe una línea reabrible y tres snapshots: uno visual, uno lógico y uno de operaciones. Este bloque es la base de la funcionalidad de reapertura de la última línea asentada.

**Pseudocódigo:**

```text
guardar bandera de snapshot reabrible
guardar snapshot visual de última línea
guardar snapshot lógico de última línea
guardar snapshot de operaciones de última línea
```

**Relaciones:**

* Usa <a href="#cid-07-06">CID-07-06</a>, <a href="#cid-07-20">CID-07-20</a> y <a href="#cid-07-21">CID-07-21</a>.
* Se rellena en <a href="#cid-06-47">CID-06-47</a>.
* Se consume en <a href="#cid-06-50">CID-06-50</a> hasta <a href="#cid-06-55">CID-06-55</a>.



