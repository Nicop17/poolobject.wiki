
| **Nombre medida 1**  | _Lenguajes de programación sobre los que trabajan_  |
|--------------------------------|--------------------------|
| **Propósito** | Determinar la compatibilidad de la herramienta con los lenguajes utilizados en el proyecto. |
| **Método de aplicación** | Revisión de la documentación oficial y pruebas con código de diferentes lenguajes. |
| **Medición fórmula** | X = A  <br> A = Número de lenguajes soportados |
| **Interpretación** | X ≥ 0 <br> Cuanto mayor sea el valor de X, mayor compatibilidad |
| **Tipo escala** | Absoluta |
| **Tipo medida** | X = count <br> A = count |
| **Fuente de medición** | Documentación del proveedor o información publicada en su página web. |

<br>

| **Nombre medida 2** | _Integración con repositorios de gestión de proyectos_ |
|--------------------------------|--------------------------|
| **Propósito** | Evaluar la facilidad de integración con plataformas de control de versiones. |
| **Método de aplicación** | Verificación en la documentación y pruebas de integración. |
| **Medición fórmula** | X = A  <br> A = Número de plataformas compatibles |
| **Interpretación** | X ≥ 0 <br> Cuanto mayor sea X, mayor integración |
| **Tipo escala** | Absoluta |
| **Tipo medida** | X = count <br> A = count |
| **Fuente de medición** | Documentación del proveedor o información publicada en su página web. |

<br>

| **Nombre medida 3** | _Herramienta independiente o solo accesible desde servicio en la nube_ |
|--------------------------------|--------------------------|
| **Propósito** | Evaluar la flexibilidad de uso en entornos locales y en la nube. |
| **Método de aplicación** | Análisis de la documentación del proveedor. |
| **Medición fórmula** | X = 0 (solo cloud) <br> X = 1 (independiente o híbrido) |
| **Interpretación** | Las herramientas independientes ofrecen mayor control, mientras que las cloud facilitan la escalabilidad. |
| **Tipo escala** | Binaria |
| **Tipo medida** | X = 0 o 1 |
| **Fuente de medición** | Documentación del proveedor. |

<br>

| **Nombre medida 4** | _Número de métricas de código que calcula_ |
|--------------------------------|--------------------------|
| **Propósito**        | Evaluar cuántas métricas de calidad de código calcula la herramienta, considerando aspectos como líneas de código, errores, vulnerabilidades, cobertura o duplicaciones. |
| **Método de aplicación** | Contar el número de métricas soportadas por la herramienta y compararlo con el número total de métricas estándares. |
| **Medición, fórmula** | X = A <br> A = Número de métricas soportadas |
| **Interpretación**   | X ≥ 0 <br> Cuanto mayor sea X, mayor análisis de métricas |
| **Tipo de escala**   | Absoluta |
| **Tipo de medida**   | X = count <br> A = count |
| **Fuente de medición** | Documentación oficial de la herramienta, estándares de métricas de calidad de código como ISO/IEC y SQALE. |

<br>

| Nombre medida 5      | _Número de características ISO/IEC 25000_ |
|----------------------|---------------------------------------------------|
| **Propósito**        | Medir en qué grado la herramienta evalúa las características de calidad del software establecidas en la norma ISO/IEC 25000 (fiabilidad, seguridad, mantenibilidad, etc.). |
| **Método de aplicación** | Contar el número de características ISO/IEC 25000 analizadas por la herramienta y compararlas con el total definido en la norma. |
| **Medición, fórmula** | X = A <br> A = Número de características ISO/IEC 25000 soportadas |
| **Interpretación**   | X ≥ 0 <br> Cuanto mayor sea X, mayor cobertura de la norma ISO/IEC 25000 |
| **Tipo de escala**   | Absoluta |
| **Tipo de medida**   | X = count <br> A = count |
| **Fuente de medición** | Documentación de la herramienta, especificación de la norma ISO/IEC 25000. |

<br>

| Nombre medida 6      | _Configuración de reglas/issue/heurísticas de calidad_ |
|----------------------|--------------------------------------------------|
| **Propósito**        | Evaluar si la herramienta permite personalizar reglas de calidad, detección de issues y heurísticas de análisis de código. |
| **Método de aplicación** | Verificar si la herramienta permite personalización total, parcial o nula en las reglas de calidad. |
| **Medición, fórmula** | X = 0 (sin configuración) <br> X = 1 (configuración total) |
| **Interpretación**   | 0 = No se pueden modificar ni personalizar reglas <br> 1 = Se pueden configurar las reglas, issues y heurísticas |
| **Tipo de escala**   | Binaria |
| **Tipo de medida**   | X = 0 o 1|
| **Fuente de medición** | Documentación oficial de la herramienta, pruebas de configuración en el sistema. |

