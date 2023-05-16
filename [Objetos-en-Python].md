## **Objetos en Python**

* Un objeto es una estructura de datos personalizada que contiene datos en un código.
* Un objeto es una instancia única de alguna entidad.
* Cada objeto va a tener diferente información a otro objeto con las mismas cualidades.

**Un ejemplo:**

Creas una clase llamada Trabajador que tiene como atributos: nombre, apellido y identificación. Los objetos creados de esta clase seria trabajadores específicos con sus propias características.

En **código** se vería: 

     class Trabajador():
         nombre = ""
         apellido = ""
         identificacion = ""

         def __init__(self, n, a, i):
             self.nombre = n
             self.apellido = a
             self.identificacion = i

     jose = Trabajador("Jose", "Samaniego", "1245")


**Bibliografia:**
* https://aprendepython.es/core/modularity/oop/
* https://docs.python.org/es/3/tutorial/classes.html