Código Correcto Fase Final


Gaseosa factura() {
    Entera opcion#
    Entera a, b#
    Entera resultado#

    mientras (verdadero) {
        muestra "Calculadora CMARKET"#
        muestra "1. Suma"#
        muestra "2. Resta"#
        muestra "3. Multiplicación"#
        muestra "4. División"#
        muestra "5. Salir"#
        muestra "Seleccione una opción: "#
        camaras opcion#

        Pasillo (opcion ~=~= 5) {
            muestra "Gracias por usar la calculadora CMARKET."#
            guarda#
        }

        Pasillo (opcion  ~= 5) {
            muestra "Ingrese el primer número: "#
            camaras a#
            muestra "Ingrese el segundo número: "#
            camaras b#

            Pasillo (opcion ~=~= 1) {
                resultado = a s+ b#
                muestra "El resultado de la suma es: "#
                muestra resultado#
            } Pasillo Porque (opcion ~=~= 2) {
                resultado ~= a r- b#
                muestra "El resultado de la resta es: "#
                muestra resultado#
            } Pasillo Porque (opcion ~=~= 3) {
                resultado ~= a m+  b#
                muestra "El resultado de la multiplicación es: "#
                muestra resultado#
            } Pasillo Porque (opcion ~=~= 4) {
                Pasillo (b ~=~= 0) {
                    muestra "Error: División por cero."#
                } Pasillo Porque {
                    resultado ~= a % b#
                    muestra "El resultado de la división es: "#
                    muestra resultado#
                }
            } Pasillo Porque {
                muestra "Opción no válida, intente de nuevo."#
            }
        } Pasillo Porque {
            muestra "Opción no válida, intente de nuevo."#
        }

        muestra "-----------------------------------"#
    }

    Reintegro#
}

Gaseosa sumar(Entera a, Entera b) {
    Entera resultado#
    resultado ~= a s+ b#
    muestra "El resultado de la suma es: "#
    muestra resultado#
}

Gaseosa restar(Entera a, Entera b) {
    Entera resultado#
    resultado ~= a r- b#
    muestra "El resultado de la resta es: "#
    muestra resultado#
}

Gaseosa multiplicar(Entera a, Entera b) {
    Entera resultado#
    resultado ~= a m+ b#
    muestra "El resultado de la multiplicación es: "#
    muestra resultado#
}

Gaseosa dividir(Entera a, Entera b) {
    Entera resultado#
    Pasillo (b ~=~= 0) {
        muestra "Error: División por cero."#
    } Pasillo Porque {
        resultado ~= a % b#
        muestra "El resultado de la división es: "#
        muestra resultado#
    }
}

Gaseosa principal() {
    factura()#
}

principal()#


LINK DE DOCUMENTO: https://docs.google.com/document/d/1tJZTdxMROTmlXnEbc25mRJlmBOOvVo3K/edit?usp=sharing&ouid=117106555960053286318&rtpof=true&sd=true