# Task 1: Diseño e Implementación de HMI en CODESYS  

## 🔍 Introducción al HMI
Un Human-Machine Interface (HMI) es la interfaz gráfica que permite la comunicación entre el operador y el sistema de control industrial. A través del HMI, el usuario puede visualizar el estado del proceso, recibir alertas y ejecutar acciones sobre los actuadores.

En este ejercicio, el HMI tiene como funciones principales:

* Monitorear el nivel de líquido dentro de un tanque químico.

* Mostrar en tiempo real la información proveniente de los sensores de nivel.

* Indicar el estado de las bombas.

* Generar alarmas visuales en situaciones anormales (sobrellenado, vacío, lecturas incoherentes).

El HMI es clave para garantizar la seguridad y la eficiencia operativa del proceso.

## 🖥️ Desarrollo en CODESYS
El desarrollo en CODESYS se basó en la creación de una pantalla gráfica interactiva que representa el tanque y sus diferentes estados de operación.

Los elementos principales del HMI incluyen:

* Alarmas visuales: Indicadores por medio de luces ERROR, TANK EMPTY, FILL LEVEL TOO HIGH, FILL LEVEL TOO LOW y FILL LEVEL CORRECT. Asosiadas a las salidas digitales del PLC (H5 H4, H3, H2, H1 respectivamente).

* Botón de arranque (Start): permite habilitar el sistema.

* Senores del sistema: 3 sensores que indican el nivel del liquido representado por 3 interrumptores B1  que indica que el tanque esta vacio, B2 que esta en la cantidad minima de nivel de liquido requerida y B3 representa que hay un desbordamiento del liquido.

Este HMI está respaldado por la lógica implementada en Ladder, la cual asegura que cada cambio en las entradas (sensores) se refleje de manera inmediata en las salidas y en la interfaz.

### Diagrama Ladder
El control se implementa en Ladder Diagram con las siguientes ideas clave:

Latch/Unlatch de Power:

Rung 1 (Set): .start S → activa .power.

Rung 2 (Reset): .stop R → desactiva .power.

Rung 3: genera .npower (auxiliar “no power”) a partir de .power para usarlo en la visualización o lógicas auxiliares.

Alarma por lecturas incoherentes (H5):

Invalida combinaciones “físicamente imposibles” de sensores, por ejemplo:

B3=1 con B2=0 (alto sin medio)

B2=1 con B1=0 (medio sin bajo)

La alarma sólo participa cuando hay Power activo.

Estos casos de error los sacamos a partir de una tabla donde se nos muestra 3 estados A B C y una columna Y la cual muestra los casos de "ERROR". Para nosotros esa columna Y es equivalente a nuestros casos de error o H5.

![alt](https://github.com/Sloac21/Automatizacion/blob/259d038a973652bf165268cbd135d4c3bf167ef8/H5_Table.jpeg)

De esta tabla nace el siguinte circuito que representa de otra perpectiva el copoprtamiento de las situaciones de error o H5.

![alt](https://github.com/Sloac21/Automatizacion/blob/259d038a973652bf165268cbd135d4c3bf167ef8/H5_Logic.jpeg)

Salidas H1–H4 (estados del tanque), siempre bloqueadas por NOT H5:

H1: estado “rango seguro” o correcto (Bajo y Medio activos, Alto apagado).

H2: transición hacia seguro (solo Bajo activo).

H3: nivel alto (Bajo y Alto activos).

H4: tanque vacío (Bajo y Alto apagados).

| B3 (Alto) | B2 (Medio) | B1 (Bajo) | Estado esperado | Salida |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | Vacío | H4 |
| 0 | 0 | 1 | Subiendo a seguro | H2 |
| 0 | 1 | 1 | Rango seguro | H1 |
| 1 | 1 | 1 | Alto | H3 |



### Diseño del HMI (pantallas gráficas)
El HMI que se diseñó en CODESYS busca mostrar de manera simple cómo funciona el sistema de monitoreo del tanque. En la interfaz aparecen los sensores B1, B2 y B3, que representan los niveles bajo, medio y alto del tanque, junto con una imagen del propio tanque para dar un contexto visual al operador. La idea es que, de un vistazo, se pueda relacionar qué sensor está activo con el nivel real del líquido.

A la derecha se construyó un centro de monitoreo con diferentes luces que indican lo que está pasando en el proceso. Por ejemplo, hay una luz que se enciende cuando ocurre un error en la lectura de los sensores, otra que marca cuando el tanque está vacío, una que avisa si el nivel está demasiado alto, otra si está muy bajo y una verde que confirma que el tanque se encuentra en el nivel correcto. Con esto, el operador no necesita interpretar directamente las señales de los sensores, sino que recibe la información ya procesada en un lenguaje visual claro.

Finalmente, en la parte inferior se añadieron los controles básicos de Start y Stop, junto con luces de estado que muestran si el sistema está encendido o apagado. Esto permite probar el funcionamiento del programa de manera sencilla y hacer una simulación bastante cercana a cómo sería en un entorno real de automatización.

## 📑 Evidencias  
- Capturas de pantalla del HMI
![alt](https://github.com/Sloac21/Automatizacion/blob/224a1d7b6ce5969fd9a64ba0b67de1bd97620f48/Imagen_HMI.jpeg)
- Fragmentos de código en Ladder
![alt](https://github.com/Sloac21/Automatizacion/blob/df34893234b72a6939a69971a008afc715321816/Diagrama_Ladder.jpeg)