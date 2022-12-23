  | C1 | C2 | C3 | C4 | C5 | C6 | C7
-- | -- | -- | -- | -- | -- | -- | --
L1 | 0.0 | 10.0 | 10.0 | 10.0 | 20.0 | 14.14 | 13.02
L2 | 10.0 | 10.0 | 10.0 | 10.0 | 20.0 | 10.0 | 18.16
L3 | 10.0 | 10.0 | 10.0 | 10.0 | 20.0 | 10.0 | 24.32
A1 | 60.0 | 0.0 | 50.0 | 90.0 | 60.0 | 90.0 | 31.67
A2 | 60.0 | 60.0 | 50.0 | 89.999 | 60.0 | 45.0 | 47.09
A3 | 60.0 | 60.0 | 50.0 | 0.001 | 60.0 | 45.0 | 101.24

-**C1:** En “verificarTriangulo()”, llega al primer if que evalúa true, por lo que no sigue y dentro de “devolverTipo()” trianguloValido == "Triángulo Válido" no se cumple, por lo que se evalúa a false, en esta ejecución no pasa por más if.

-**C2:** En “verificarTriangulo()”, llega al primer if que evalúa false, y en el segundo a true, por lo que no sigue y dentro de “devolverTipo()” trianguloValido == "Triángulo Válido" no se cumple, por lo que se evalúa a false, en esta ejecución no pasa por más if.

-**C3:** En “verificarTriangulo()”, llega al primer y segundo if que evalúa true, y en el tercero a false por lo que no sigue y dentro de “devolverTipo()” trianguloValido == "Triángulo Válido" no se cumple, por lo que se evalúa a false, en esta ejecución no pasa por más if.

-**C4:** En “verificarTriangulo()”, llega al primer, segundo y tercer if que evalúa true, y en el cuarto entra en “verificarTrianguloTeoremaSeno()”. 

Dentro de este en la iteración de “A1” como es 90, cumple el if “angulosTruncados[i] >= 90.00” y también el if “(angulosTruncados[i]-MARGENERROR)<90.00” y en la iteración de “A2” como es 89.999, el if “angulosTruncados[i] >= 90.00” se evalúa a false y el if “(angulosTruncados[i]+MARGENERROR)>90.00” se evalúa a true.

Por último en el último if, donde se determina el valor de “válido” se evalúa a false en todas las iteraciones por lo que devuelve false y no sigue. Dentro de “devolverTipo()” trianguloValido == "Triángulo Válido" no se cumple, por lo que se evalúa a false, en esta ejecución no pasa por más if.

-**C5:** “verificarTriangulo()” ya llega hasta el final y devuelve "Triángulo Válido", por lo que el if en “devolverTipo()” se evalúa a true y se pasa a los métodos “clasificarAngulo()” y “clasificarLado()”.

En “clasificarLado()” se cumple el primer if por lo que no sigue y devuelve “Equilátero”

En “clasificarAngulo()” se cumple el if del bucle la primera vez en true y las siguientes en false y el siguiente if no se cumple, por lo que pasa al “else if” que tampoco se cumple por lo que devuelve “Acutángulo”

-**C6:** “verificarTriangulo()” ya llega hasta el final y devuelve "Triángulo Válido", por lo que el if en “devolverTipo()” se evalúa a true y se pasa a los métodos “clasificarAngulo()” y “clasificarLado()”.

En “clasificarLado()” no se cumple el primer if por lo que pasa al “else if” y este si se cumple, por lo que devuelve “Isósoceles”.

En “clasificarAngulo()” se cumple el if del bucle la primera vez en true y las siguientes en false y el siguiente if no se cumple, por lo que pasa al “else if” que si cumple por lo que devuelve “Recto”

-**C7:** “verificarTriangulo()” ya llega hasta el final y devuelve "Triángulo Válido", por lo que el if en “devolverTipo()” se evalúa a true y se pasa a los métodos “clasificarAngulo()” y “clasificarLado()”.

En “clasificarLado()” no se cumple el primer if por lo que pasa al “else if” y este tampoco se cumple, por lo que devuelve “Escaleno”.

En “clasificarAngulo()” se cumple el if del bucle se evalúa siempre en true y el siguiente if se cumple, por lo que devuelve “Obtusángulo”.
