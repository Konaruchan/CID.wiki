## Introducción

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

La parte `XX` identifica un archivo del proyecto dentro del mapa general de equivalencias. La parte `YY` identifica un bloque lógico concreto dentro de ese archivo, siguiendo el orden vertical de aparición de arriba abajo. De este modo, una referencia como `CID-12-49` no señala una línea exacta, sino un bloque reconocible y documentado dentro de la página correspondiente a [CID-12 — `superposicion_cid.cpp`](CID-12---superposicion_cid.cpp).

Este sistema se usa tanto en la wiki como en el desarrollo diario del proyecto. Las referencias `CID-XX` y `CID-XX-YY` pueden aparecer en documentación, issues, notas técnicas, revisiones o discusiones internas. Su función es permitir que cualquier parte importante del código pueda señalarse de forma uniforme y estable.

La navegación no depende únicamente de la nomenclatura CID. En la wiki se puede acceder tanto por el identificador documental como por el nombre real del archivo. Por esa razón, nombres como [`main.cpp`](CID-01---main.cpp), [`superposicion_cid.cpp`](CID-12---superposicion_cid.cpp) o [`mapa_teclas_cid.h`](CID-25---mapa_teclas_cid.h) remiten a las mismas páginas que sus equivalentes [CID-01](CID-01---main.cpp), [CID-12](CID-12---superposicion_cid.cpp) o [CID-25](CID-25---mapa_teclas_cid.h).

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