<br>

| Nombre medida 7     | _Exportación de resultados (cvs/html/xml)_ |
|----------------------|--------------------------|
| **Propósito**            | Evaluar la versatilidad de la herramienta al permitir la exportación de ficheros en diferentes formatos. |
| **Método de aplicación** | Revisar la documentación oficial para verificar qué formatos de exportación soporta (csv, html, xml u otros.). |
| **Medición fórmula**     | X = A <br> A = Número de formatos de exportación soportados (csv, html, xml, etc.) |
| **Interpretación**       | X ≥ 0 <br> Cuanto mayor sea X, mayor versatilidad en la exportación de informes |
| **Tipo de escala**   | Absoluta |
| **Tipo de medida**   | X = count <br> A = count |
| **Fuente de medición**   | Documentación oficial de la herramienta y pruebas reales de exportación. |

<br>

| Nombre medida 8     |  _Número de indicadores gráficos con los que trabaja_ |
|----------------------|--------------------------|
| **Propósito**            | Evaluar la variedad de gráficos o representaciones visuales que ofrece la herramienta. |
| **Método de aplicación** | Contar el número de indicadores gráficos que ofrece la herramienta y compararlos con el número contemplado como referencia. |
| **Medición fórmula**     | X = A <br> A = Número de tipos de gráficos soportados |
| **Interpretación**       | X ≥ 0 <br> Cuanto mayor sea X, mayor variedad de indicadores gráficos ofrece la herramienta |
| **Tipo de escala**   | Absoluta |
| **Tipo de medida**   | X = count <br> A = count |
| **Fuente de medición**   | Documentación oficial, pruebas prácticas y revisión de la interfaz de la herramienta. |

<br>

| Nombre medida 9     | _Analiza la deuda técnica (sí / no)_ |
|----------------------|--------------------------|
| **Propósito**            | Determinar si la herramienta cuenta con funcionalidades específicas para medir o estimar la deuda técnica en el código. |
| **Método de aplicación** | Consultar la documentación oficial de la herramienta y realizar pruebas en proyectos para verificar si existe algún indicador o reporte específico sobre deuda técnica. |
| **Medición fórmula** | X = 1 si la herramienta analiza y reporta deuda técnica <br> X = 0 si no la analiza |
| **Interpretación**   | X = 1: Indica que la herramienta proporciona información sobre la deuda técnica <br> X = 0: Indica que no ofrece esta funcionalidad |
| **Tipo escala**          | Binaria |
| **Tipo medida**          | X = 0 o 1 |
| **Fuente de medición** | Documentación oficial de la herramienta y resultados de pruebas de análisis. |

<br>

| Nombre medida 10     | _Gestiona las revisiones manuales y falsos positivos detectados por la aplicación (sí / no)_ |
|----------------------|--------------------------|
| **Propósito**            | Verificar si la herramienta permite la gestión manual de revisiones de código y la identificación o eliminación de falsos positivos detectados durante el análisis.|
| **Método de aplicación** |Observar si la herramienta ofrece funcionalidades para que los usuarios marquen manualmente los falsos positivos o gestionen revisiones posteriores al análisis automático.|
| **Medición fórmula**     |X = (True/False)|
| **Interpretación**       |True si la herramienta permite gestionar revisiones manuales y falsos positivos. False si no ofrece estas funcionalidades.|
| **Tipo escala**          |Nominal|
| **Tipo medida**          | X=Boolean |
| **Fuente de medición**   |Manual de la herramienta / Funcionalidad observada en la herramienta|

<br>

| Nombre medida 11     | _Tipo de licencia tiene la aplicación_ |
|----------------------|--------------------------|
| **Propósito**            | Determinar qué tipo de licencia tiene la herramienta, especialmente si es de código abierto o con una licencia propietaria. |
| **Método de aplicación** |Consultar la documentación de la herramienta o el sitio web oficial para identificar el tipo de licencia bajo el cual se distribuye.|
| **Medición fórmula**     |X=(Open Source / Proprietary)|
| **Interpretación**       |Open Source si la herramienta tiene licencia de código abierto. Proprietary si la herramienta tiene licencia propietaria.|
| **Tipo escala**          |Nominal|
| **Tipo medida**          |x=Categoría|
| **Fuente de medición**   |Manual de la herramienta / Página oficial de la herramienta|