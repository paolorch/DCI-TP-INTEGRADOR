# Documentación técnica y evolución del diseño

**Proyecto:** AVR Pocket Programmer — Versión modificada  
**Curso:** Diseño de Circuitos Impresos — FIUBA

## 1. Objetivo de esta documentación

Este directorio registra las modificaciones realizadas al diseño de referencia SparkFun Pocket AVR Programmer, las decisiones técnicas adoptadas durante el desarrollo y las verificaciones correspondientes.

El propósito es documentar la evolución del proyecto y demostrar la aplicación de los criterios de diseño de PCB estudiados durante la asignatura.

La propuesta original y sus archivos de referencia se encuentran en [`propuesta/`](propuesta/).

## 2. Modificaciones respecto al diseño original

El esquemático fue rediseñado parcialmente en KiCad, conservando la función principal del programador AVR e incorporando las siguientes mejoras:

| Modificación | Implementación | Justificación |
|---|---|---|
| Interfaz USB | Sustitución por USB-C | Actualización del conector y mejora de su disponibilidad comercial. |
| Protección ESD | Incorporación del USBLC6-2SC6 | Protección de las líneas de datos USB frente a descargas electrostáticas. |
| Alimentación de 3,3 V | Regulador AP2112K-3.3 | Incorporación de una fuente adicional para dispositivos objetivo compatibles. |
| Adaptación de niveles | Buffer SN74AHC125 | Permitir señales de programación referenciadas a la tensión TVCC. |
| Selección de alimentación | Jumper de selección | Selección de 5 V, 3,3 V o alimentación externa del dispositivo objetivo. |
| Organización del esquemático | Reordenamiento de pines y conexiones | Mejorar la lectura y la identificación de los bloques funcionales. |
| Diseño mecánico | Cuatro agujeros de montaje y tres fiduciales | Facilitar fijación, posicionamiento y procesos de ensamblaje. |

Las modificaciones se documentarán con mayor detalle en `modificaciones.md`, diferenciando las implementaciones de las verificaciones pendientes.

## 3. Documentación del proyecto

| Archivo o directorio | Contenido |
|---|---|
| [`propuesta/`](propuesta/) | Documentación del módulo original y propuesta aprobada. |
| `modificaciones.md` | Descripción técnica detallada de las modificaciones realizadas. |
| `BOM.xlsx` | Lista de materiales con fabricantes, MPN, códigos de proveedores, huellas y datasheets. |
| `checklist.ods` | Autorrevisión del esquemático y PCB según la planilla proporcionada por el docente. |
| `criterios_pcb.md` | Justificación de reglas de diseño, posicionamiento, ruteo y verificación. |
| `fabricantes_pcb.xlsx` | Comparación de capacidades de fabricación y restricciones aplicadas. |

Los documentos se incorporarán y actualizarán progresivamente durante el desarrollo.

## 4. Criterios de diseño y verificación

La nueva PCB se desarrolla en KiCad con especial atención a:

- **Fabricabilidad:** elección de reglas de diseño compatibles con los proveedores evaluados y márgenes superiores a los límites mínimos cuando sea posible.
- **Posicionamiento:** agrupación por bloques funcionales, reducción de recorridos y accesibilidad de conectores.
- **Ensamblaje y retrabajo:** preferencia por componentes 0805 o mayores y espacios adecuados para manipulación y sustitución.
- **Ruteo:** dimensionamiento de pistas según corriente, separación entre redes y continuidad de los caminos de retorno.
- **Robustez:** fijaciones mecánicas, fiduciales y protección de las interfaces.
- **Verificación:** comprobaciones ERC y DRC, inspección tridimensional y autorrevisión documentada.

Los criterios aplicados se basan en los contenidos del curso y en las recomendaciones IPC pertinentes. Los parámetros concretos y su justificación se registrarán en `criterios_pcb.md`.

## 5. Registro de evolución

| Etapa | Estado |
|---|---|
| Selección y aprobación del proyecto | Completada |
| Rediseño y exposición del esquemático | Completada |
| Incorporación de mejoras eléctricas | Implementadas en el esquemático; validación funcional pendiente |
| Asignación de huellas | Completada inicialmente; validación comercial pendiente |
| Identificación de componentes y BOM | En revisión |
| Posicionamiento y ruteo del PCB | En desarrollo |
| DRC, vista 3D y checklist final | Pendientes |

Los cambios realizados se registrarán mediante commits en GitHub para conservar la trazabilidad del desarrollo.

## 6. Referencia del proyecto

**Diseño de referencia:** SparkFun Pocket AVR Programmer
https://github.com/sparkfun/Pocket_AVR_Programmer

El proyecto reconoce la autoría del diseño original. Las modificaciones propias se documentan como parte del Trabajo Práctico Integrador.
