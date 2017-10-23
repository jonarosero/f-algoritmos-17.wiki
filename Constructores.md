# Constructores en Java

Un constructor es un método que se ejecuta automáticamente cuando se crea un objeto de una clase; cuya función es la de inicializar los miembros de la misma. 

El constructor es un método que posee el mismo nombre que la clase. En este método se colocan los valores de los parámetros, si no se incializan explicitamente las variables, Java automáticamente les da un valor predeterminado. Siendo 0 para cualquier número, false para un booleano, \u0000 para char y null para un objeto.

~~~

    //El siguiente ejemplo parte con una clase rectangulo cuyos atributos son izdo, superior, dcha, e inferior

    public class Rectangulo{
        private int izdo;
        private int superior;
        private int dcha;
        private int inferior;

    //El constructor con el mismo nombre de la clase
        public Rectangulo (int iz, int sr, int d, int inf){
            izdo = iz;
            superior = sr;
            dcha = d;
            inferior = inf;
        }
    // Otros metodos
    }
~~~
## Constructor por defecto

Es aquel que no tiene parametros, el cual inicializa los datos con valores predeterminados.

~~~
public class Punto{
    private int x;
    private int y;
    
//Constructor por defecto
    public Punto(){
        x = 0;
        y = 0;
    }
}
//Cuando se crea un objeto Punto sus miembros se inicializan en 0.
~~~

## Constructores Sobrecargados

Los constructores también pueden ser sobrecargados al igual que los métodos. Es frecuente ver constructores sobrecargados dado que proporcionan diferentes formas de inicializar objetos. 

# Bibliografía

* Aguilar L., Martínez I. (2011) _Programación en Java 6. Algoritmos, programación orientada a objetos e interfaz gráfica de usuarios._ México, D.F., México. McGrawHill Educación.
* Deitel H., Deitel P. (2012) _Cómo programar en Java. Novena edición._ México. Pearson Educación.
* Douglas B., Parr M. (2003) _JAVA para estudiantes. Tercera Edición._ México. Pearson Educación.




