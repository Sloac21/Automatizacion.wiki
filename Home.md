# Proyecto de Automatización Industrial – Monitoreo de Niveles en Tanques de Líquidos Químicos

## 🎯 Objetivo del Proyecto

Para este ejercicio los objetivos son diseñar, implementar y validar un sistema de automatizacion industrial, el cual se encarga del monitoreo de niveles  de liquido quimico en un tanque.

En particular se busca:

* Comprender el papel de un HMI o mayor mente conocido como un Human-Machine-Interface para la supervision de procesos.

* Implementar logica de control en CODESYS utilizando diagramas Ladder.

* Validar la solucion mediante OPENPLC utilizando hardware real(Arduino, LEDS y Actuadores).

* Documentar y presentar el proceso del ejercicio.

## 📘 Descripción General  
El ejercicio consiste en el desarrollo de un sistema de control indstrial el cual nos permita monitorar y actuar directamente en el nivel de un tanque quimico.

Este se divide en cuatro fases principales

1. Diseñar e implementa un HMI en CODESYS, con el fin de visualizar los estados del tanque y la generacion de sus respectivas alarmas.

2. Validar el HMI utilizando la heramienta PLC con hardware real, asegurando que la logica implementada responde adecuandamente con los lineamientos y las entradas y salidas seleccionadas.

3. Elaborar un reporte tecnico en una WIKI conm diagramas, tablas y explicaciones.

4. Presentar un video explicativo mostrando la solucion en funcionamiento.

Con el fin de integrar teoira y practica, permitiendo que los estudiantes logren comprender como la autamtizacion industrial se aplica a un entorno simulado y fisico.

## 🧩 Arquitectura

La arquitectura utilizada combina herramientas de software y hardware:

* CODESYS → Para el diseño de la interfaz HMI y la lógica en Ladder.

* OPENPLC → Como plataforma de validación y ejecución del programa en un PLC abierto.

* Hardware real → Para simular el tanque, con entradas digitales y salidas digitales.

* Wiki en GitHub → Para documentar todo el proceso de diseño, pruebas y resultados.

El flujo de trabajo se puede ver de la siguiente manera:

CODESYS (diseño y simulación) → OPENPLC (ejecución) → Hardware real (pruebas físicas).


## 📂 Contenido de la Wiki  
- [Task 1: HMI en CODESYS](Task1_HMI)  
- [Task 2: Validación en OPENPLC](Task2_OPENPLC)  
- [Task 3: Montaje Hardware](Task3_Hardware)  
- [Task 4: Video Demostrativo](Task4_Video)  
- [Conclusiones](Conclusiones)