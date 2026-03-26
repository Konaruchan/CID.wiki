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

* <a href="#cid-01-01">CID-01-01</a> — Inclusión de cabeceras estándar y del sistema necesarias para el arranque del motor.
* <a href="#cid-01-02">CID-01-02</a> — Inclusión de módulos principales enlazados desde el punto de entrada del motor CID.
* <a href="#cid-01-03">CID-01-03</a> — Identificadores de hotkeys globales para salir del motor y alternar el modo CID.
* <a href="#cid-01-04">CID-01-04</a> — Envía una línea de texto al depurador de Windows para registrar actividad interna.
* <a href="#cid-01-05">CID-01-05</a> — Comprueba si una ruta apunta a un archivo existente y descarta directorios.
* <a href="#cid-01-06">CID-01-06</a> — Obtiene el directorio donde se encuentra el ejecutable actual del motor.
* <a href="#cid-01-07">CID-01-07</a> — Une dos fragmentos de ruta garantizando un separador válido entre ambos.
* <a href="#cid-01-08">CID-01-08</a> — Resuelve la ruta del diccionario base <code>cid0.cid</code> y devuelve también el trazado probado.
* <a href="#cid-01-09">CID-01-09</a> — Resuelve la ruta del archivo de layout visual del teclado CID.
* <a href="#cid-01-10">CID-01-10</a> — Resuelve la ruta del archivo de calibración persistente del teclado CID.
* <a href="#cid-01-11">CID-01-11</a> — Ejecuta la limpieza de emergencia deteniendo módulos activos y liberando hotkeys registradas.
* <a href="#cid-01-12">CID-01-12</a> — Inicia el motor CID, valida recursos base, arranca módulos y mantiene el bucle principal.
* <a href="#cid-01-13">CID-01-13</a> — Registra en depuración el arranque del motor y sus hotkeys principales.
* <a href="#cid-01-14">CID-01-14</a> — Registra la hotkey global de salida y avisa si no se puede reservar.
* <a href="#cid-01-15">CID-01-15</a> — Registra la hotkey global de cambio de modo y avisa si no se puede reservar.
* <a href="#cid-01-16">CID-01-16</a> — Inicia la superposición visual principal y aborta si no puede arrancar.
* <a href="#cid-01-17">CID-01-17</a> — Inicia el panel contextual de texto y revierte la superposición si falla.
* <a href="#cid-01-18">CID-01-18</a> — Inicializa el estado visual base de la superposición según el modo activo actual.
* <a href="#cid-01-19">CID-01-19</a> — Resuelve las rutas de layout visual y calibración necesarias para el sistema de teclado.
* <a href="#cid-01-20">CID-01-20</a> — Verifica que exista el layout visual del teclado antes de continuar con setup o calibración.
* <a href="#cid-01-21">CID-01-21</a> — Registra la ruta detectada del layout visual del teclado.
* <a href="#cid-01-22">CID-01-22</a> — Ejecuta el setup de teclado si aún no existe un archivo de calibración persistido.
* <a href="#cid-01-23">CID-01-23</a> — Carga la calibración de teclado desde disco y aborta si el archivo es inválido o inaccesible.
* <a href="#cid-01-24">CID-01-24</a> — Registra la ruta desde la que se cargó correctamente la calibración del teclado.
* <a href="#cid-01-25">CID-01-25</a> — Construye la bitácora principal y ajusta sus límites de historial y líneas visibles.
* <a href="#cid-01-26">CID-01-26</a> — Sincroniza la superposición con el estado visual inicial vacío de la bitácora.
* <a href="#cid-01-27">CID-01-27</a> — Resuelve la ruta del diccionario base <code>cid0.cid</code> y guarda el trazado probado.
* <a href="#cid-01-28">CID-01-28</a> — Aborta el arranque si no se localiza el diccionario base requerido por el motor.
* <a href="#cid-01-29">CID-01-29</a> — Registra la ruta válida encontrada para el diccionario base del sistema.
* <a href="#cid-01-30">CID-01-30</a> — Instancia el diccionario CID y prepara el buffer de error de carga.
* <a href="#cid-01-31">CID-01-31</a> — Carga el diccionario base desde archivo y aborta si el contenido no es válido.
* <a href="#cid-01-32">CID-01-32</a> — Inicia el gestor de asentado con retardo base y acceso a la bitácora principal.
* <a href="#cid-01-33">CID-01-33</a> — Inicia el detector de acordes con su ventana temporal de reconocimiento.
* <a href="#cid-01-34">CID-01-34</a> — Conecta la bitácora, el diccionario y el callback de teclado al flujo del motor.
* <a href="#cid-01-35">CID-01-35</a> — Inicia el módulo de teclado CID y aborta si no puede enganchar la captura de entrada.
* <a href="#cid-01-36">CID-01-36</a> — Declara la estructura de mensajes usada por el bucle principal de Windows.
* <a href="#cid-01-37">CID-01-37</a> — Mantiene el bucle de mensajes del proceso mientras el sistema siga activo.
* <a href="#cid-01-38">CID-01-38</a> — Filtra y procesa las hotkeys globales registradas por el motor.
* <a href="#cid-01-39">CID-01-39</a> — Finaliza el bucle principal cuando se activa la hotkey global de salida.
* <a href="#cid-01-40">CID-01-40</a> — Alterna entre modo CID y QWERTY y actualiza la superposición visual.
* <a href="#cid-01-41">CID-01-41</a> — Reenvía al sistema los mensajes que no fueron consumidos por las hotkeys del motor.
* <a href="#cid-01-42">CID-01-42</a> — Detiene de forma ordenada todos los módulos activos al salir del bucle principal.
* <a href="#cid-01-43">CID-01-43</a> — Libera las hotkeys globales que hubieran sido registradas con éxito.
* <a href="#cid-01-44">CID-01-44</a> — Registra el cierre normal del motor y devuelve código de salida correcto.

