# Estado Inicial
Primero, veremos los distintos indicadores que nos dará JaCoCo, Surefire, CPD, PMD, FindBugs, CheckStyles y JavaDoc.

## Surefire
No hay cambios a realizar, debido a que todos los test han sido realizados satisfactoriamente.
![imagen](https://user-images.githubusercontent.com/114731007/209403479-2acfd1f8-cb69-4d0b-a65e-a9ad5af774d1.png)

## Jacoco
Al igual que el anterior, no existe grandes cambios a realizar, debido a que hemos obtenido una cobertura del 100%.
![imagen](https://user-images.githubusercontent.com/114731007/209403456-4940725b-2bc4-4e1f-900c-28b05cd71699.png)

## CPD
CPD no encontró ningun código duplicado, asi que, no tenemos que realizar ningún cambio.
![imagen](https://user-images.githubusercontent.com/114731007/209403506-6ddae069-2589-4414-a5a2-6ff730fe54c9.png)

## PMD
Ha encontrado varios errores de estilo como los siguientes:
![imagen](https://user-images.githubusercontent.com/114731007/209403529-505f2d8e-ee65-407f-b46a-0371df31149c.png)

Tendremos que realizar cambios para solucionarlo en la medida de lo posible.

## FindBugs
El programa ha encontrado 5 bugs, por lo tanto, tendremos que realizar cambios.
![imagen](https://user-images.githubusercontent.com/114731007/209403547-a68c2e90-8941-4094-967c-a3ca103dd397.png)

## CheckStyle
Ha encontrado 230 errores, por lo tanto, tendremos que solucionar el mayor número que podamos sin constituir un esfuerzo demasiado grande, debido a que, la recompensa no es tan necesaria.
![imagen](https://user-images.githubusercontent.com/114731007/209403587-6648d523-0ece-4f51-a8f5-3a6433bdc6b5.png)

## JavaDoc
Hemos introducido documentación, sin embargo, no es del tipo JavaDoc, por lo tanto consideramos que deberíamos introducir un javadoc por cada clase al menos. Aunque, no introduciremos un javadoc por cada método porque pensamos que haría muy pensado leer el documento, por ejemplo, en los test que son 124.
![imagen](https://user-images.githubusercontent.com/114731007/209403617-775be586-d05b-4f93-ad0b-ede93bd4f1c5.png)

# Cambios que queremos realizar:
* Queremos añadir JavaDocs en cada una de las clases, menos en la de prueba. ya que, la consideramos obvia.
* Queremos solucionar el mayor número de bugs posibles 
* Queremos mejorar el estilo reduciendo el número de errores en CheckStyle.
* Queremos reducir el número de violaciones en PMD.

## Prioridad de los cambios y responsabilidad:
* 1. JavaDoc consideramos que JavaDoc debe ser el primer cambio que se debe realizar, al no ser muy complicado y a ayudar a realizar los demás cambios, ya que tendra, documentación sobre el programa.
Se encargara de realizarlo Gonzalo Prieto en la issue #1.
* 2. PMD al ser cambios tan simples, se podrá realizar como segundo cambio. Se encargará de realizarlo Gonzalo Prieto en la issue #2.
* 3. Los bugs encontrados por FindBugs, a pesar mp ser demasiado graves deben ser resueltos apra mejorar el rendimiento y la seguridad del producto. Se encargará de realizarlo Javier Santos en la issue #3.
* 4. Checkstyle es la parte menos relevante del mantenimiento, solo afecta a como hemos formateado el código y si hemos seguido ciertas normativas, pero no, al funcionamiento del código. Se encargará de realizarlo Javier Santos en la issue #4.
## Factibilidad
Todas las actividades son factibles, aunque, solucionar todos los errores de Checkstyles puede llegar a suponer un esfuerzo que no se ve recompensado por el resultado.
# Estado después del mantenimiento:
## PMD
Hemos quitado el import innecesario, pero hemos mantenido los parentesis, porque, pensamos que aporta una mejor lectura del código.
![imagen](https://user-images.githubusercontent.com/114731007/209403218-e7d55d06-ba14-43a7-9404-6a73aae6734d.png)

## FindBugs
Hemos eliminado todos los bugs, menos una variable que no se usa, porque pensamos que cuando se integre con más clases será de utilidad.
![imagen](https://user-images.githubusercontent.com/114731007/209403153-a1e9b9ec-06c6-46b7-a827-c6367d955513.png)

## CheckStyle
Hemos eliminado hasta dejar 120 errores, consideramos que eliminar más no sería rentable coste/esfuerzo.
![imagen](https://user-images.githubusercontent.com/114731007/209403109-31f0a4ec-279f-4076-98ad-6d64cecc0b18.png)

## JavaDoc
Hemos introducido documentación JavaDoc en cada una de las clases.
![imagen](https://user-images.githubusercontent.com/114731007/209403072-f5d5d9b3-4d5b-42ca-ba96-d68acf42409b.png)
