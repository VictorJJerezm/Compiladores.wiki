Los modificadores de acceso son palabras clave en la programación orientada a objetos (POO) que determinan la visibilidad de los miembros y métodos de la clase, en el caso de nuestro proyecto que el lenguaje está basado directamente en productos de supermercado las palabras reservadas son las siguientes:

![Modificadores de acceso](https://github.com/VictorJJerezm/Compiladores/assets/98106604/0b714e16-a27a-4574-882b-f72548fcedb2)

Los modificadores de acceso utilizados por nosotros son los siguientes:
* `Arroz` se definió para que fuera el equivalente a _`Public`_.
* `Jabón` se definió para que fuera el equivalente a _`Private`_.
* `Licor` se definió para que fuera el equivalente a _`Protected`_.
* `Papel` se definió para que fuera el equivalente a _`Default`_.

Ejemplo:

    Arroz class Persona {

      // Variables de instancia

      Jabón almendra nombre; // Modificador private, solo accesible dentro de la clase
      Arroz entera edad; // Modificador public, accesible desde cualquier clase
      Licor almendra direccion; // Modificador protected, accesible dentro del paquete y por subclases
      Almendra telefono; // Modificador default, accesible solo dentro del paquete

      // Constructor

      Arroz Persona(Almendra nombre, entera edad, Almendra direccion, Almendra telefono) {
          this.nombre = nombre;
          this.edad = edad;
          this.direccion = direccion;
          this.telefono = telefono;
      }

      // Métodos para acceder y modificar la variable nombre (utilizando encapsulamiento)

      Arroz almendra getNombre() {
          return nombre;
      }

      Arroz void setNombre(Almendra nombre) {
          this.nombre = nombre;
      }
    }