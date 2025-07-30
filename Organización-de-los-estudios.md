
# Flujos de carga en condición N y N-1

Para los flujos de cargas estáticos es conveniente utilizar la función ACCC ya que permite estudiar diversas condiciones de la red.

En general y en el PTN°1 solo se piden escenarios de máxima y mínima demanda, lo cual con esos dos casos es más que suficiente. Eso sí en caso de que haya una condición operativa que pueda modificar los resultados como alto despacho de generación renovable, debe ser tenida en cuenta.

Al momento de hacer el reporte es más sencillo agruparlo por contingencia y describir brevemente que sucede.

En caso de que haya que modelar un automatismo es mejor modelar como RAS dentro del pssuserpf porque permite barrer condiciones de contingencias.


# Estudios de Cortocircuito

Generalmente solo se hacen fallas monofásicas y trifásicas con el ingreso y sin el ingreso de la obra objeto de estudio.
Sin embargo es importante hacer un escenario que sea lo suficientemente holgado para que no llegar cerca a la capacidad de las EETT del área de análisis.

Para esto es más sencillo armarse un script que genere las tablas de datos necesarios y correrlo de esa manera.

# Estudios de Estabilidad Transitoria

Si bien es más directo y entendible desde un archivo .psa, es mejor modelarlo desde un python ya que permite usar el API para obtener valores de las variables y modelar posibles automatismos.

Los grupos de variables a monitorear son principalmente:
- Tensiones cercanas
- Ángulos de máquinas
- Frecuencia, generalmente en Ezeiza que es el centro de carga, Rincón, Chocón y alguna barra de Cuyo.
- P y Q de la máquina bajo análisis






