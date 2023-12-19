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

## Movimiento Lateral
Para llevar la bolsa de basura de la papelera al contenedor es necesario mover la garra de izquierda a derecha. Para pasar del movimiento Rotacional que tiene el motor a uno lateral y lineal existen muchas formas. Por un lado, podríamos usar una rosca como en el movimiento de arriba a abajo pero como no afecta al movimiento la gravedad y es tan lento, queda descartado. Una buena opción es usar correas pero estas fueron difíciles de encontrar así que nos decantamos por la tercera opción usar el piñón-cremallera que utiliza engranajes los cuales podríamos hacer con FreeCad.

### Piñón-Cremallera 
Este movimiento consta de un engranaje circular y uno lineal (cremallera). el movimiento del engranaje circular se transforma en movimiento lineal de la cremallera. El motor va a estar unido a el engranaje circular y va a estar en la garra, por lo que el el engranaje circular será el que se mueva junto a la garra mientras la cremallera se queda quieta sujeta a la plataforma móvil. Para crear las piezas y que encajen hay que poner que tengan el mismo módulo. Hemos usado un espacio de trabajo llamado Gear para crearlas.

### Barra deslizadora
para que la garra esté sujeta al robot y se mueva de un lado a otro, la colocamos en un soporte que se desliza sobre una barra de cobre de 12cm de diámetro. Ésta esta sujeta a la plataforma móvil por dos piezas a sus extremos. Para dejar bien sujeta la barra, hemos usado gomas en los laterales donde la enganchamos a las piezas. estas piezas a sus extremos están sujetas a la plataforma por enganches de LEGO. 

Por otro lado la garra se engancha a la barra con una pieza por la que pasa la barra. Esta pieza está sujeta con LEGO al motor y a la garra.

### Sujeción del piñón-cremallera
Para que el engranaje circular se mueva correctamente por la cremallera, es necesario crearle un carril para que no tenga libertad de moverse a otro lado. Por ello hemos creado dos piezas que limitan el movimiento de el engranaje . Estas piezas están sujetas entre si y a la plataforma móvil por LEGO.

Todas estas partes juntas forman el movimiento lateral. Limitar la movilidad de el engranaje ha sido todo un reto y hemos aprovechado la sujeción del piñón-cremallera para que la geometría de la estructura no permita que la garra y el motor se inclinen.