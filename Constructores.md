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