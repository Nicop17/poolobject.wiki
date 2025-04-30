## Conclusiones aplicaciones de identificación de defectos del Grupo 4
***
### Conclusión general
Durante el análisis del proyecto con PMD e inCode hemos comprobado que cada herramienta cumple un rol distinto y complementario:

- **inCode** sirve principalmente para entender cómo está organizado el proyecto, detectando problemas como clases demasiado grandes o que rompen reglas básicas de herencia. (p. ej., _God Class_ o _Tradition Breaker_).

- **PMD** tiene muchas más reglas, por lo que encuentra una variedad más grande de defectos, como métodos muy largos, código repetido o mal uso de los objetos.

Aun así, ninguna de las dos cubre todos los casos ni evalúa la gravedad real: aparecen falsos positivos y quedan elementos sin detectar (como clases solo comentadas o métricas que no superan ciertos umbrales). Por ello, la **revisión manual** sigue siendo imprescindible para decidir qué defectos son críticos y priorizar su corrección.

Por tanto, usar estas dos herramientas acelera la detección de problemas y guía la refactorización, pero el criterio del desarrollador es el último filtro para asegurar que el software es de calidad.

***
### ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de detección puede identificar falsos positivos en las entidades de código?
La identificación de defectos mediante reglas de detección es parcialmente objetiva, ya que se basa en patrones y métricas definidos que permiten aplicar las reglas de forma consistente. Sin embargo, estas herramientas pueden generar falsos positivos, es decir, identificar como defectuosas entidades de código que en realidad no presentan un problema real en su contexto. Por tanto, aunque las reglas son técnicas y automatizadas, su interpretación requiere juicio humano para confirmar si el defecto es relevante o no.
***
### ¿Ayudan las métricas a localizar defectos de código?
Sí, las métricas son una herramienta útil para localizar posibles defectos de código, ya que proporcionan datos cuantitativos que permiten identificar entidades anómalas, como métodos excesivamente largos, clases demasiado grandes o estructuras con alta complejidad. Estas métricas funcionan como indicadores de riesgo ayudando a enfocar la revisión en áreas problemáticas. Sin embargo, por sí solas no prueban la existencia de un defecto, sino que deben complementarse con análisis cualitativo.
***
### ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica
No, no todos los defectos de código pueden ser detectados exclusivamente mediante métricas. Las métricas cuantitativas como el número de métodos (NOM), la complejidad ciclomática (CC), o el acoplamiento entre objetos (CBO) permiten detectar anomalías estructurales que sugieren la presencia de defectos, pero no identifican problemas contextuales, semánticos o de legibilidad. Por ejemplo, en la práctica se identificó una God Class como PGNUtilities utilizando métricas como WMC, ATFD y TCC. Sin embargo, defectos como comentarios innecesarios o malos nombres de métodos no pueden detectarse con métricas estándar y requieren inspección manual o reglas sintácticas más específicas, como las proporcionadas por PMD. Esto evidencia la necesidad de combinar métricas con técnicas cualitativas para lograr una evaluación completa del código.
***
### Respecto a la herramienta _inCode_ ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?
La herramienta **inCode** destaca por su facilidad de uso, con una interfaz clara y visual que permite identificar rápidamente defectos relacionados con la estructura del proyecto, especialmente aquellos que involucran problemas de diseño en clases y paquetes. Sin embargo, esa misma simplicidad provoca que detecte menos tipos de defectos que otras herramientas como PMD, generando a menudo falsos positivos y dejando sin señalar ciertos errores importantes. Además, cuenta con pocas opciones para ajustar las reglas de análisis. Por eso, es recomendable complementar su uso con otras herramientas y una revisión manual del código pese a que su uso siga siendo muy recomendable.
***
### Respecto a la herramienta _PMD_ ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?
PMD presenta como fortaleza principal su amplio catálogo de reglas estáticas, que permite identificar una gran variedad de defectos de bajo nivel como duplicación de código, complejidad innecesaria, longitud excesiva de métodos, o malas prácticas de programación. Esta capacidad la convierte en una herramienta eficaz para automatizar revisiones y mantener estándares de codificación. Sin embargo, su debilidad radica en su limitada comprensión semántica y contextual del software, lo que puede generar falsos positivos, especialmente cuando una regla se aplica fuera del contexto en el que fue diseñada. Además, su configuración puede resultar poco flexible para adaptar las reglas a las particularidades de un proyecto específico, por lo que se recomienda usarla como complemento de otras herramientas (como inCode) y de la revisión manual.