---

### <a id="cid-01-01"></a>CID-01-01 — Inclusión de cabeceras estándar y del sistema necesarias para el arranque del motor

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

### <a id="cid-01-02"></a>CID-01-02 — Inclusión de módulos principales enlazados desde el punto de entrada del motor CID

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

### <a id="cid-01-03"></a>CID-01-03 — Identificadores de hotkeys globales para salir del motor y alternar el modo CID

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

### <a id="cid-01-04"></a>CID-01-04 — Envía una línea de texto al depurador de Windows para registrar actividad interna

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

### <a id="cid-01-05"></a>CID-01-05 — Comprueba si una ruta apunta a un archivo existente y descarta directorios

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

### <a id="cid-01-06"></a>CID-01-06 — Obtiene el directorio donde se encuentra el ejecutable actual del motor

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

### <a id="cid-01-07"></a>CID-01-07 — Une dos fragmentos de ruta garantizando un separador válido entre ambos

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

### <a id="cid-01-08"></a>CID-01-08 — Resuelve la ruta del diccionario base `cid0.cid` y devuelve también el trazado probado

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

### <a id="cid-01-09"></a>CID-01-09 — Resuelve la ruta del archivo de layout visual del teclado CID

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

### <a id="cid-01-10"></a>CID-01-10 — Resuelve la ruta del archivo de calibración persistente del teclado CID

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

### <a id="cid-01-11"></a>CID-01-11 — Ejecuta la limpieza de emergencia deteniendo módulos activos y liberando hotkeys registradas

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

### <a id="cid-01-12"></a>CID-01-12 — Inicia el motor CID, valida recursos base, arranca módulos y mantiene el bucle principal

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

### <a id="cid-01-13"></a>CID-01-13 — Registra en depuración el arranque del motor y sus hotkeys principales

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

### <a id="cid-01-14"></a>CID-01-14 — Registra la hotkey global de salida y avisa si no se puede reservar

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

### <a id="cid-01-15"></a>CID-01-15 — Registra la hotkey global de cambio de modo y avisa si no se puede reservar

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

### <a id="cid-01-16"></a>CID-01-16 — Inicia la superposición visual principal y aborta si no puede arrancar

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

### <a id="cid-01-17"></a>CID-01-17 — Inicia el panel contextual de texto y revierte la superposición si falla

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

