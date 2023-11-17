# CUADERNO PL/SQL

## EJERCICIOS SEGUNDO CICLO (31-80)

31. SELECT * FROM ClientePLSQL;

**Rta:** Esta consulta selecciona todas las columnas y filas de la tabla ClientePLSQL.

32. SELECT * FROM AutoPLSQL;

**Rta:** Selecciona todas las columnas y filas de la tabla AutoPLSQL.
 
33. SELECT * FROM AlquilerPLSQL; 

**Rta:** Selecciona todas las columnas y filas de la tabla AlquilerPLSQL.

34. SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; 

**Rta:** Esta consulta intenta unir las tablas ClientePLSQL y AlquilerPLSQL utilizando id_cliente como clave de unión. El objetivo parece ser seleccionar nombres de clientes junto con marcas y modelos relacionados con sus alquileres. Sin embargo, hay un error lógico en la consulta ya que se asume que la información de la marca y modelo del auto está en la tabla AlquilerPLSQL, el código corregido seria el siguiente:

`SELECT c.nombre, au.marca, au.modelo 
FROM ClientePLSQL c 
JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente
JOIN AutoPLSQL au ON al.id_auto = au.id_auto;`

35. SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto; 

**Rta:** Esta consulta efectúa una unión entre las tablas AutoPLSQL y AlquilerPLSQL basada en la columna id_auto. El resultado incluirá la marca, el modelo y el año de los autos que han sido alquilados. Esto es útil para analizar qué tipos de autos son más populares en términos de alquileres.

36. SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; 

**Rta:** Esta consulta selecciona todos los registros de la tabla AlquilerPLSQL donde el id_cliente es igual a 1. Esto es útil para ver todos los alquileres realizados por un cliente específico, identificado por el id_cliente 1.

37. SELECT * FROM AlquilerPLSQL WHERE id_auto = 1; 

**Rta:** Similar a la consulta anterior, esta selecciona todos los registros de alquiler donde el id_auto es igual a 1. Esto permite ver todos los alquileres en los que se ha involucrado un auto específico.

38. SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1; 

**Rta:** Esta consulta filtra todos los registros de la tabla AlquilerPLSQL donde el id_sucursal es 1, proporcionando una lista de todos los alquileres que se han realizado en una sucursal específica.

39. SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; 

**Rta:** Obtiene todos los registros de la tabla AlquilerPLSQL cuya fecha_inicio coincide con el 27 de septiembre de 2023. Es útil para revisar todos los alquileres que comenzaron en una fecha específica.

40. SELECT COUNT(*) FROM AlquilerPLSQL;

**Rta:** Esta consulta cuenta el número total de registros en la tabla AlquilerPLSQL. Es una forma simple pero efectiva de obtener una idea del volumen total de alquileres registrados en la base de datos.

41. SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';

**Rta:** Realiza una unión triple entre las tablas ClientePLSQL, AlquilerPLSQL y SucursalPLSQL para encontrar los nombres de los clientes que han realizado alquileres en la sucursal llamada 'Sucursal Central'. Es útil para identificar clientes asociados con una ubicación específica.

42. SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHER al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';

**Rta:** Esta consulta está destinada a seleccionar la marca y el modelo de los autos alquilados por el cliente con id_cliente = 1 en una fecha específica ('2023-09-27'), sin embargo cuenta con un error de escritura:

`SELECT a.marca, a.modelo 
FROM AutoPLSQL a 
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto 
WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';`


43. SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;

**Rta:** Esta consulta selecciona todos los registros de AlquilerPLSQL donde la duración del alquiler (calculada como fecha_fin - fecha_inicio) es mayor a 7 días. Es útil para identificar alquileres a largo plazo.

44. SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;

**Rta:** Esta consulta busca el cliente con la mayor cantidad de alquileres. Une las tablas ClientePLSQL y AlquilerPLSQL, agrupa los resultados por el nombre del cliente, cuenta el número de alquileres por cliente, y luego ordena los resultados en orden descendente, seleccionando solo el cliente superior.

Sim embargo **LIMIT 1** no es valido. En su lugar, se debe utilizar **FETCH FIRST 1 ROWS ONLY**, de esta manera quedaría el código:

`SELECT c.nombre, COUNT(*) AS numero_alquileres 
FROM ClientePLSQL c 
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente `

45. SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;

