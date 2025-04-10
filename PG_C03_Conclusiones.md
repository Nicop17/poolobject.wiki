## Conclusiones intervalos de medidas y valores anómalos de Jitsi
Con 8.444 líneas de código, Jitsi es un proyecto de tamaño medio pero con alta densidad funcional. Presenta métricas elevadas de acoplamiento (CBO Q3 = 1) y respuesta por clase (RFC Q3 = 8.75), lo que puede reflejar la complejidad inherente a una plataforma de comunicación. Aunque los valores de atributos (como NA o NM) no están correctamente calculados, las métricas estructurales y de comportamiento se mantienen dentro de umbrales razonables definidos por los percentiles (Q1/Q3). Esto indica que, pese a su complejidad, la estructura general de Jitsi es coherente con su funcionalidad.


## Conclusiones intervalos de medidas y valores anómalos DeltaChat

DeltaChat, con 58.490 líneas de código, resulta ser el repositorio más grande del análisis. Su escala justifica algunas métricas elevadas como CBO (Q3 = 14) y RFC (Q3 = 16), que superan los valores umbrales esperados. Sin embargo, sus valores de McCabe y cohesión interna (LCOM5) se mantienen en niveles razonables. A pesar de que las métricas de atributos no son completamente precisas, los datos evaluados a partir de percentiles muestran que la arquitectura, aunque extensa, mantiene una organización estructural estable.


## Conclusiones intervalos de medidas y valores anómalos del ChatKit

Con solo 5.367 líneas de código, ChatKit es el más pequeño de los proyectos, pero presenta valores elevados en acoplamiento (CBO Q3 = 6) y longitud de métodos (TLOC Q3 = 112). Aunque la cohesión es adecuada y su complejidad ciclomática es baja, estas métricas por encima de los umbrales (según percentiles) indican una concentración de complejidad en un espacio reducido. El análisis de atributos, al igual que ocurría en las dos aplicaciones anteriores, no es del todo fiable, pero las métricas válidas sugieren que se beneficiarían de una refactorización orientada a mejorar la mantenibilidad.

## Conclusión de general convergencia

En el análisis de los tres proyectos se utilizaron percentiles (Q1 y Q3) para definir valores umbrales, permitiendo identificar valores anómalos sin depender de comparaciones absolutas. Aunque algunas métricas, especialmente las relacionadas con atributos, presentan errores de cálculo, las métricas clave de calidad estructural y complejidad se consideran válidas.

DeltaChat, el mayor en volumen de código, muestra una arquitectura modular pero con métricas que superan umbrales en acoplamiento y respuesta, típicas de un sistema extenso. Jitsi, aunque más compacto, presenta complejidad y densidad funcional propias de una plataforma de comunicación rica en funcionalidades. ChatKit, siendo el más pequeño, destaca por tener métodos largos y valores elevados en acoplamiento, lo que sugiere áreas de mejora en su diseño.

El enfoque ponderado por tamaño (TLOC) ha permitido interpretar los umbrales con justicia relativa, otorgando mayor influencia a proyectos de mayor escala. Esto refuerza la importancia de contextualizar los valores y utilizar percentiles para evaluar la calidad del software de manera proporcional.