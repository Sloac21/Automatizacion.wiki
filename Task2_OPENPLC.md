# Task 2: Validación en OPENPLC

## ⚡ Introducción a OPENPLC  
OPENPLC es un entorno de control de código abierto que permite programar y ejecutar proyectos de automatización industrial siguiendo el estándar IEC 61131-3 [^1].

Una de sus principales ventajas es que puede correr en diferentes dispositivos, desde un computador hasta un microcontrolador como Arduino. Gracias a esto, se convierte en una excelente herramienta para validar programas desarrollados en entornos de simulación (como CODESYS) y luego llevarlos a la práctica con hardware real.

En este ejercicio, OPENPLC se utilizp como puente entre la lógica implementada en el diagrama Ladder y la ejecucion sobre un dispositivo fisico, permitiendo comprobar que las condiciones del sistema (niveles del tanque y alarmas) respondieran igual tanto en simulación como en ejecución real.

## ⚙️ Qué se hizo

El primer paso replicar nuestra logica ladder en OPENPLC EDITOR adaptandolo para ser reconocida por OPENPLC. Para luego poder hacer la configuraron de las entradas y salidas digitales.

Entradas digitales: sensores de nivel B1, B2, B3 y el Switch Start/Stop (Teniendo en cuenta que la implementacion fisica se va a trabajar con dipswitch entonces el prendido y apagado se manejara en forma de swtich).

Salidas digitales: indicadores H1, H2, H3, H4 y la alarma H5.

Una vez hecho el mapeo, se ejecutó el programa en el runtime de OPENPLC, lo que permitió verificar en el propio software que el diagrama Ladder respondía como se esperaba. Cada transición de sensores encendía la salida correspondiente y, en caso de lecturas imposibles, la alarma bloqueaba el resto de estados.

El siguiente paso fue preparar el sistema para validarlo en un Arduino, cargando el firmware de OPENPLC y asociando cada entrada y salida a un pin físico. De este modo, los sensores (conmutadores o pulsadores en la práctica) quedaron conectados a las entradas digitales, mientras que las salidas se vincularon a LEDs que simulaban las alarmas e indicadores.

Para preparar el Arduino como controlador, se utilizó el firmware de OPENPLC que convierte sus pines en entradas (%IX) y salidas (%QX). Con esta asignación, los sensores de nivel y botones se conectaron como entradas digitales, mientras que los LEDs de prueba representaron las salidas (indicadores de estado y alarma). Es importante mencionar que se debio configurar uno de los pines analogicos como pin digital (correspondiente a %QX0.4) ya que la cantidad de pines digitales en el Arduino UNO eran insuficientes.

| Señal | Dirección | Tipo  | Descripción                       |
|------:|:---------:|:-----:|-----------------------------------|
| B1    |  %IX0.0   | BOOL  | Sensor nivel bajo                 |
| B2    |  %IX0.1   | BOOL  | Sensor nivel medio                |
| B3    |  %IX0.2   | BOOL  | Sensor nivel alto                 |
| Start |  %IX0.3   | BOOL  | Switch de arranque/parada         |
| H1    |  %QX0.0   | BOOL  | Indicador / salida 1              |
| H2    |  %QX0.1   | BOOL  | Indicador / salida 2              |
| H3    |  %QX0.2   | BOOL  | Indicador / salida 3              |
| H4    |  %QX0.3   | BOOL  | Indicador / salida 4              |
| H5    |  %QX0.4   | BOOL  | Alarma por lecturas inválidas     |
| Power |   —       | BOOL  | Habilitación general              |

Este direccionamiento se configuró en el archivo de mapeo de OPENPLC, lo que permitió que cada sensor conectado al Arduino se leyera como una entrada digital (%IX), y que los LEDs asociados a las salidas se controlaran como salidas digitales (%QX).

## 📑 Evidencias  
- Logica Ladder y Enrutamiento
![alt](https://github.com/Sloac21/Automatizacion/blob/df34893234b72a6939a69971a008afc715321816/Open_PLC.jpeg)

[^1]: Autonomy Logic. *OpenPLC Project*. Recuperado de: [https://autonomylogic.com](https://autonomylogic.com).
