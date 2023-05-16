## **Objetos en Python**

* Un objeto es una estructura de datos personalizada que contiene datos en un código.
* Un objeto es una instancia única de alguna entidad.
* Cada objeto va a tener diferente información a otro objeto con las mismas cualidades.

**Un ejemplo:**

Crear una clase llamada Trabajador que tiene como atributos: nombre, apellido y identificación. Y presenta cada atributo

En **código** se vería: 

     # Creacion de la Clase
     class Trabajador():
          # Atributos
          nombre = "NNNN"
          apellido = "AAAA"
          identificacion = "IIII"
     
     trabajador1 = Trabajador() # Creacion del objeto
     # Presentacion del objeto
     print(trabajador1.nombre) # NNNN
     print(trabajador1.apellido) # AAAA
     print(trabajador1.identificacion) # IIII

Este es un ejemplo simple.

A continuación un ejemplo mas completo, se creara una clase con sus respectivos atributos, haremos uso del constructor `__init__` y del método `__str__`. Y en donde se podrán crear objetos con diferente información pero con las mismas cualidades.

     # Creación de la Clase
     class Trabajador():
          # Atributos
          nombre = ""
          apellido = ""
          identificacion = ""
          def __init__(self, n, a, i):
               self.nombre = n
               self.apellidp = a
               self.identificacion = i
          def __str__ (self):
               return f"Nombre: {self.nombre}\nApellido: {self.apellido}\nIdentificacion: {self.identificacion}"

     trabajador1 = Trabajador("Roberto", "Loarte", "Ab23cd") # Creacion del objeto
     print(trabajador1) # Presentacion del objeto

     # Salida
     Nombre: Roberto
     Apellido: Loarte
     Identificacion: Ab23cd
     

**Bibliografia:**
* https://aprendepython.es/core/modularity/oop/
* https://docs.python.org/es/3/tutorial/classes.html