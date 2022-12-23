# Estado Inicial
Primero, veremos los distintos indicadores que nos dará JaCoCo, Surefire, CPD, PMD, FindBugs, CheckStyles y JavaDoc.

## Surefire
No hay cambios a realizar, debido a que todos los test han sido realizados satisfactoriamente.

## Jacoco
Al igual que el anterior, no existe grandes cambios a realizar, debido a que hemos obtenido una cobertura del 100%.

## CPD
CPD no encontró ningun código duplicado, asi que, no tenemos que realizar ningún cambio.

## PMD
Ha encontrado varios errores de estilo como los siguientes:

Tendremos que realizar cambios para solucionarlo en la medida de lo posible.


## FindBugs
El programa ha encontrado 5 bugs, por lo tanto, tendremos que realizar cambios.

## CheckStyle
Ha encontrado 230 errores, por lo tanto, tendremos que solucionarlos en lo posible.
## JavaDoc
Hemos introducido documentación, sin embargo, no es del tipo JavaDoc, por lo tanto consideramos que deberíamos introducir un javadoc por cada clase al menos. Aunque, no introduciremos un javadoc por cada método porque pensamos que haría muy pensado leer el documento, por ejemplo, en los test que son 124.

# Cambios que queremos realizar:
* Queremos añadir JavaDocs en cada una de las clases, menos en la de prueba. ya que, la consideramos obvia-
* Queremos solucionar el mayor número de bugs posibles 

## Prioridad de los cambios y responsabilidad:
* 1. JavaDoc consideramos que JavaDoc debe ser el primer cambio que se debe realizar, al no ser muy complicado y a ayudar a realizar los demás cambios, ya que tendra, documentación sobre el programa.
Se encargara de realizarlo Gonzalo Prieto en la issue #1.
* 2. PMD al ser cambios tan simples, se podrá realizar como segundo cambio. Se encargará de realizarlo Gonzalo Prieto en la issue #2.
* 3. Los bugs encontrados por FindBugs, a pesar mp ser demasiado graves deben ser resueltos apra mejorar el rendimiento y la seguridad del producto. Se encargará de realizarlo

# Estado después del mantenimiento