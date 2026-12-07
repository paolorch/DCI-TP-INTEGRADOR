# Propuesta del Trabajo Práctico Integrador

**Asignatura:** Diseño de Circuitos Impresos  
**Institución:** Facultad de Ingeniería – Universidad de Buenos Aires (FIUBA)  
**Docente:** Mg. Ing. Diego Brengi  
**Alumno:** André Paolo Rojas Chacón  
**Proyecto:** Programador USB ISP AVR  
**Diseño de referencia:** SparkFun Pocket AVR Programmer

## 1. Descripción de la propuesta

El proyecto consiste en la reproducción y mejora del diseño de hardware libre **SparkFun Pocket AVR Programmer**, un programador USB ISP destinado a la programación de microcontroladores AVR.

Se toma como referencia un circuito existente y documentado para desarrollar una nueva PCB en KiCad, aplicando los criterios de diseño, fabricación, ensamblaje, verificación y retrabajo estudiados durante la asignatura.

La propuesta fue presentada y aceptada por el docente.

## 2. Documentación incluida en este directorio

Este directorio contiene la información utilizada para fundamentar y presentar la propuesta del trabajo práctico:

| Archivo | Descripción |
|---|---|
| `original_frontal.jpg` | Fotografía de la cara superior de la PCB SparkFun original. |
| `original_posterior.jpg` | Fotografía de la cara inferior de la PCB SparkFun original. |
| `esquematico_original.pdf` | Circuito esquemático original utilizado como referencia. |
| `README.md` | Descripción de la propuesta, objetivo y fuentes de referencia. |

## 3. Mejoras propuestas

Respecto al diseño original, el proyecto contempla:

1. Sustitución de la interfaz USB original por un conector USB-C.
2. Incorporación de protección contra descargas electrostáticas (ESD) mediante USBLC6-2SC6.
3. Incorporación de alimentación regulada de 3,3 V mediante AP2112K-3.3.
4. Utilización de un buffer 74AHC125 para la adaptación de niveles lógicos.
5. Incorporación de un selector de tensión de alimentación del dispositivo objetivo.
6. Reorganización del esquemático y selección de componentes comerciales y huellas.
7. Incorporación de agujeros de montaje y fiduciales para mejorar la fabricación y el ensamblaje.

## 4. Objetivos de diseño

El trabajo busca obtener una PCB de dos capas, prestando especial atención a:

- Aplicación de criterios IPC estudiados en clase.
- Selección de dimensiones, grillas, separaciones y anchos de pistas justificados.
- Distribución funcional y ordenada de componentes.
- Facilidad de ensamblaje, inspección y retrabajo manual.
- Robustez mecánica y accesibilidad de conectores.
- Verificación ERC y DRC.
- Documentación de las decisiones y revisiones realizadas.

## 5. Fuentes y referencias

**Proyecto original:**  
https://github.com/sparkfun/Pocket_AVR_Programmer

**Fabricante y desarrollador del proyecto de referencia:**  
SparkFun Electronics.

El diseño original se utiliza como referencia para fines académicos. Se reconoce su autoría y se conservarán las atribuciones y condiciones de licencia aplicables.

## 6. Organización del trabajo

Este directorio contiene exclusivamente la documentación de la propuesta inicial.

El esquemático modificado, la PCB desarrollada en KiCad, las listas de componentes, las verificaciones y el registro de las modificaciones se incorporarán en los directorios correspondientes del repositorio del TP integrador.
