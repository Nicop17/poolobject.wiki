
| **Nombre medida 1**  | _Lenguajes de programación sobre los que trabajan_  |
|--------------------------------|--------------------------|
| **Propósito** | Determinar la compatibilidad de la herramienta con los lenguajes utilizados en el proyecto. |
| **Método de aplicación** | Revisión de la documentación oficial y pruebas con código de diferentes lenguajes. |
| **Medición fórmula** | Listado de lenguajes soportados. |
| **Interpretación** | A mayor número de lenguajes soportados, mayor versatilidad. |
| **Tipo escala** | Nominal. |
| **Tipo medida** | Característica técnica. |
| **Fuente de medición** | Documentación del proveedor o información publicada en su página web. |

<br>

| **Nombre medida 2** | _Integración con repositorios de gestión de proyectos_ |
|--------------------------------|--------------------------|
| **Propósito** | Evaluar la facilidad de integración con plataformas de control de versiones. |
| **Método de aplicación** | Verificación en la documentación y pruebas de integración. |
| **Medición fórmula** | Lista de repositorios compatibles. |
| **Interpretación** | Mayor compatibilidad indica una mejor integración en el flujo de trabajo del desarrollo. |
| **Tipo escala** | Nominal. |
| **Tipo medida** | Característica técnica. |
| **Fuente de medición** | Documentación del proveedor o información publicada en su página web. |

<br>

| **Nombre medida 3** | _Herramienta independiente o solo accesible desde servicio en la nube_ |
|--------------------------------|--------------------------|
| **Propósito** | Evaluar la flexibilidad de uso en entornos locales y en la nube. |
| **Método de aplicación** | Análisis de la documentación del proveedor. |
| **Medición fórmula** | Binario (1 = solo cloud, 0 = independiente o híbrido). |
| **Interpretación** | Las herramientas independientes ofrecen mayor control, mientras que las cloud facilitan la escalabilidad. |
| **Tipo escala** | Nominal. |
| **Tipo medida** | Modalidad de despliegue. |
| **Fuente de medición** | Documentación del proveedor. |

<br>

| **Nombre medida 4** | _Número de métricas de código que calcula_ |
|--------------------------------|--------------------------|
| **Propósito**        | Evaluar cuántas métricas de calidad de código calcula la herramienta, considerando aspectos como líneas de código, errores, vulnerabilidades, cobertura o duplicaciones. |
| **Método de aplicación** | Contar el número de métricas soportadas por la herramienta y compararlo con el número total de métricas estándares. |
| **Medición, fórmula** | X = A / B  <br> A = Número de métricas soportadas <br> B = Número total de métricas reconocidas en el sector |
| **Interpretación**   | 0 ≤ X ≤ 1 <br> Cuanto más cercano a 1, mayor capacidad de análisis de métricas. |
| **Tipo de escala**   | Relativa |
| **Tipo de medida**   | X = count/count  <br> A = count <br> B = count |
| **Fuente de medición** | Documentación oficial de la herramienta, estándares de métricas de calidad de código como ISO/IEC y SQALE. |

<br>

| Nombre medida 5      | _Número de características ISO/IEC 25000_ |
|----------------------|---------------------------------------------------|
| **Propósito**        | Medir en qué grado la herramienta evalúa las características de calidad del software establecidas en la norma ISO/IEC 25000 (fiabilidad, seguridad, mantenibilidad, etc.). |
| **Método de aplicación** | Contar el número de características ISO/IEC 25000 analizadas por la herramienta y compararlas con el total definido en la norma. |
| **Medición, fórmula** | X = A / B  <br> A = Número de características ISO/IEC 25000 soportadas <br> B = Número total de características en la norma. |
| **Interpretación**   | 0 ≤ X ≤ 1 <br> Cuanto más cercano a 1, mayor cobertura de la norma ISO/IEC 25000. |
| **Tipo de escala**   | Relativa |
| **Tipo de medida**   | X = count/count  <br> A = count <br> B = count |
| **Fuente de medición** | Documentación de la herramienta, especificación de la norma ISO/IEC 25000. |

<br>

