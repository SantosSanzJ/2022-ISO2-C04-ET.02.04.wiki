En nuestro programa, sólo hay 4 decisiones que tienen más de una condición por lo que nos centraremos en ellas:
-Dentro de “devolverTipo()” dentro de “verificarTriangulo()” el 3º if tiene las siguientes condiciones 

A-“total  - ANGULOTOTAL > MARGENERROR”

B-“total - ANGULOTOTAL < -MARGENERROR”

Unidas con la siguiente estructura “A o B”.

A | B | A o B | Influencia
-- | -- | -- | --
False | False | False | **A y B (C7)**
False | True | True | **B (C3)**
True | False | True | **A (C8)**
True | True | True | A y B

-Dentro de “devolverTipo()” dentro de “verificarTriangulo()” dentro de “verificarTrianguloTeoremaSeno()” en el último if tenemos las siguientes condiciones:

A-“constante[i]>teoremaSenoExtremos[(i+1)%3][0]”

B-“constante[i]>teoremaSenoExtremos[(i+2)%3][0]”

C-“constante[i]<teoremaSenoExtremos[(i+1)%3][1]”

D-“constante[i]<teoremaSenoExtremos[(i+2)%3][1]”

Unidas con la siguiente estructura “(A y B) y (C y D)”.

A | B | C | D | A y B | C y D | (A y B) y (C y D) | Influencia
-- | -- | -- | -- | -- | -- | -- | --
False | False | False | False | False | False | False | A, B, C, D
False | False | False | True | False | False | False | A, B, C
False | False | True | False | False | False | False | A, B, D
False | False | True | True | False | True | False | **A, B (C9)**
False | True | False | False | False | False | False | A, C, D
False | True | False | True | False | False | False | A, C
False | True | True | False | False | False | False | A, D
False | True | True | True | False | True | False | **A (C11)**
True | False | False | False | False | False | False | B, C, D
True | False | False | True | False | False | False | B, C
True | False | True | False | False | False | False | B, D
True | False | True | True | False | True | False | **B (C11)**
True | True | False | False | True | False | False | **C, D (C9)**
True | True | False | True | True | False | False | **C (C10)**
True | True | True | False | True | False | False | **D (C10)**
True | True | True | True | True | True | True | **A, B, C, D (C7)**

-Dentro de “devolverTipo()” dentro de “clasificarLado()”, el primer if tenemos las siguientes condiciones:

A-”this.lados[0] == this.lados[1]”

B-”this.lados[0] == this.lados[2]”

Unidas con la siguiente estructura “A y B”.

A | B | A y B | Influencia
-- | -- | -- | --
False | False | False | **A y B (C7)**
False | True | False | **A (C13)**
True | False | False | **B (C12)**
True | True | True | A y B

-Dentro de “devolverTipo()” dentro de “clasificarLado()”, el segundo if (el else if) tenemos las siguientes condiciones:

A-”this.lados[0] == this.lados[1]”

B-”this.lados[0] == this.lados[2]”

C-”this.lados[1] == this.lados[2]”

Unidas con la siguiente estructura “A o B”.

A | B | C | A o B o C | Influencia
-- | -- | -- | -- | --
False | False | False | False | **A, B, C (C7)**
False | False | True | True | **C (C6)**
False | True | False | True | **B (C12)**
False | True | True | True | B, C
True | False | False | True | **A (C13)**
True | False | True | True | A, C
True | True | False | True | A, B
True | True | True | True | A, B, C


***

Casos faltantes:

  | C8 | C9 | C10 | C11 | C12 | C13
-- | -- | -- | -- | -- | -- | --
L1 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0
L2 | 10.0 | 10.0 | 10.0 | 10.0 | 14.14 | 10.0
L3 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 14.14
A1 | 80.0 | 90.0 | 120.0 | 30.0 | 45.0 | 45.0
A2 | 80.0 | 60.0 | 30.0 | 75.0 | 90.0 | 45.0
A3 | 80.0 | 30.0 | 30.0 | 75.0 | 45.0 | 90.0

-**C8:** En “verificarTriangulo()”, llega al primer y segundo if que evalúa true, y en el tercero a false por lo que no sigue y dentro de “devolverTipo()” trianguloValido == "Triángulo Válido" no se cumple, por lo que se evalúa a false, en esta ejecución no pasa por más if.

-**C9:** En “verificarTriangulo()” llega hasta la parte del método “verificarTrianguloTeoremaSeno()”, en una de las iteraciones solo cumple con ser superior con los extremos inferiores(A y B), ya que termina siendo superior a los extremos superiores por lo que D y C son falso. Por otro lado en otra de las iteraciones cumple con la situación opuesta ya que es inferior a los extremos superiores(D y C) pero es inferior a los extremos inferiores por lo que no cumple A y B.

-**C10:** En “verificarTriangulo()” llega hasta la parte del método “verificarTrianguloTeoremaSeno()”, aquí en una de sus iteraciones solo C = False, mientras que el resto se evalúa a true, ya cumple con los límites a excepción de que es superior a el 1º límite superior. Por otro lado en otra iteración ocurre lo mismo, pero con la excepción de que el que no cumple es el 2º límite superior, por lo que solo D = False.

-**C11:** Es similar a C10 con la excepción de hablamos de los límites inferiores, siendo en una iteración solo A = False, no cumpliendo el 1º límite inferior, y en otra solo B = False, no cumpliendo el 2º límite inferior.

-**C12:** Completa el “verificarTriangulo()”, y a la hora de decidir los tipos, en “clasificarLado()” cumple una de las igualdades, pero no otra, dando como resultado que la 2ª condición presente tanto en el if y en el else if se evalúa a true, mientras las otras se evalúan a false.

-**C13:** Igual que el C12, solo cambia la posición de los datos, para que sea la 1º condición la que se evalúe a true.