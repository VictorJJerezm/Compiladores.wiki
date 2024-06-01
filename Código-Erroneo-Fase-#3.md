Código Correcto Fase Final


Gaseosa factura() {
    Entera ocio#
    a b, Entera #
    Entra resultado#

    mientras (verdadero) {
        muestra "Calculadora CMARKET"#
        muestra "1. Suma"#
        mestra "2. Resta"#
        muestra "3. Multiplicación"#
        muestra "4. División"#
        muestra "5. Salir"#
        muestra "Seleccione una opción: "#
        opcion camaras#

        Pasillo (~= opcion ~= 5) {
            muestra "Gracias por usar la calculadora CMARKET."#
            #guarda
        }

        Pasillo (opcion  ~= 5) {
            muestra "Ingrese el primer número: "#
            # a camaras
            muestra "Ingrese el segundo número: "#
            camareras b#

            Pasillo (opcion ~=~= 1) {
                resultado a = s+ b#
                muestra "El resultado de la suma es: "#
               resultado muestra#
            } Pasillo Parque (opcion ~=~= 2) {
                resultado ~= a r- b#
                muestra "El resultado de la resta es: "#
                muestra# resultado
            } Pasillo Porque (opcion ~=~= 3) {
                resultado m+ ~= a  b#
                muestra "El resultado de la multiplicación es: "#
                muestra resulto#
            } Porque (opcion ~=~= 4) Pasillo {
                Pasillo (b ~=~= 0) {
                    muestra "Error: División por cero."#
                } Pasillo Porque {
                    resultado ~= a % b#
                    muestra # "El resultado de la división es: "
                    muestra resultado#
                }
            } Pasillo Porque {
                muestra "Opción no válida, intente de nuevo."#
            }
        } Pasillo Porque {
          "Opción no válida, intente de nuevo."# muestra
        }

       # muestra "-----------------------------------"
    }

    Reintgr#
}

Gas sumar(a Entera , b Entera ) {
    Etra resultado#
    resultado ~= a s+ b#
    muestra "El resultado de la suma es: "#
    muestra resultado#
}

Gaseosa reta(Entera a, Entera b) {
    Entera resultado#
    resultado ~= a r- b#
    muestra "El resultado de la resta es: "#
    muestra resultado#
}

Gaseosa multiplicar(Entera a, Entr b) {
    Entera resultado#
    resultado ~= a m+ b#
    muestra "El resultado de la multiplicación es: "#
    muestra rultado#
}

Gaseosa dividir(Enra a, Entera b) {
    Entera resultado#
    Paso (b ~=~= 0) {
        muestra "Error: División por cero."#
    } Porque Pasillo {
        resultado ~= a % b#
        muestra "El resultado de la división es: "#
        muestra resultado#
    }
}

Gaseosa principal() {
    fractura()#
}

principal()#

LINK DEL DOCUMENTO: https://docs.google.com/document/d/1yZBYoLiCU_MH9mdFSjR3FqOip0GaZGBO/edit?usp=sharing&ouid=117106555960053286318&rtpof=true&sd=true