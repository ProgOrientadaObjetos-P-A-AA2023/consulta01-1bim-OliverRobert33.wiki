## **Constructores en Python**

* Los constructores en python son un método especial que Python llama para instanciar un objeto usando las definiciones encontradas en tu clase.
* A diferencia de otros lenguajes como Java, el constructor de las clases de Python se define como la función `__init__`.
* Los constructores son de gran ayuda ya que gracias a estos podemos asignarle uno mismo el valor del atributo. Enviándole los valores desde un objeto. 

A continuación se presenta una clase con atributos y un constructor. En este ejemplo nos podemos dar cuenta de como funciona el constructor `__init__`.

     class informacion():
          nombre = ""
          edad = 0
          def __init__(self, n, e):
               self.nombre = n
               self.edad = e
        # Aquí pueden asignarle mas cosas






















### **Bibliografia**
https://parzibyte.me/blog/2019/06/30/clases-constructores-python-poo/



