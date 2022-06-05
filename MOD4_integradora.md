**Reporte Actividad integradora módulo 4**

**Daniel Ruán Aguilar - A01731921**

Este reporte es sobre un programa en la Raspberry que incluye los elementos vistos en el módulo 4: UART, I2C, GPIO, PyQt. Consiste en un programa visual y funcional.

**Código**
El programa se desarrolla en python, el juego consiste en responder preguntas de cultura general, las cuales se despliegan cuando se interactúa con objetos de la pantalla. Cada pregunta respondida aumenta el puntaje, los jugadores tienen un tiempo límite por responder y si responden incorrectamente pierden una vida. El jugador que conserve sus tres vidas gana.

Para mostrar las preguntas de cultura general, se escriben en código Arduino y se envían por comunicación UART hacia la Raspberry.

``

Posteriormente al momento que el personaje selecciona un cubo de pregunta, se despliega la pregunta en una ventana con la librería Tkinter.

``
Una vez que se visualiza la pregunta, empieza un contador en decremento que simboliza el tiempo restante que le queda al jugador por responder, dicho contador se programó con un display de siete segmentos y las conexiones de GPIO en la Raspberry. (Los pines se declaran en el código).
``

En el juego se ocupan sonidos e imágenes para el aspecto audiovisual del entorno y los personajes, lo cual emplea el elemento PyQT.

``

Se empleó el elemento I2C para el uso de la pantalla OLED, en la cual se imprime las vidas restantes del jugador, representados por corazones. Desde que empieza el juego se imprimen todo el tiempo tres corazones, al momento que se falla una pregunta se imprimen ahora dos corazones, luego uno y si falla otra vez, ya no se imprime ninguno y se pierde el juego.

``
**Resultados en Raspberry**


**Conclusión**
Este proyecto me ayudó a entender de mejor manera las librerías y elementos disponibles en Python, me di cuenta de que se pueden crear muchas cosas con este lenguaje de programación, considero que en la parte que podría mejorar sería a la hora de integrar todo en un mismo sistema.
