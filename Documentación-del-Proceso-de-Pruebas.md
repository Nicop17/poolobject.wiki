### ¿Se ha realizado el trabajo en equipo?
---

Los cuatro miembros del equipo hemos tratado de realizar el trabajo de la manera más equitativa posible, para ello hemos realizado 42 commits en el código adicionales a los originales,  aunque, tal y como se ha comentado en clase, solo es un valor aproximado del trabajo que ha realizado cada uno, ya que habría que tener en cuenta más factores.
La distribución de estos commits se puede ver en la siguiente imagen:

![Monitorización de los commits](https://github.com/Nicop17/poolobject/blob/master/images/Monitorizacion-commits.png)

### ¿Tiene calidad el conjunto de pruebas disponibles?
---

Si, la calidad del conjunto de pruebas se garantiza mediante el uso de Junit5. Se han diseñado pruebas unitarias para cubrir distintos escenarios de uso del _Pool Object_ incluyendo la adquisición y liberación de objetos. Además, la integración de Codecov nos ha permitido medir la cobertura del código.

### ¿Cuál es el esfuerzo invertido en realizar la actividad?
---

El esfuerzo invertido no se puede medir en horas exactas, pero se puede observar en la cantidad de commits realizados, las discusiones en los issues y la colaboración en las pull requests dentro del repositorio.

### ¿Cuál es el número de fallos encontrados en el código original?
---

En ninguna de las ejecuciones de las pruebas unitarias durante la integración continua se ha reportado ningún error, ya que cada vez que en todas las ejecuciones de **_Java CI with Maven_** el output se ha mostrado con el estado _passing_. Si bien es cierto que cuando los tests unitarios fallaban por si mismos, la propia integración continua mostraba los errores.

### ¿El proceso de integración continua realizado ha sido de calidad? 
---

El proceso de integración continua ha sido de calidad, ya que GitHub Actions ha permitido ejecutar automáticamente las pruebas en cada cambio. La integración con Codecov ha facilitado la supervisión de la cobertura de código, asegurando que cada modificación mantuviera la calidad del software.