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