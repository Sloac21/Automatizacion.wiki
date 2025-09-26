# 🛠️ Task 3: Implementacion Hardware Real

Una vez validado el programa en OPENPLC, el siguiente paso fue llevarlo al hardware. Gracias a la configuración previa de entradas y salidas digitales en el PLC virtual, fue posible generar el programa final para ser ejecutado directamente en un Arduino Uno.

El proceso inició seleccionando el tipo de hardware en el entorno de OPENPLC, especificando en nuestro caso la opción boardtype = Arduino Uno, además de configurar el puerto de comunicación (COM port) al cual se encontraba conectado el dispositivo. Tras esto, el programa de control en Ladder se transfirió al Arduino, convirtiéndolo en un pequeño PLC capaz de ejecutar la lógica diseñada.

Para las pruebas físicas se utilizó un DIP switch de 4 posiciones, donde tres de las entradas simularon los sensores de nivel del tanque (B1, B2 y B3) y la cuarta entrada correspondió al botón de arranque/parada (Start). De esta forma, al mover cada interruptor del DIP switch se generaban las señales digitales que alimentaban el programa en el Arduino, junto a las conexiones entre el dipswtich y las entradas del arduino se utilizaron resistencias de pull down para asegurar el 0 logico.

En cuanto a las salidas, se conectaron LEDs para las alarmas e indicadores H1–H5. Cada LED representaba un estado del tanque o una condición de error:

H1–H4: niveles y transiciones válidas del tanque.

H5: alarma en caso de lecturas incoherentes de los sensores.

Con esta implementación, el Arduino ejecutó el programa como si fuera un PLC real: al variar los interruptores del DIP switch, las salidas respondían de acuerdo a la lógica definida en el Ladder, encendiendo los LEDs correctos según el estado del tanque o activando la alarma cuando se detectaban combinaciones inválidas.

Esta etapa permitió comprobar que el sistema no solo funcionaba en simulación y en el entorno de OPENPLC, sino también en condiciones físicas reales, lo que asegura su aplicabilidad práctica en un escenario industrial a pequeña escala.

## 📑 Evidencias  
- Montaje Arduino y Hardware
![alt](https://github.com/Sloac21/Automatizacion/blob/df34893234b72a6939a69971a008afc715321816/Hardware_1.jpeg)
![alt](https://github.com/Sloac21/Automatizacion/blob/df34893234b72a6939a69971a008afc715321816/Hardware_2.jpeg)
![alt](https://github.com/Sloac21/Automatizacion/blob/df34893234b72a6939a69971a008afc715321816/Hardware_3.jpeg)
