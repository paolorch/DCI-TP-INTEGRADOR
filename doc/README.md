# Documentación del diseño

## 1. Descripción

El presente trabajo consiste en la réplica y adaptación del Pocket AVR Programmer v1.5 de SparkFun, un programador de microcontroladores AVR mediante interfaz USB y programación ISP.

El diseño se ha desarrollado de manera nativa en KiCad, aplicando los conceptos y buenas prácticas estudiados en la asignatura Diseño de Circuitos Impresos de FIUBA.

## 2. Modificaciones respecto al diseño original

| Modificación | Justificación |
|---|---|
| Incorporación de un conector USB-C | Actualizar la interfaz de conexión USB del programador. |
| Protección ESD mediante USBLC6-2SC6 | Incorporar protección frente a descargas electrostáticas en las líneas de datos USB. |
| Regulación de tensión a 3,3 V | Incorporar una alternativa de alimentación para dispositivos objetivo de 3,3 V. |
| Adaptación de la etapa de programación ISP | Permitir la selección de la tensión de trabajo del dispositivo objetivo, cuya compatibilidad deberá verificarse. |
| Agujeros de montaje | Facilitar la sujeción mecánica de la placa. |
| Fiduciales | Incorporar referencias para el posicionamiento durante el ensamblaje automatizado. |
| Selección de componentes pasivos 0805 | Favorecer el ensamblaje manual y el retrabajo del prototipo. |

## 3. Revisión del esquemático

A partir de las observaciones realizadas durante la exposición del esquemático, se reorganizaron las conexiones entre los bloques funcionales, priorizando la representación explícita de las señales USB y de programación ISP.

Se modificó la disposición gráfica de los pines de determinados símbolos para mejorar la lectura del circuito, manteniendo su correspondencia con los encapsulados físicos.

Asimismo, se realizó la asociación de huellas y se trabajó en la identificación comercial de los componentes.

## 4. Criterios de diseño del PCB

Se plantea un circuito impreso de doble faz, tomando como referencia la disposición del módulo original y aplicando los criterios de posicionamiento, ruteo, manufacturabilidad y retrabajo estudiados durante el curso.

Durante el desarrollo del PCB se documentarán los siguientes parámetros:

- Grillas de posicionamiento y ruteo.
- Reglas y capacidades de fabricación.
- Separación entre conductores.
- Anchos de pistas y dimensiones de vías.
- Distribución de componentes.
- Rellenos de cobre y alivios térmicos.
- Dimensiones y terminación superficial de la placa.

## 5. Autorrevisión

La verificación del diseño se realizará utilizando la planilla de autorrevisión proporcionada por la cátedra, complementada mediante los controles ERC y DRC de KiCad y la inspección del modelo tridimensional.

## 6. Estado del desarrollo

El esquemático y la asociación de huellas se encuentran desarrollados. El posicionamiento, ruteo y verificación final del circuito impreso se encuentran en proceso.

## 7. Diseño de referencia y licencia

El proyecto se basa en el [Pocket AVR Programmer de SparkFun](https://github.com/sparkfun/Pocket_AVR_Programmer), cuyo hardware se publica bajo licencia Creative Commons Attribution-ShareAlike 3.0.

La información correspondiente a la propuesta y al diseño original se encuentra en el directorio `propuesta`.