**Rta:** Esta consulta está diseñada para identificar el auto más popular en términos de alquileres. Une las tablas AutoPLSQL y AlquilerPLSQL mediante la columna id_auto. La consulta agrupa los resultados por la marca y modelo del auto (a.marca, a.modelo), y cuenta el número total de alquileres para cada combinación de marca y modelo (COUNT(*)). Luego, ordena los resultados en orden descendente (ORDER BY numero_alquileres DESC) y limita la salida al auto más alquilado (LIMIT 1), mostrando así la marca y modelo del auto más frecuentemente alquilado y el número de veces que fue alquilado.

46. SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;

**Rta:** Esta consulta tiene como objetivo encontrar la sucursal con el mayor número de alquileres. Se realiza una unión (JOIN) entre las tablas SucursalPLSQL y AlquilerPLSQL basada en la columna id_sucursal. La consulta agrupa los resultados por el nombre de la sucursal (s.nombre) y cuenta el total de alquileres para cada sucursal (COUNT(*)). Luego, ordena los resultados de manera descendente por el número de alquileres y limita la salida a la sucursal más activa (LIMIT 1), mostrando así el nombre de la sucursal con el mayor número de transacciones de alquiler.

47. SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;

**Rta:** Esta consulta está diseñada para determinar el mes con el mayor número de alquileres. Utiliza la función EXTRACT para extraer el mes del campo fecha_inicio en la tabla AlquilerPLSQL. Luego, agrupa los datos por mes y cuenta el número total de alquileres en cada mes (COUNT(*)). Los resultados se ordenan en orden descendente por el número de alquileres, y la consulta está limitada para mostrar solo el mes más activo (LIMIT 1), resultando en la identificación del mes con la mayor cantidad de alquileres.

48. SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;

**Rta:** La consulta utiliza la función EXTRACT(DAYOFWEEK FROM fecha_inicio) para determinar el día de la semana de las fechas de inicio en la tabla AlquilerPLSQL, luego cuenta el número total de alquileres para cada día de la semana usando COUNT(*), y agrupa los resultados por día de la semana. Con los datos agrupados, ordena los resultados en orden descendente basado en el número de alquileres (ORDER BY numero_alquileres DESC) y limita la salida al día más activo con LIMIT 1. El objetivo de esta consulta es identificar el día de la semana en el que se realizan más alquileres, proporcionando así una visión de las tendencias o patrones de alquiler a lo largo de la semana en la base de datos. Es importante considerar las particularidades de la función EXTRACT(DAYOFWEEK...) en Oracle, y asegurarse de que la columna fecha_inicio esté en el formato adecuado.

49. SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;

**Rta:** Esta consulta selecciona todos los campos de la tabla AlquilerPLSQL y los ordena en orden descendente según el campo precio. Luego, limita la salida al registro superior, mostrando así el alquiler más caro.

50. SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;

**Rta:** Selecciona todos los campos de AlquilerPLSQL y los ordena en orden ascendente basado en precio, mostrando el alquiler con el menor precio.

51. SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%'; 

**Rta:** 

52. SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000; 

**Rta:** 

53. SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; 

**Rta:** Esta consulta selecciona todos los campos de la tabla AlquilerPLSQL para los registros cuya fecha de inicio se encuentra entre el 1 y el 30 de septiembre de 2023.

54. SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente WHERE c.direccion LIKE '%Bogotá%'; 

**Rta:** Une las tablas ClientePLSQL y AlquilerPLSQL por id_cliente y selecciona el nombre del cliente junto con la marca y modelo del alquiler para aquellos clientes cuya dirección contiene "Bogotá".

55. SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_reserva = 1; 

**Rta:** Une las tablas AutoPLSQL y AlquilerPLSQL en id_auto y selecciona la marca, el modelo y el año de los autos para aquellos alquileres con id_reserva igual a 1.

56. SELECT * FROM AlquilerPLSQL WHERE id_cliente IN (1, 2, 3); SELECT * FROM AlquilerPLSQL WHERE id_auto IN (1, 2, 3); 

**Rta:** Dos consultas separadas. La primera selecciona todos los alquileres para los clientes con ID 1, 2 o 3. La segunda selecciona todos los alquileres de los autos con ID 1, 2 o 3.

57. SELECT * FROM AlquilerPLSQL WHERE id_sucursal IN (1, 2, 3); 

