# KIKT

## Índice
* Introducción
* Funcionamiento
* Materiales
* Movimiento Vertical
* Movimiento Lateral
* Garra
* Fases Futuras

## Introducción
KIKT nace con la idea de crear un robot que recoja las bolsas de basura en centros como pueden ser hospitales, aeropuertos, centros comerciales... La idea principal es crear un robot móvil que vaya por las papeleras del establecimiento, recoja la bolsa de basura y las tire en el contenedor que lleva consigo para luego descargarlo en una zona especifica. Este proyecto es de gran tamaño, por lo que primero nos hemos centrado en la tarea del movimiento de la garra una vez el robot se encuentra en la posición ideal respecto a la basura. 

## Funcionamiento 
El robot consta de una garra con forma circular que agarra la papelera. Luego se desliza sobre ella hacia arriba sin levantarla para levantar la tapa que hay encima de la papelera. entre la papelera y la tapa estaba la bolsa de basura enganchada que ahora pasa a estar enganchada entre la tapa y la garra. La garra levanta la tapa y con ella la bolsa y la mueve hacia el contenedor que tiene a la izquierda. La tapa, que es metálica, se queda sujeta a una placa imantada que hay encima suya. Este imán se puede activar y desactivar. Se baja la garra, y al no estar la tapa, la basura cae en el contenedor. Se sube la pinza y se desactiva el imán por lo que la tapa vuelve a estar encima de la garra. Se transporta la tapa otra vez a la basura. Para poder realizar esto. la garra debe poder abrir y cerrarse, moverse de arriba a abajo y moverse de izquierda a derecha. Por ello, hemos dividido el trabajo en tres partes relacionadas con cada movimiento que iremos explicando.

![](https://github.com/mwiesenberg2020/Mecatronica-2023-2024/blob/main/Wiki-media/Boceto_1.jpg)

[video del robot](https://raw.githubusercontent.com/mwiesenberg2020/Mecatronica-Proyecto/main/wikimedia/WhatsApp%20Video%202023-12-20%20at%2010.32.11.mp4)

## Materiales
Como contábamos con el kit de LEGO MindStorm, hemos utilizado sus 3 motores y la consola y así nos hemos podido centrar en el montaje del robot. También hemos utilizado piezas lego del kit para juntar piezas entre si y para unir los motores a las piezas.
Por otro lado, las piezas están hechas con la impresora 3D con PLA. Para el movimiento de arriba y abajo, hemos usado una rosca y tuercas. Por último también hemos necesitado un tubo de cobre del que hemos sacado 5 piezas. 4 para deslizar la plataforma móvil de arriba a abajo, y una para deslizar la garra de izquierda a derecha como explicaremos más tarde. Para evitar el movimiento de las barras, a las piezas que deben estar sujetas, hemos rodeado con gomas elásticas la barras para conseguir mayor fricción.

## Movimiento Vertical 
Para levantar y bajar la tapa necesitamos mover la garra de arriba a abajo. Por lo tanto tenemos que pasar de un movimiento rotacional a uno lineal vertical. La opción que mas nos gustó es la de utilizar una rosca puesto que si el motor está quieto, la garra no bajaría por culpa de la gravedad. Sin embargo, como hemos experimentado, la velocidad disminuye mucho y esto nos interesa hasta un punto. Una solución para seguir usando este modelo tan útil gracias a que nos quita el problema de la gravedad sería usar un motor con mas revoluciones o una rosca que diera menos vueltas por longitud vertical. Sin embargo la rosca que tenemos es de M8 al igual que las tuercas y el motor es el de LEGO mindstorms. En un futuro se quiere sustituir la electrónica de lego mindstorms y hacerla nosotros mismos. En ese caso será posible comprar un motor con mayores revoluciones y mirar una rosca que se adapte mejor a nuestras necesidades.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/WhatsApp%20Image%202023-12-20%20at%2010.32.12.jpeg)

El movimiento Vertical cuenta de tres partes importantes. Dos plataformas fijas, una arriba y otra abajo en la cual se encontraría el motor y una plataforma movil.

[video_movimiento_vertical](https://raw.githubusercontent.com/mwiesenberg2020/Mecatronica-Proyecto/main/wikimedia/WhatsApp%20Video%202023-12-20%20at%2010.32.12.mp4)

### Plataforma fija Abajo
En esta se encuentra el motor que se engancha a la plataforma con piezas legos como se ve en la imagen. Se trata de una plataforma rectangular en la que en cada vértice tiene un hueco circular en el que se encaja una vara por la cual deslizará la plataforma móvil. Esta pieza debido a su gran volumen tarda mucho en imprimirse y al imprimirla pusimos mal las medidas de los huecos que quedaron un poco grandes de mas. Para solucionar esto en el prototipo sin tener que volver a imprimir la pieza rellenamos los huecos con silicona y se quedaron fijos. La rosca se engancha al motor en el centro de la plataforma

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/placa_fija_abajo.png)

### Plataforma móvil
En esta plataforma se sustenta el resto de movimientos junto con la garra. La plataforma está unida a la rosca a través de una tuerca M8. Se trata de una plataforma rectangular con huecos para las barras en los vértices. Estas barras al impedir que la plataforma gire cuando gira la rosca, obligan a la plataforma a subir o bajar por lo que son clave para que el modelo funcione. Se usaron barras de cobre con intención de usar arandelas o barras metálicas huecas mas grandes en los vértices para deslizarse por ellas con poca fricción y a mayor precisión pero no se ha podido encontrar arandelas o barras del tamaño ideal para realizar esto así que por las barras se desliza la plataforma por si misma. Esto hace que el movimiento no sea totalmente fluido. A esta plataforma se engancharán el resto de piezas.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/placa_movil.png)

