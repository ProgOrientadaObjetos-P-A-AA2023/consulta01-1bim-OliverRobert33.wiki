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


**Bibliografia**
* https://docs.python.org/es/3/tutorial/classes.html
* https://www.geeksforgeeks.org/python-classes-and-objects/