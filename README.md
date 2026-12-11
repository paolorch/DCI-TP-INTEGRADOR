# Trabajo Práctico Integrador – Diseño de Circuitos Impresos

**Facultad de Ingeniería – Universidad de Buenos Aires (FIUBA)**

- **Asignatura:** Diseño de Circuitos Impresos (DCI).
- **Docente:** Mg. Ing. Diego Brengi.
- **Alumno:** André Paolo Rojas Chacón.
- **Proyecto:** Programador USB ISP para AVR (SparkFun Pocket AVR Programmer).
- **Cursada:** Octubre – Noviembre – Diciembre de 2026.
- **Herramienta de diseño:** KiCad 10.0.8.

## Descripción del proyecto

Rediseño del SparkFun Pocket AVR Programmer, programador USB ISP para microcontroladores AVR basado en USBtinyISP y compatible con AVRDUDE.

El proyecto incorpora mejoras respecto al diseño original:

- Sustitución del conector mini-USB por USB-C.
- Incorporación de protección ESD mediante USBLC6-2SC6.
- Alimentación seleccionable de 3,3 V y 5 V para el dispositivo a programar.
- Selección preferente de componentes pasivos 0805 para facilitar el montaje y el retrabajo manual.
- Rediseño integral del PCB aplicando criterios de posicionamiento, ruteo, fabricación y dimensionamiento basados en las recomendaciones IPC desarrolladas durante la cursada.

## Estructura del repositorio

| Directorio | Contenido |
|---|---|
| [doc/](doc/) | Documentación técnica, propuesta original, modificaciones, criterios de diseño y checklist de autorrevisión. |
| [info/](info/) | Hojas de datos de los principales componentes electrónicos. |
| [pcb/](pcb/) | Proyecto KiCad, esquemático, circuito impreso, reglas de diseño personalizadas y lista de materiales (BOM). |

## Licencia

Trabajo derivado del SparkFun Pocket AVR Programmer, cuyo diseño original corresponde a Limor Fried y Nathan Seidle.

Distribuido bajo la licencia **Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0)**.

Consultar el archivo [LICENSE](LICENSE) y los [términos de la licencia](https://creativecommons.org/licenses/by-sa/3.0/).

## Referencias del diseño original

- [SparkFun Pocket AVR Programmer](https://www.sparkfun.com/pocket-avr-programmer.html)
- [Esquemático original – Versión 1.5](https://cdn.sparkfun.com/assets/e/b/5/7/2/AVR-Pocket-Programmer-v15.pdf)
- [Repositorio original de SparkFun](https://github.com/sparkfun/Pocket_AVR_Programmer)