### Plataforma fija arriba
La plataforma de arriba es mas fina y tiene tope en los huecos de las barras. Para sujetar bien las barras a esta plataforma se ponen gomas elásticas en las barras para crear mas fricción con el hueco. Por el centro se le ha hecho un agujero de 10mm de diámetro con la taladradora para que pase la rosca sin limitar su movimiento ya que la impresa no tenía el agujero echo. 

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/placa_fija-arriba.png)

### Unión motor Rosca
Para unir el motor a la rosca se ha hecho una pieza que engancha una pieza de lego con una tuerca. A la tuerca se le ha unido la rosca y a la pieza de lego el motor.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/union_motor.png)

Estas cuatro piezas componen el movimiento lineal. Idealmente nos hubiera gustado tener mas espacio en la plataforma y tener mayor altura pero la limitación de los materiales y las dimensiones de la impresora 3D nos limitaron. De todas formas se trata de un prototipo al que facilmente podemos cambiar estas dimensiones en el futuro.

## Movimiento Lateral
Para llevar la bolsa de basura de la papelera al contenedor es necesario mover la garra de izquierda a derecha. Para pasar del movimiento Rotacional que tiene el motor a uno lateral y lineal existen muchas formas. Por un lado, podríamos usar una rosca como en el movimiento de arriba a abajo pero como no afecta al movimiento la gravedad y es tan lento, queda descartado. Una buena opción es usar correas pero estas fueron difíciles de encontrar así que nos decantamos por la tercera opción usar el piñón-cremallera que utiliza engranajes los cuales podríamos hacer con FreeCad.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/WhatsApp%20Image%202023-12-20%20at%2010.32.11.jpeg)

[video movimiento horizontal](https://raw.githubusercontent.com/mwiesenberg2020/Mecatronica-Proyecto/main/wikimedia/WhatsApp%20Video%202023-12-20%20at%2010.32.11(1).mp4)

### Piñón-Cremallera 
Este movimiento consta de un engranaje circular y uno lineal (cremallera). el movimiento del engranaje circular se transforma en movimiento lineal de la cremallera. El motor va a estar unido a el engranaje circular y va a estar en la garra, por lo que el el engranaje circular será el que se mueva junto a la garra mientras la cremallera se queda quieta sujeta a la plataforma móvil. Para crear las piezas y que encajen hay que poner que tengan el mismo módulo. Hemos usado un espacio de trabajo llamado Gear para crearlas.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/engranaje.png)

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/cremallera.png)

### Barra deslizadora
para que la garra esté sujeta al robot y se mueva de un lado a otro, la colocamos en un soporte que se desliza sobre una barra de cobre de 12cm de diámetro. Ésta esta sujeta a la plataforma móvil por dos piezas a sus extremos. Para dejar bien sujeta la barra, hemos usado gomas en los laterales donde la enganchamos a las piezas. estas piezas a sus extremos están sujetas a la plataforma por enganches de LEGO. 

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/sujeta_barra.png)

Por otro lado la garra se engancha a la barra con una pieza por la que pasa la barra. Esta pieza está sujeta con LEGO al motor y a la garra.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/barra_garra.png)

