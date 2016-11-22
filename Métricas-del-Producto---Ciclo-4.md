## Grupo: WalkersDevelop

## Métricas del Producto - Ciclo 4

### Tamaño Aplicación (Líneas de Código):

A la fecha de terminación del Ciclo 4, el tamaño de la aplicación es de 10691 lineas de código lógicas ejecutables.

* A continuación se muestra un comparativo, en lineas de código, entre el Ciclo 3 y el Ciclo 4 y su distribución:

### Ciclo 3
#### Total de líneas de código: 18640 (SLOC-L)
![](https://docs.google.com/drawings/d/1FYkEMI_UnhSUoHUQLMuH7cVlfvOekJb4GVqw_xroElY/pub?w=653&h=226)

### Ciclo 4
#### Total de líneas de código: 10691 (SLOC-L)
![](https://docs.google.com/drawings/d/1ck7I4AaSs0q3KgD_kOjSmrRy70Ck1j7bR37MqYKNIVE/pub?w=737&h=226)


* A primera vista se puede observar que hay una disminución de lineas de código considerable, en lugar de un aumento. Lo anterior se debe a que en el Ciclo 3, con la intención de mejorar la presentación de aplicación se subió al repositorio una gran cantidad de código JavaScript y CSS de librerías y estilos que no debía subirse. Para el Ciclo 4 se hizo un correcto manejo de todas estas librerías añadiéndolas a las dependencias de Bower y se eliminaron fisicamente del repositorio. Para dar mas claridad y mostrar puntualmente donde se presento la disminución, se muestra la siguiente tabla comparativa en la que se puede ver una separación por capa y por tipos de archivo:


### Tabla Comparativa
|**Ciclo 3**||**Ciclo 4**||
|-------|-------|-------|-------|
|**Tipo**|**Líneas de código lógicas ejecutables (SLOC-L)**|**Tipo**|**Líneas de código lógicas ejecutables (SLOC-L)**|
|Java (.java)|6739|Java (.java)|7615|
|JavaScript (.js)|5367|JavaScript (.js)|2510|
|HTML (.html)|114|HTML (.html)|156|
|CSS (.css)|6420|CSS (.css)|410|
|**Capa**|**Líneas de código lógicas ejecutables (SLOC-L)**|**Capa**|**Líneas de código lógicas ejecutables (SLOC-L)**|
|Front-End|11901|Front-End|3076|
|Servicios|1390|Servicios|1662|
|Back-End|951|Back-End|1135|
|Pruebas Front-End|2568|Pruebas Front-End|2738|
|Pruebas Back-End|1830|Pruebas Back-End|2080|

***

### Porcentaje de Implementación:

Se plantean 11 requerimientos de los cuales 10 fueron finalizados en su totalidad, lo cual corresponde a un 90.09% de implementación.

|Req |Requerimiento | % Implementación |
|----|----|----|----|
|R037 |Mejorar la interface de usuario de la aplicación.|100|
|R038 |Vistas promocionales de algunos de los productos.|100|
|R039 |Refactor del botón de calificación y comentarios.|100|
|R040 |Ajustar vista detallada de trip al seleccionar la imagen.|100|
|R041 |Crear item desde paquete turístico (WishList).|100|
|R042 |Crear datos iniciales de prueba (Mockaro).|100|
|R043 |Mejor la interfaz de agregar medios de pago.|40|
|R044 |Complementar funcionalidad de oferta turistica.|100|
|R045 |Mejorar cobertura pruebas aplicación.|100|
|R046 |Corrección issues Sonar.|100|
|R047 |Agregar condiciones al paquete turístico(Trip).|100|

***

### Cubrimiento de Pruebas:

Se tiene un aumento de cobertura de pruebas del 59% a un 68.8%, cumpliendo con el objetivo propuesto del 65%.

![](https://s4.postimg.org/ucdo8wtv1/Cobertura_Ciclo4.png)

***

### Costos de Calidad:

#### Costo Calidad = Costo Conformidad + Costo No Conformidad  

   * Costo Conformidad    =  41.5  horas 
   * Costo No Conformidad =  29.16 horas  
   * COSTO CALIDAD        =  70.66 horas

***

## Referencias

* **LocMetrics -** [www.locmetrics.com](http://locmetrics.com/) - Herramienta para el conteo de líneas de código