| Nombre medida 6      | _Configuración de reglas/issue/heurísticas de calidad_ |
|----------------------|--------------------------------------------------|
| **Propósito**        | Evaluar si la herramienta permite personalizar reglas de calidad, detección de issues y heurísticas de análisis de código. |
| **Método de aplicación** | Verificar si la herramienta permite personalización total, parcial o nula en las reglas de calidad. |
| **Medición, fórmula** | X = 1 (configuración total) <br> X = 0.5 (configuración parcial) <br> X = 0 (sin configuración) |
| **Interpretación**   | 0 = No permite configuración <br> 0.5 = Permite configuración parcial <br> 1 = Permite configuración completa de reglas y heurísticas |
| **Tipo de escala**   | Nominal / Ordinal |
| **Tipo de medida**   | Binaria / Ordinal |
| **Fuente de medición** | Documentación oficial de la herramienta, pruebas de configuración en el sistema. |

<br>

| Nombre medida 7     | _Exportación de resultados (cvs/html/xml)_ |
|----------------------|--------------------------|
| **Propósito**            | Evaluar la versatilidad de la herramienta al permitir la exportación de ficheros en diferentes formatos. |
| **Método de aplicación** | Revisar la documentación oficial para verificar qué formatos de exportación soporta (csv, html, xml u otros.). |
| **Medición fórmula**     | X = A / B <br> A = Número de formatos de exportación soportados (csv, html, xml, etc.) <br> B = Número total de formatos considerados. |
| **Interpretación**       | 0 ≤ X ≤ 1 <br> Cuanto más cercano a 1, mayor versatilidad en la exportación de informes. |
| **Tipo escala**          | Relativa |
| **Tipo medida**          | X = count / count <br> (A = count, B = count) |
| **Fuente de medición**   | Documentación oficial de la herramienta y pruebas reales de exportación. |

<br>

| Nombre medida 8     |  _Número de indicadores gráficos con los que trabaja_ |
|----------------------|--------------------------|
| **Propósito**            | Evaluar la variedad de gráficos o representaciones visuales que ofrece la herramienta. |
| **Método de aplicación** | Contar el número de indicadores gráficos que ofrece la herramienta y compararlos con el número contemplado como referencia. |
| **Medición fórmula**     | X = A / B <br> A = Número de tipos de gráficos soportados <br> B = Número total de tipos de gráficos contemplados como referencia |
| **Interpretación**       | 0 ≤ X ≤ 1 <br> Cuanto más se acerque a 1, mayor variedad de indicadores gráficos ofrece la herramienta. |
| **Tipo escala**          | Relativa |
| **Tipo medida**          | X = count / count <br> (A = count, B = count) |
| **Fuente de medición**   | Documentación oficial, pruebas prácticas y revisión de la interfaz de la herramienta. |

<br>

| Nombre medida 9     | _Analiza la deuda técnica (sí / no)_ |
|----------------------|--------------------------|
| **Propósito**            | Determinar si la herramienta cuenta con funcionalidades específicas para medir o estimar la deuda técnica en el código. |
| **Método de aplicación** | Consultar la documentación oficial de la herramienta y realizar pruebas en proyectos para verificar si existe algún indicador o reporte específico sobre deuda técnica. |
| **Medición fórmula** | X = 1 si la herramienta analiza y reporta deuda técnica <br> X = 0 si no la analiza |
| **Interpretación**   | X = 1: Indica que la herramienta proporciona información sobre la deuda técnica. <br>X = 0: Indica que no ofrece esta funcionalidad. |
| **Tipo escala**          | Nominal |
| **Tipo medida**          | Variable booleana (0/1) |
| **Fuente de medición** | Documentación oficial de la herramienta y resultados de pruebas de análisis. |

<br>

| Nombre medida 10     | _Gestiona las revisiones manuales y falsos positivos detectados por la aplicación (sí / no)_ |
|----------------------|--------------------------|
| **Propósito**            |                      |
| **Método de aplicación** |                      |
| **Medición fórmula**     |                      |
| **Interpretación**       |                      |
| **Tipo escala**          |                      |
| **Tipo medida**          |                      |
| **Fuente de medición**   |                      |

<br>

| Nombre medida 11     | _Tipo de licencia tiene la aplicación_ |
|----------------------|--------------------------|
| **Propósito**            |                      |
| **Método de aplicación** |                      |
| **Medición fórmula**     |                      |
| **Interpretación**       |                      |
| **Tipo escala**          |                      |
| **Tipo medida**          |                      |
| **Fuente de medición**   |                      |