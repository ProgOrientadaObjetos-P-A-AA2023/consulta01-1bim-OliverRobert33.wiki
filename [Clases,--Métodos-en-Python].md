## **Clases en Python**

* Python es un lenguaje que soporta programación orientada a objetos, siendo las clases y los objetos sus principales bloques de desarrollo.

* Las clases son un medio para agrupar datos y funcionalidades en un solo lugar a partir de la cual se pueden crear objetos.La clase crea un usuario definido, que posee sus propios datos y funciones, a los que se puede acceder y utilizar creando objetos que son una instancia de esa clase. 

**Algunos puntos en la clase Python:**

* Las clases se crean por **class** la palabra clave.
* Los **atributos** son las variables que pertenecen a una clase.
* Los atributos siempre son públicos y se puede acceder utilizando el operador punto (**.** ).
* EL nombre de una clase siempre debe empezar en mayúscula no es obligatorio pero es importante para la legibilidad y entendimiento del código.

**Por ejemplo**
 
     class PrimeraClase:
          nombre = "Oliver"
          edad = 18
          cedula = 0000

Para acceder se debe crear un objeto:


     usuario1 = PrimeraClase() # Primer objeto
     print(usuario1.nombre) # Salida Oliver
     print(usuario1.edad) # Salida 18
     print(usuario1.cedula) # Salida 0000

## **Métodos en Python**
Algunos de los métodos mas comunes de python son: 

**Métodos de instancia:** 

Estos métodos son definidos dentro de una clase y se pueden llamar en instancias específicas de esa clase.Generalmente estos metodos toman **self** como su primer parámetro, que se refiere a la instancia en sí misma.

**Métodos estáticos:**

Estos métodos son similares a las funciones regulares, pero se definen dentro de una clase. A diferencia de los métodos de instancia, los métodos estáticos no tienen acceso a las instancias de la clase. Se definen usando el decorador **_@staticmethod._**

**Métodos de clase:**

Estos métodos se definen dentro de una clase y tienen acceso a la clase misma en lugar de a las instancias individuales. Los métodos de clase se definen usando el decorador **_@classmethod_** y toman la clase como su primer parámetro, generalmente llamado **cls** en lugar de **self**.

**Métodos especiales:** 

Estos métodos comienzan y terminan con doble guion bajo **(__)**. Permiten definir el comportamiento de la clase en situaciones específicas, como la inicialización **(__init__)**, representación **(__repr__)**, comparación **(__eq__, __lt__, etc.)**, operaciones aritméticas **(__add__, __sub__, etc.)**, entre otros.

**Bibliografia**
* https://docs.python.org/es/3/tutorial/classes.html
* https://www.geeksforgeeks.org/python-classes-and-objects/
* https://www.youtube.com/watch?v=_AJL0R3FrkQ