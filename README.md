## Trabajo práctico INTEGRADOR de la asignatura DCI ##
Este repositorio contiene el trabajo práctico final para la asignatura de Diseño de Circuitos Impresos de la carrera de posgrado de FIUBA.

* Autor: ANDRE PAOLO ROJAS CHACON
* Título corto del trabajo: Programador USB ISP para AVR (SparkFun Pocket AVR Programmer)
* Descripción: Réplica mejorada del SparkFun Pocket AVR Programmer, un programador USB ISP para microcontroladores AVR (firmware USBtinyISP, compatible con AVRDUDE). La placa recibe el firmware desde la PC por USB y lo graba en el microcontrolador destino a través del conector ISP de 10 pines. Mejoras respecto al diseño original:
  * Reemplazo del conector mini-USB por USB-C.
  * Protección ESD en el puerto USB (USBLC6-2SC6).
  * Compatibilidad con microcontroladores AVR de 3,3 V y 5 V (buffer 74AHC125, regulador de 3,3 V y jumper selector de tensión del target).
  * Componentes pasivos 0805 para facilitar el montaje y el retrabajo.
* Cursada: OCT-NOV-DIC 2026

## Licencia de este trabajo ##
Diseño derivado del SparkFun Pocket AVR Programmer (diseño original: Limor Fried / N. Seidle), distribuido bajo la licencia de hardware abierto **Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)**, la misma del diseño original. Ver el archivo `LICENSE` en el directorio raíz.
https://creativecommons.org/licenses/by-sa/3.0/

## Estructura del repositorio ##

* **doc**: documentación propia.
  * `propuesta/`: información presentada para la aprobación del TP (fotos de la placa original, enlaces y esquemático de referencia).
  * `CAMBIOS_ESQUEMATICO.md`: detalle de las mejoras y correcciones respecto al diseño original.
  * `checklist_esquematico.xlsx`: planilla de autorrevisión del esquemático.
* **info**: hojas de datos de los componentes principales (ATtiny2313, 74AHC125, USBLC6-2SC6, AP2112K-3.3 y conector USB-C).
* **pcb**: proyecto KiCad (esquemático y PCB).

## Referencias ##
* Producto original: https://www.sparkfun.com/pocket-avr-programmer.html
* Esquemático original: https://cdn.sparkfun.com/assets/e/b/5/7/2/AVR-Pocket-Programmer-v15.pdf
* Archivos de diseño originales: https://github.com/sparkfun/Pocket_AVR_Programmer
