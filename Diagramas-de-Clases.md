                                                                                                      11 de octubre de 2017
# Creación de Diagramas de Clases DIA-UML
## Diagramas de Clases
Los diagramas de clases son diagramas de estructura estática que muestran las clases del sistema y sus interrelaciones (incluyendo herencia, agregación, asociación, etc.). Los diagramas de clase son el pilar básico del modelado con UML, siendo utilizados tanto para mostrar lo que el sistema puede hacer (análisis), como para mostrar cómo puede ser construido (diseño).
![](https://sites.google.com/site/todouml/_/rsrc/1359461616895/ejercicios/ejercicios-soluciones/diagrama-de-clases-empleados-de-una-empresa/DCempleados.jpg)
### Elementos de los Diagramas de Clases
* **Clase**: Es la unidad básica que encapsula toda la información de un Objeto (un objeto es una instancia de una clase). A través de ella podemos modelar el entorno en estudio (una Casa, un Auto, una Cuenta Corriente, etc.).

![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/clase1.jpg)

* **Atributos y Métodos**:

**Atributos**; los atributos o características de una Clase pueden ser de tres tipos, los que definen el grado de comunicación y visibilidad de ellos con el entorno, estos son: public, private o protected.

**Métodos**; los métodos u operaciones de una clase son la forma en como ésta interactúa con su entorno.
### Relaciones entre Clases
* **Herencia**: Indica que una subclase hereda los métodos y atributos especificados por una Super Clase, por ende la Subclase además de poseer sus propios métodos y atributos, poseerá las características y atributos visibles de la Super Clase. 
![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/herencia1.jpg)
* **Agregación**: Para modelar objetos complejos, n bastan los tipos de datos básicos que proveen los lenguajes: enteros, reales y secuencias de caracteres. Cuando se requiere componer objetos que son instancias de clases definidas por el desarrollador de la aplicación.
![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/agregacion1.jpg)
* **Asociación**: La relación entre clases conocida como Asociación, permite asociar objetos que colaboran entre si. Cabe destacar que no es una relación fuerte, es decir, el tiempo de vida de un objeto no depende del otro.
![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/asociacion1.jpg)
* **Dependencia**: Representa un tipo de relación muy particular, en la que una clase es instanciada (su instanciación es dependiente de otro objeto/clase). Se denota por una flecha punteada.
![](https://users.dcc.uchile.cl/~psalinas/uml/img/modelo/dependencia1.jpg)

## Creación del Diagrama de Clases
Con los conocimientos de los elementos de una clase y las relaciones entre ellas, podemos empezar a crear diagramas de clases usando el software DIA.
1. Cargamos el software DIA, hacemos clic en la sección de diagramas en la pestaña que dice UML.

![](https://scontent.xx.fbcdn.net/v/t34.0-12/22360981_1518319048214733_1878072829_n.png?_nc_ad=z-m&_nc_cid=0&oh=b652dcec3fa0831b6ec81d44d47cd67d&oe=59DC1616)

2. Lo siguiente sera crear una clase, para esto se debe hacer clic en la pestaña de clases y arrastrar hasta el área de dibujo.

![](https://scontent.xx.fbcdn.net/v/t34.0-0/p280x280/22407714_1518321654881139_1542414477_n.png?_nc_ad=z-m&_nc_cid=0&oh=28688297b654afb02f126c74d4c68985&oe=59DC1712)

3. Hacemos doble clic sobre la clase o clic derecho propiedades, para entrar al cuadro de propiedades de la clase. Aqui podemos seleccionar los atributos y métodos que llevara la clase. 

![](https://scontent.fgye1-1.fna.fbcdn.net/v/t34.0-0/p280x280/22386420_1518323611547610_34610162_n.png?oh=0a305d475182d5afcd87bd3f7d4f6b6b&oe=59DD023C)

4. En la pestaña de atributos vamos a colocar los atributos de la clase, el nombre del atributo, el tipo de dato, y la visibilidad: 

![](https://scontent.xx.fbcdn.net/v/t34.0-0/p280x280/22359103_1518324538214184_1356739970_n.png?_nc_ad=z-m&_nc_cid=0&oh=3bc12a78539761288598116c70c40bd3&oe=59DCF1A3)

5. En operaciones se puede escoger los métodos con los que trabajara la clase, como en el siguiente ejemplo:

![](https://scontent.xx.fbcdn.net/v/t34.0-0/p280x280/22331113_1518328118213826_2075851816_n.png?_nc_ad=z-m&_nc_cid=0&oh=b0e33ad7a756f6d4d361a390c2381c93&oe=59DD5DD0)

6. Damos clic en aceptar y ya tenemos nuestra clase creada.

![](https://scontent.xx.fbcdn.net/v/t34.0-0/p280x280/22359435_1518328771547094_1805394521_n.png?_nc_ad=z-m&_nc_cid=0&oh=90af1ab7e6b645d84bb8b4712d6560e2&oe=59DC3D4D)

7. Ahora podemos crear las clases que necesitemos para nuestro diagrama: 

![](https://scontent.xx.fbcdn.net/v/t34.0-0/p280x280/22359043_1518331638213474_1804328024_n.png?_nc_ad=z-m&_nc_cid=0&oh=8298f2ef7cf2b8e20bbf5e39a9a5dd3f&oe=59DD41B6)

8. Para finalizar, el ultimo paso sera relacionar las clases, para esto nos valemos de las flechas que tenemos en la paleta. 

![](https://scontent.xx.fbcdn.net/v/t34.0-0/p280x280/22359410_1518333081546663_1130430311_n.png?_nc_ad=z-m&_nc_cid=0&oh=08c84ab18f9ab16f6023d33ee35b79d0&oe=59DC18FF)

En la figura se especifica que Auto y Camión heredan de Vehiculos, es decir, Auto posee las características de Vehiculos  además posee algo particular que es **Descapotable**, en cambio Camioneta también hereda las características de Vehiculos  pero posee como particularidad propia **Tara y Carga**.

## Bibliografía 
* Es.wikipedia.org. (2017). Diagrama de clases.
* es.slideshare.net. (2013). Diagrama de clases.
* prezi.com. (2015). UML DIAGRAMAS Y EJEMPLOS EN HERRAMIENTA DIA
* users.dcc.uchile.cl (2017). Modelo de Clases.

