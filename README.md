# Felipe García Espinosa

Este espacio reúne códigos y planillas que me han sido útiles y que sigo utilizando en el desarrollo de proyectos de ingeniería hidráulica. La idea es facilitar el acceso a cada recurso mediante enlaces y acompañarlo con una explicación de su propósito y uso.

## Sobre mí

Ingeniero Civil Hidráulico (USM) con diplomado en Modelación Hidrológica de Cuencas (UChile) y Diplomado en Data Science (UDD). Profesional enfocado en la resolución técnica de problemas de ingeniería, proactivo y comprometido con la organización a la cual pertenezco. Ingeniero que busca la resolución eficiente de los problemas de ingeniería, facilitando el flujo de trabajo mediante códigos y planillas automatizadas, priorizando la legibilidad y el orden. Cuenta con experiencia profesional en el desarrollo de estudios de hidrología y cambio climático, diseño de obras hidráulicas y confección/revisión de modelos de balances de agua.

## Contacto

Puedes escribirme a [felipegarcia.esp@gmail.com](mailto:felipegarcia.esp@gmail.com) o encontrarme en [LinkedIn](https://linkedin.com/in/felipegarciaesp).

## Códigos y planillas

En esta sección reúno códigos y planillas que utilizo en el desarrollo de proyectos de ingeniería hidráulica, con enlaces y una breve explicación de cada recurso.

### Extracción y procesamiento de datos meteorológicos, fluviométricos y otros

En esta sección dejo 3 códigos que automatizan el proceso de descarga y agregación temporal de datos descargados desde la [plataforma nueva de la DGA](https://mapas2.mop.gob.cl/).

#### [1) Código para la extracción de datos de estaciones DGA](https://github.com/felipegarciaesp/Datos_DGA)

Este código automatiza la extracción de datos de estaciones de la DGA a partir de archivos `.txt` descargados desde la plataforma DGA.

#### [2) Código para el procesamiento de datos de estaciones DGA](https://github.com/felipegarciaesp/Procesamiento_DGA)

Este código automatiza el procesamiento de datos de las estaciones DGA descargadas con el código anterior. Toma los datos diarios descargados y los agrega a nivel mensual y anual, además de mostrar tablas de disponibilidad de datos y resumen de cada estación.

### Productos grillados

#### [Código para extraer datos del producto grillado CR2MET](https://github.com/felipegarciaesp/Extraer_CR2MET_punto)

Este código permite extraer datos del producto grillado CR2MET a partir de las coordenadas de un punto.

### Cálculo de caudales máximos

#### [Planilla para el cálculo del Método Racional](https://github.com/felipegarciaesp/Metodo_Racional)

Planilla para estimar el caudal máximo de escorrentía mediante el Método Racional, a partir del área de la cuenca, la intensidad de la lluvia y el coeficiente de escorrentía.

#### [Código para determinar el Hidrograma Unitario Sintético del SCS](https://github.com/felipegarciaesp/HU_SCS)

Este código permite construir el Hidrograma Unitario Sintético del Soil Conservation Service (SCS) para representar la respuesta de una cuenca ante una lluvia efectiva.

### Procesamiento de cuencas

#### [Código para cortar una cuenca por elevaciones](https://github.com/felipegarciaesp/cortar_raster_LN)

Código para cortar el archivo shape correspondiente a una cuenca en distintas elevaciones. Muy útil si se quiere tener un shape de una cuenca para cada elevación de línea de nieves que se tenga o que se requiera analizar.