**Rta:** Selecciona todos los campos de alquileres en las sucursales con ID 1, 2 o 3.

58. SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_cliente IN (1, 2, 3); 

**Rta:** Esta consulta selecciona todos los registros en AlquilerPLSQL cuyas fechas de inicio están entre el 1 y el 30 de septiembre de 2023 y que corresponden a los clientes con identificadores 1, 2 o 3. 

59. SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_auto IN (1, 2, 3); 

**Rta:** Similar a la anterior, esta consulta selecciona todos los registros de alquileres cuyas fechas de inicio caen en el mismo rango de septiembre de 2023, pero esta vez para los autos con identificadores 1, 2 o 3.

60. SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3); 

*Rta:** Esta consulta selecciona todos los registros de la tabla AlquilerPLSQL que tienen una fecha de inicio entre el 1 y el 30 de septiembre de 2023 y que pertenecen a las sucursales con ID 1, 2 o 3.

61. SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1; 

**Rta:** La consulta busca identificar al cliente que ha realizado el mayor número de alquileres. Para ello, se une la tabla ClientePLSQL con la tabla AlquilerPLSQL usando el campo id_cliente como clave común. Luego, cuenta el número total de alquileres asociados a cada cliente (COUNT(*)), agrupa los resultados por el nombre del cliente (GROUP BY c.nombre), y ordena estos grupos en orden descendente basado en la cantidad de alquileres (ORDER BY numero_alquileres DESC). Finalmente, la consulta limita el resultado al cliente más activo mostrando solo el primero en la lista (LIMIT 1). 

62. SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1; 

**Rta:** La consulta tiene como objetivo identificar el auto más alquilado en términos de marca y modelo. Para ello, une las tablas AutoPLSQL y AlquilerPLSQL mediante el campo id_auto, cuenta el número total de alquileres para cada combinación de marca y modelo de auto, y agrupa los resultados por estos campos. Luego, ordena los autos de manera descendente según la frecuencia de alquileres y limita la salida al auto más popular, mostrando así solo la marca y el modelo del auto que ha sido alquilado con mayor frecuencia. 

63. SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1; 

**Rta:** Esta consulta determina la sucursal con el mayor número de alquileres en la base de datos. Une las tablas SucursalPLSQL y AlquilerPLSQL mediante id_sucursal, cuenta el número total de alquileres para cada sucursal, agrupa los resultados por el nombre de la sucursal, y luego los ordena en orden descendente para mostrar solo la sucursal con la mayor cantidad de alquileres. 

64. SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; 

**Rta:** Identifica el mes del año en el que se han realizado más alquileres. Extrae el mes de la columna fecha_inicio de todos los registros en AlquilerPLSQL, cuenta el número de alquileres por mes, agrupa los resultados por mes y selecciona el mes con el mayor número de alquileres.

65. SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; 

**Rta:** Esta consulta busca determinar el día de la semana más popular para alquileres. Utiliza la función EXTRACT(DAYOFWEEK FROM fecha_inicio) para obtener el día de la semana de cada alquiler, cuenta y agrupa estos alquileres por día de la semana, y luego muestra el día con el mayor número de alquileres.

66. SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1; 

**Rta:** Encuentra el alquiler más caro en AlquilerPLSQL ordenando todos los alquileres por el campo precio de mayor a menor y limitando el resultado al registro con el precio más alto.

67. SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1; 

**Rta:** Esta consulta muestra el alquiler más barato en la tabla AlquilerPLSQL, ordenando los alquileres de menor a mayor precio y mostrando el registro con el precio más bajo.

68. SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; 

**Rta:** Esta consulta busca en la tabla ClientePLSQL los clientes cuyo nombre contiene 'Juan' y que tienen una 'fecha_inicio' entre el 1 y el 30 de septiembre de 2023. Sin embargo, hay un error conceptual en la consulta, ya que la tabla de clientes no contiene un campo como fecha_inicio.

69. SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';

**Rta:** Esta consulta intenta seleccionar la marca, el modelo y el año de los autos de la tabla AutoPLSQL cuyo precio es menor a 10,000 y que tienen una 'fecha_inicio' entre el 1 y el 30 de septiembre de 2023. Al igual que en la consulta anterior. Además, la columna fecha_inicio pertenece a la tabla AlquilerPLSQL, no a la tabla
AutoPLSQL.