### Sujeción del piñón-cremallera
Para que el engranaje circular se mueva correctamente por la cremallera, es necesario crearle un carril para que no tenga libertad de moverse a otro lado. Por ello hemos creado dos piezas que limitan el movimiento de el engranaje . Estas piezas están sujetas entre si y a la plataforma móvil por LEGO.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/suj1.png)

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/suj2.png)

Todas estas partes juntas forman el movimiento lateral. Limitar la movilidad de el engranaje ha sido todo un reto y hemos aprovechado la sujeción del piñón-cremallera para que la geometría de la estructura no permita que la garra y el motor se inclinen.

## Garra
La garra se encarga de coger la tapa y transportarla. Para coger la tapa necesitamos que la pinza se abra y se cierre. Para el diseño de ella hemos partido de un diseño ya implementado de garra de obijuan que se puede encontrar en este enlace [(garra obijuan)](http://www.iearobotics.com/wiki/index.php?title=Freecad:_Pinza_mecanica). Este diseño lo hemos editado para ajustarlo a nuestro robot. Lo primero fue necesario cambiar la forma de la garra a una circular del tamaño de la tapa para que sea capaz de enganchar la basura entre la garra y la tapa. Por otro lado, la garra era demasiado pequeña así que a la hora de imprimirla lo hicimos a escala x2 por lo que los agujeros para las conexiones hubo que editarlos para que salieran del tamaño correcto al hacer la escala. Los agujeros para las conexiones se editaron también de tamaño para utilizar enganches de lego. Por último las garras se les ha eliminado una parte que ya no es necesaria al usar piezas de lego y que dificultaban su impresion. La garra está sujeta al resto del robot y al motor con lego. Utiliza engranajes para transformar el movimiento circular del motor en abrir y cerrar las pinzas.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/WhatsApp%20Image%202023-12-20%20at%2010.32.11(1).jpeg)

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/WhatsApp%20Image%202023-12-20%20at%2010.32.12(1).jpeg)

### Base de la gara
Se trata de una plataforma grande en la que se monta la garra y se une el motor. 

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/base_garra.png)

### Engranajes 
Son dos engranajes , uno se mueve por el motor y el otro por el movimiento del anterior. Cada uno esta unido a una de las piezas de la garra y son los que transmiten el movimiento.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/engranaje_garra.png)

### Enlace
Son dos piezas que enlazan la Base de la garra con las garras. Cada uno esta uniudo a una parte de la garra y son los que se encargan de limitar el movimiento de la garra.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/enlace-garra.png)

### Garra
Compuesta por dos piezas es la erramienta final del robot. Tiene forma redonda y una elevación circular en el medio para enganchar la tapa.

![](https://github.com/mwiesenberg2020/Mecatronica-Proyecto/blob/main/wikimedia/garra.png)

Todo esto es lo que compone la garra. El movimiento de la garra es mas rapido de lo deseado por lo que en futuras fases se cambiará por hardware o software la velocidad de la garra.

## Fases futuras
Como hemos dicho antes, esta es la primera fase del proyecto y faltan muchas fases para llegar a la idea principal del proyecto. 

La siguiente fase será centrarse en la electronica del robot y mejorar algunos aspectos de él como son las velocidades, el tamaño, o el centro de masas para que la herramienta final no esté nada inclinada. La intención es quitar toda la parte de Lego y utilizar otros materiales y circuitos como sustituto. Tambien añadir la parte del imán y el contenedor. 

En la tercera fase entra la programación Establecer un control preciso de la garra que coja perfectamente la tapa con la basura, la transporte hasta el contenedor, se quite la tapa, caiga la basura y se devuelva la tapa a la papelera. 

La cuarta fase es la implementación de las ruedas para que el robot se pueda mover por su entorno. Tambien añadirle sensores para que se localice en él, detecte las papeleras y pueda posicionarse correctamente frente a ellas.

La quinta fase sería la programación. Crear un algoritmo de localización tanto global como local, detección de papeleras, esquivar transeuntesy obstáculos y en general saber relacionarse en un entorno cambiante y concurrido como son los hospitales, aeropuertos, centros comerciales... De forma que no dificulte el paso de la gente que pase por ahí.

Por último hay que implementar un sistema en las basuras para que renueven la bolsa. Una idea es que tengan su propio rollo de bolsas y se implemente un mecanismo para que se ponga una nueva al quitar la antigua.

Como se observa se trata de un proyecto de gran ambición pero con unos objetivos claros y un uso definido que puede llegar a ser muy útil para muchos centros.   