## Conclusiones intervalos de medidas y valores anómalos de Jitsi
Con 8.444 líneas de código, Jitsi es un proyecto de tamaño medio pero con alta densidad funcional. Presenta métricas elevadas de acoplamiento y respuesta por clase, propias de una aplicación compleja. Estas cifras reflejan su naturaleza como plataforma de comunicación, más que una mala calidad estructural.


## Conclusiones intervalos de medidas y valores anómalos DeltaChat

Aunque inicialmente parecía un proyecto más pequeño, DeltaChat es en realidad el repositorio más grande del análisis, con 58.490 líneas de código. Esto explica la presencia de ciertas métricas elevadas como el acoplamiento (CBO Q3 = 14) o la respuesta por clase (RFC Q3 = 16). Aun así, su complejidad ciclomática y cohesión interna se mantienen razonables, lo que sugiere una arquitectura estructurada a pesar del tamaño. Su gran volumen responde a una funcionalidad extensa, no necesariamente a malas prácticas.


## Conclusiones intervalos de medidas y valores anómalos del ChatKit

ChatKit, con 5.367 líneas, es el más pequeño, pero muestra altos valores en acoplamiento y longitud de métodos. Aunque su cohesión es buena, la concentración de complejidad en un código reducido sugiere necesidad de refactorización para mejorar la mantenibilidad.


## Conclusión de general convergencia

Al analizar los tres proyectos, hemos tenido en cuenta tanto las métricas de calidad del software como la escala de cada repositorio, interpretando los datos siempre en función de su contexto. DeltaChat, con el mayor volumen de código, presenta una arquitectura modular con métricas elevadas acordes a su tamaño. Jitsi, aunque más compacto, muestra una complejidad y acoplamiento elevados, propios de una aplicación de comunicación rica en funcionalidades. ChatKit, siendo el más pequeño, destaca por tener métodos largos y mayor acoplamiento entre clases. Evitamos comparaciones directas entre valores absolutos y priorizamos un análisis proporcional, entendiendo que el tamaño del proyecto influye notablemente en el comportamiento de sus métricas.