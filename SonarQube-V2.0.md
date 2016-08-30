## Grupo: WalkersDevelop

## Análisis SonarQube (Versión 1.0)

A continuación, se presenta el resultado del análisis realizado sobre el código de la aplicación por medio de SonarQube. Lo anterior, sobre la versión 2.0 con los nuevos requerimientos desarrollados:

### Requerimientos Desarrollados Versión 2.0:
1. R016 Add search form for client items.
2. R017 Add number phone to Agency.
3. R018 Add address field to Client module and entity.
4. R019 New Entity Comments
5. R020 Add expiration date field to Product module and entity.

### Mantenibilidad:
En comparación con la versión 1.0, se tiene una reducción del 0.1 en el porcentaje de deuda técnica en el código de la aplicación. Adicionalmente, se mantiene estable el tiempo para solucionar los issues encontrados en el código fuente.

Por otra parte, se evidencia un aumento de 4 errores "Major" y 9 errores "Minor" para esta nueva versión, para lo cual se llega con un total de 138 issues para este ciclo 1.

![](http://i.imgur.com/9yj8mnW.png)

### Complejidad:
Se tiene un aumento en las funciones con complejidad 1 y las demás se mantienen estables, para lo cual se llega a una calificación de 714 en este aspecto.

![](http://i.imgur.com/zHXVILX.png)

### Documentación:
Para la nueva versión se tiene un aumento en líneas de código de la aplicación que pasó de 4643 a 5460. Para lo anterior, se tiene una disminución del 0.9% en la documentación del código fuente y una reducción del 0.3% en los comentarios.

![](http://i.imgur.com/LqMTCVK.png)

### Duplicaciones:
Se disminuye el porcentaje de duplicaciones dentro del código de la aplicación, pasando del 8.8% al 8.1%.

![](http://i.imgur.com/15fQb6N.png)

### Deuda Técnica en el Tiempo:
Como se evidencia en el gráfico, en los primeros commit realizados para los requerimientos de la versión 2.0 de la aplicación se encuentran algunas falencias las cuales son solucionadas para mantener una buena calificación general sobre los aspectos de calidad del código fuente de la aplicación. 

Para el desarrollo de las nuevas funcionalidades se tenía como objetivo no aumentar considerablemente el porcentaje de deuda técnica de la aplicación.

![](http://i.imgur.com/Bj6jd8m.png)