### <a id="cid-01-18"></a>CID-01-18 — Inicializa el estado visual base de la superposición según el modo activo actual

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

### <a id="cid-01-19"></a>CID-01-19 — Resuelve las rutas de layout visual y calibración necesarias para el sistema de teclado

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

### <a id="cid-01-20"></a>CID-01-20 — Verifica que exista el layout visual del teclado antes de continuar con setup o calibración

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

### <a id="cid-01-21"></a>CID-01-21 — Registra la ruta detectada del layout visual del teclado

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

### <a id="cid-01-22"></a>CID-01-22 — Ejecuta el setup de teclado si aún no existe un archivo de calibración persistido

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

### <a id="cid-01-23"></a>CID-01-23 — Carga la calibración de teclado desde disco y aborta si el archivo es inválido o inaccesible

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

### <a id="cid-01-24"></a>CID-01-24 — Registra la ruta desde la que se cargó correctamente la calibración del teclado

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

### <a id="cid-01-25"></a>CID-01-25 — Construye la bitácora principal y ajusta sus límites de historial y líneas visibles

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

### <a id="cid-01-26"></a>CID-01-26 — Sincroniza la superposición con el estado visual inicial vacío de la bitácora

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

### <a id="cid-01-27"></a>CID-01-27 — Resuelve la ruta del diccionario base `cid0.cid` y guarda el trazado probado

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

### <a id="cid-01-28"></a>CID-01-28 — Aborta el arranque si no se localiza el diccionario base requerido por el motor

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

### <a id="cid-01-29"></a>CID-01-29 — Registra la ruta válida encontrada para el diccionario base del sistema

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

### <a id="cid-01-30"></a>CID-01-30 — Instancia el diccionario CID y prepara el buffer de error de carga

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

### <a id="cid-01-31"></a>CID-01-31 — Carga el diccionario base desde archivo y aborta si el contenido no es válido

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

### <a id="cid-01-32"></a>CID-01-32 — Inicia el gestor de asentado con retardo base y acceso a la bitácora principal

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

### <a id="cid-01-33"></a>CID-01-33 — Inicia el detector de acordes con su ventana temporal de reconocimiento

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

### <a id="cid-01-34"></a>CID-01-34 — Conecta la bitácora, el diccionario y el callback de teclado al flujo del motor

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

* Usa la bitácora de <a href="#cid-01-25">CID-01-25</a> y el diccionario de <a href="#cid-01-30">CID-01-31</a>.
* Llama a funciones de <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/bitacora_cid.h"><code>bitacora_cid.h</code></a>, <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/diccionario_cid.h"><code>diccionario_cid.h</code></a> y <a href="https://github.com/Konaruchan/CID/tree/main/Motor_CID/teclado_cid.h"><code>teclado_cid.h</code></a>.
* Precede a <a href="#cid-01-35">CID-01-35</a>.

---

### <a id="cid-01-35"></a>CID-01-35 — Inicia el módulo de teclado CID y aborta si no puede enganchar la captura de entrada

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

### <a id="cid-01-36"></a>CID-01-36 — Declara la estructura de mensajes usada por el bucle principal de Windows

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

### <a id="cid-01-37"></a>CID-01-37 — Mantiene el bucle de mensajes del proceso mientras el sistema siga activo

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

### <a id="cid-01-38"></a>CID-01-38 — Filtra y procesa las hotkeys globales registradas por el motor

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

### <a id="cid-01-39"></a>CID-01-39 — Finaliza el bucle principal cuando se activa la hotkey global de salida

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

### <a id="cid-01-40"></a>CID-01-40 — Alterna entre modo CID y QWERTY y actualiza la superposición visual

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

### <a id="cid-01-41"></a>CID-01-41 — Reenvía al sistema los mensajes que no fueron consumidos por las hotkeys del motor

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

### <a id="cid-01-42"></a>CID-01-42 — Detiene de forma ordenada todos los módulos activos al salir del bucle principal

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

### <a id="cid-01-43"></a>CID-01-43 — Libera las hotkeys globales que hubieran sido registradas con éxito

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

### <a id="cid-01-44"></a>CID-01-44 — Registra el cierre normal del motor y devuelve código de salida correcto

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

