## **Constructores en Python**

* Los constructores en python son un método especial que Python llama para instanciar un objeto usando las definiciones encontradas en tu clase.
* A diferencia de otros lenguajes como Java, el constructor de las clases de Python se define como la función `__init__`.
* Los constructores son de gran ayuda ya que gracias a estos podemos asignarle uno mismo el valor del atributo. Enviándole los valores desde un objeto. 
* Al constructor `__init__` lo puedes crear para que reciba valores o por defecto: 

Ejemplo de una clase y un constructor por defecto:

     class informacion():
          nombre = ""
          edad = 0
          def __init__(self):
               self.nombre = "NNNN"
               self.edad = 00
        # Aquí pueden asignarle mas cosas

A continuación se presenta una clase con atributos y un constructor que recibe valores. En este ejemplo nos podemos dar cuenta de como funciona el constructor `__init__`.

     class informacion():
          nombre = ""
          edad = 0
          def __init__(self, n, e):
               self.nombre = n
               self.edad = e
        # Aquí pueden asignarle mas cosas


* Los constructores son muy útiles ya que nos permiten asignar valores a los atributos de un objeto al momento de su creación, lo cual nos brinda flexibilidad y personalización al trabajar con clases.

### **Bibliografia**
* https://parzibyte.me/blog/2019/06/30/clases-constructores-python-poo/
* https://www.youtube.com/watch?v=mLM8n9epNXM


