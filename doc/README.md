# Documentación técnica — AVR Pocket Programmer

**Asignatura:** Diseño de Circuitos Impresos  
**Institución:** Facultad de Ingeniería — Universidad de Buenos Aires (FIUBA)  
**Docente:** Mg. Ing. Diego Brengi  
**Alumno:** André Paolo Rojas Chacón  
**Proyecto:** Programador USB ISP AVR  
**Referencia:** SparkFun Pocket AVR Programmer v1.5

## 1. Descripción

Este directorio contiene la documentación técnica del Trabajo Práctico Integrador de Diseño de Circuitos Impresos.

El proyecto consiste en el rediseño y mejora del programador SparkFun Pocket AVR Programmer v1.5, utilizando KiCad y aplicando los criterios de diseño, fabricación, ensamblaje, retrabajo y verificación desarrollados durante la asignatura.

## 2. Organización de la documentación

| Archivo o directorio | Contenido |
|---|---|
| `propuesta/` | Propuesta aprobada, esquemático y fotografías del diseño de referencia. |
| `modificaciones.md` | Registro de las modificaciones respecto al diseño original. |
| `BOM.xlsx` | Lista de materiales con valores, fabricantes, números de parte, proveedores, huellas y hojas de datos. |
| `checklist.ods` | Planilla de autorrevisión del diseño proporcionada por la cátedra. |
| `criterios_pcb.md` | Decisiones técnicas de posicionamiento, ruteo, grillas, anchos, separaciones y vías. |
| `fabricantes_pcb.xlsx` | Comparativa de capacidades de fabricación de PCB. |

## 3. Modificaciones principales

El diseño incorpora las siguientes mejoras respecto a la referencia original:

- Conector USB-C.
- Protección ESD mediante USBLC6-2SC6.
- Regulador de alimentación de 3,3 V.
- Buffer 74AHC125 para adaptación de niveles lógicos.
- Selector de tensión del dispositivo objetivo.
- Reorganización del esquemático y actualización de componentes comerciales.
- Incorporación de agujeros de montaje y fiduciales.

## 4. Criterios técnicos

El diseño de la PCB se desarrolla considerando los contenidos de la asignatura y las recomendaciones IPC correspondientes.

Se priorizan:

- Dimensiones y separaciones justificadas.
- Posicionamiento funcional de los componentes.
- Facilidad de ensamblaje, inspección y retrabajo.
- Robustez mecánica.
- Reducción de recorridos eléctricos innecesarios.
- Planos de referencia y retornos de corriente adecuados.
- Verificación ERC y DRC.
- Documentación de las decisiones técnicas.

## 5. Seguimiento y verificaciones

La documentación se actualizará progresivamente mediante commits en GitHub, reflejando las mejoras, correcciones y verificaciones efectivamente realizadas.

Los archivos del diseño electrónico y de la placa PCB se encuentran en el directorio `pcb/` del repositorio.

## 6. Referencias

Diseño original:  
https://github.com/sparkfun/Pocket_AVR_Programmer

La documentación del proyecto reconoce la autoría del diseño de referencia y respetará sus condiciones de licencia.

La implementación y las modificaciones propias se documentan como parte del trabajo académico.
