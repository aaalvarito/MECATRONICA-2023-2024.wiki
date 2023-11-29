# Mecatrónica

Wiki de Álvaro Alonso para la asignatura Mecatrónica.

## *Diseño 2D*

En clase hemos visto varias técnicas de diseño 2D para poder aplicarlas en nuestro proyecto de la asignatura y en nuestro futuro laboral con el uso de la herramienta Inkscape.

Estos son algunos ejemplos de los ejercicios realizados en clase:

<p align="center"> 
  <img src="https://github.com/aaalvarito/MECATRONICA-2023-2024/blob/main/images_2D/dibujo.svg" width="30%" height="30%">
   <img src="https://github.com/aaalvarito/MECATRONICA-2023-2024/blob/main/images_2D/mosaico.svg" width="30%" height="30%">
  <img src="https://github.com/aaalvarito/MECATRONICA-2023-2024/blob/main/images_2D/pikachu.svg" width="30%" height="30%">
</p>

## *Estructuras mecánicas*

Recibe el nombre de manipulador o brazo de un robot, el conjunto de elementos mecánicos que propician el movimiento del elemento terminal.

El diseño de un manipulador robótico se inspira en el brazo humano, aunque con algunas diferencias. Por ejemplo, un brazo robótico puede extenderse telescópicamente, es decir, deslizando unas secciones cilíndricas dentro de otras para alargar el brazo. También pueden construirse brazos robóticos de forma que puedan doblarse como la trompa de un elefante.

#### *Grados de libertad*
Para definir la posición de orientación de un objeto en general en un espacio tridimensional (3D) son necesarios y suficientes seis parámetros. La posición del objeto puede definirse en coordenadas cartesianas (x, y, z) en relación con un punto de referencia fijado.  Utilizando las coordenadas cartesianas, la orientación puede definirse por una secuencia de tres rotaciones alrededor de los ejes x, y, z.    Un robot, por lo tanto, necesita seis grados de libertad si se ha de desplazar el efector terminal a cualquier posición de orientación arbitraria. Si hay menos de seis grados de libertad, la serie de posiciones y orientaciones alcanzables será limitada.

#### *Movilidad*
Normalmente, los robots están construidos a partir de una serie de eslabones rígidos conectados por juntas o articulaciones. El tipo correcto de articulación define como puede moverse un eslabón en relación con el otro. 

#### *Articulaciones*
Son comunes dos tipos de articulaciones: la prismática y la giratoria. Una junta prismática, también conocida como junta deslizante, posibilita a un eslabón deslizarse en línea recta sobre otro. Una junta giratoria, si consideramos el caso de un grado de libertad, toma la forma de una bisagra entre un eslabón y el próximo. Dos o más articulaciones de estas puede combinarse estrechamente.

#### *Eslabones*
Con objeto de lograr la respuesta más rápida posible para un movimiento dado y un sistema de accionamiento, los eslabones que forman las estructura deben de mantenerse lo más ligeros posible. Los eslabones deben ser también tan rígidos como sea posible. En la práctica hay que considerar muchos otros factores tales como el coste, las necesidades para alojar los accionadores...

Como ya se ha mencionado anteriormente, dentro de la estructura interna del manipulador se alojan, en muchas ocasiones, los elementos motrices, engranajes y transmisiones que soportan el movimiento de las cuatro partes que, generalmente, suelen conformar el brazo:

- Base o pedestal de fijación.
- Cuerpo.
- Brazo.
- Antebrazo.

Los cuatro elementos rígidos del brazo están relacionados entre sí mediante articulaciones, las cuales pueden ser giratorias, cuando el movimiento permitido es el de rotación.

#### *Configuraciones*

Hay tres tipos de configuraciones:

- La configuración polar utiliza coordenadas polares para especificar cualquier posición en términos de una rotación sobre su base, un ángulo de elevación y una extensión lineal del brazo.

- La configuración cilíndrica sustituye un movimiento lineal por uno rotacional sobre su base, con los que se obtiene un medio de trabajo en forma de cilindro.

- La configuración de coordenadas cartesianas posee tres movimientos lineales, y su nombre proviene de las coordenadas cartesianas, las cuales son más adecuadas para describir la posición y movimiento del brazo. Los robots cartesianos a veces reciben el nombre de XYZ, donde las letras representan a los tres ejes del movimiento.

Información adaptada de [Link](https://oberobot.wordpress.com/2012/04/22/estructura-mecanica-de-un-robot/)

## *Diseño 3D*

Para aprender a diseñar objetos en 3D en clase empezamos con la técnica más sencilla, la geometría constructiva utilizando la herramienta Freecad, que es libre y multiplataforma. Hemos aprendido muchas técnicas de diseño útiles y a continuación muestro algunos resultados las piezas diseñadas en clase:

<p align="center"> 
  <img src="https://github.com/aaalvarito/MECATRONICA-2023-2024/blob/main/images_3D/anillo.png" width="36%" height="25%">
   <img src="https://github.com/aaalvarito/MECATRONICA-2023-2024/blob/main/images_3D/cubo.png" width="40%" height="30%">
</p>
