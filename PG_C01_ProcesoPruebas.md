## **Enunciado** 

En la práctica se va simular un pequeño desarrollo de un producto software para realizar mediciones sobre él. El objetivo es establecer un caso de estudio dummy que sirva para caracterizar y evaluar tanto el producto desarrollado como el proceso colaborativo seguido. En concreto el **producto software es un código de test y el proceso es el análisis de la cobertura de pruebas en el tiempo**. 

- **Descripción del caso de estudio**: Dado un código de ejemplo del patrón diseño creacional _Pool Object_, se debe crear una batería de pruebas tal que las coberturas de sus clases sean del 100%. El código de las clases se puede obtener en el [repositorio](https://github.com/clopezno/poolobject). La batería de pruebas JUnit debe estar contenida en la clase `test.java.ubu.gii.dass.c01.ReuseblePoolTest.java`.

## **Cuestiones** 

### ¿Se ha realizado el trabajo en equipo?
---

Los cuatro miembros del equipo hemos tratado de realizar el trabajo de la manera más equitativa posible, para ello hemos realizado 45 commits en el código adicionales a los originales y 11 revisiones en la wiki (en el momento en que se está documentando, ya que debido a cambios menores el número se puede ver alterado),  aunque, tal y como se ha comentado en clase, solo es un valor aproximado del trabajo que ha realizado cada uno, ya que habría que tener en cuenta más factores.
La distribución de estos commits se puede ver en la siguiente imagen o en este [link](https://github.com/Nicop17/poolobject/graphs/contributors):

![Monitorización de los commits](https://github.com/Nicop17/poolobject/blob/master/images/Monitorizacion-commits.png)

### ¿Tiene calidad el conjunto de pruebas disponibles?
---

Si, la calidad del conjunto de pruebas se garantiza mediante el uso de pruebas unitarias que se han diseñado pruebas unitarias para cubrir distintos escenarios de uso del _Pool Object_. 
Además, mediante la integración de Codecov podemos comprobar de forma rápida que la cobertura es del **100%**, se puede ver en este [link](https://app.codecov.io/gh/Nicop17/poolobject) o en la siguiente imagen:
![Imagen de la cobertura de código](https://github.com/Nicop17/poolobject/blob/master/images/Imagen-cobertura.png)

### ¿Cuál es el esfuerzo invertido en realizar la actividad?
---

El equipo ha invertido en total alrededor de 10 horas en la realización de la práctica teniendo en cuenta que algunos miembros han tenido que aprender algunos detalles del stack tecnológico utilizado como puede ser la utilización fluida de GitHub o la integración continua.

### ¿Cuál es el número de fallos encontrados en el código original?
---

En ninguna de las ejecuciones de las pruebas unitarias durante la integración continua se ha reportado ningún error en el código fuente del _Pool Object_, ya que cada vez que en todas las ejecuciones de **_Java CI with Maven_** el output se ha mostrado con el estado _passing_. 
Si bien es cierto que cuando los tests unitarios fallaban por si mismos como por ejemplo sucedió en un commit llamado [Mejora de los casos de prueba para conseguir mayor cobertura](https://github.com/Nicop17/poolobject/actions/runs/13575698720) en el cual existía un error, la propia integración continua mostraba los errores como se muestra a continuación.

![Imagen de un error detectado por la integración continua](https://github.com/Nicop17/poolobject/blob/master/images/Ejemplo-error.png)

### ¿El proceso de integración continua realizado ha sido de calidad? 
---

El proceso de integración continua ha sido de calidad, ya que _GitHub Actions_ ha permitido ejecutar automáticamente las pruebas en cada cambio, lo que nos permitía como se ha mencionado en la anterior pregunta, percatarnos y solucionar los problemas de una manera rápida. La integración con Codecov ha facilitado la supervisión de la cobertura de código, y el hecho de que la cobertura alcance el _100%_ muestra que se dispone de una buena cantidad de pruebas unitarias automatizadas que comprueban el correcto funcionamiento del código base.
También se puede ver como hay 40 _workflow runs_, lo que implica que el proceso de integración continua ha sido utilizado de manera frecuente y activa (se puede observar en este [link](https://github.com/Nicop17/poolobject/actions/workflows/Java17CImaven.yml)).

![Número de workflow runs](https://github.com/Nicop17/poolobject/blob/master/images/Numero-workflow.runs.png)