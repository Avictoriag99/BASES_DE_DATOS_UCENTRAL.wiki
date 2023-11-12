# CUADERNO PL/SQL

## EJERCICIOS PRIMER CICLO (1-30)

### 1. Consultas Básicas:

Las consultas mencionadas en la presente sección son diseñadas para recuperar y exhibir de manera completa todos los registros que se encuentran almacenados dentro de las tablas que se especifican después de la palabra clave "FROM" en las instrucciones SQL. Cada una de estas sentencias SELECT, que son parte integral de las consultas, tiene la función de extraer y presentar ante el usuario la totalidad de los datos contenidos en la tabla correspondiente. Esto implica que no se excluye ningún dato o registro; en cambio, se asegura que cada elemento almacenado en la tabla sea recuperado y mostrado, proporcionando una vista completa del contenido de la tabla.

1.1. Mostrar todos los clientes en la tabla "Cliente" (1).
**Rta:** `SELECT * FROM ClientePLSQL;`

1.2. Mostrar todos los autos en la tabla "Auto" (2).
**Rta:** `SELECT * FROM AutoPLSQL;`

1.3. Mostrar todos los alquileres en la tabla "Alquiler" (3).
**Rta:** `SELECT * FROM AlquilerPLSQL;`

1.4. Mostrar todas las sucursales en la tabla "Sucursal" (4).
**Rta:** `SELECT * FROM SucursalPLSQL;`

1.5. Mostrar todas las reservas en la tabla "Reserva" (5).
**Rta:** `SELECT * FROM ReservaPLSQL;`

### 2. Filtros y Ordenamiento:

En la presente sección se realizaran las consultas de filtrado y ordenamiento, acompañadas de una breve descripción del funcionamiento de la consulta, cada consulta utiliza el comando SELECT para buscar y recopilar datos específicos de la base de datos, aplicando filtros y condiciones adecuadas para aislar solo aquellos registros que cumplen con los criterios establecidos.

2.1. Mostrar los clientes que se llaman "Juan" (6).

**Rta:** Esta consulta selecciona y muestra la información completa de aquellos clientes en la base de datos cuyos nombres coinciden exactamente con "Juan". Se extraen todos los detalles disponibles de estos clientes desde la tabla ClientePLSQL.

`SELECT * FROM ClientePLSQL WHERE nombre = 'Juan';`

2.2. Mostrar los autos de marca "Toyota" (7).

**Rta:** Esta instrucción SQL se centra en recuperar y visualizar toda la información relativa a los autos que tienen "Toyota" como su marca. Recopila datos de cada auto Toyota desde la tabla AutoPLSQL.

`SELECT * FROM AutoPLSQL WHERE marca = 'Toyota';`

2.3. Mostrar los alquileres que ocurrieron después de una fecha específica (8).

**Rta:** Esta consulta está diseñada para filtrar y presentar todos los registros de alquiler que comenzaron después de una fecha determinada, en este caso, el 1 de enero de 2023. Extrae los detalles de estos alquileres de la tabla AlquilerPLSQL.

`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio > TO_DATE('2023-01-01', 'YYYY-MM-DD');`

2.4. Mostrar las sucursales ubicadas en "Madrid" (9).

**Rta:** Aquí, el código busca y muestra todos los registros de sucursales ubicadas específicamente en la ciudad de Madrid. La consulta accede a la tabla SucursalPLSQL y filtra las sucursales según su ubicación.

`SELECT * FROM SucursalPLSQL WHERE ciudad = 'Madrid';`

2.5 Mostrar las reservas realizadas por un cliente específico (10).

**Rta:** Esta instrucción SQL está formulada para identificar y mostrar todas las reservas que han sido realizadas por un cliente específico, identificado por su id_cliente.

`SELECT * FROM ReservaPLSQL WHERE id_cliente = (CAMBIAR POR EL ID A CONSULTAR);`

### 3. Join y Relaciones:

3.1. Mostrar los alquileres con los nombres de los clientes y las marcas de los autos (11).

**Rta:** Esta consulta está diseñada para combinar información de tres tablas: alquileres, clientes y autos. El objetivo es mostrar una lista de alquileres, incluyendo las fechas de inicio y fin, junto con los nombres de los clientes que los realizaron y las marcas de los autos alquilados. Se logra mediante la unión de las tablas pertinentes basándose en sus relaciones clave.

`SELECT a.fecha_inicio, a.fecha_fin, c.nombre, au.marca
FROM AlquilerPLSQL a
JOIN ClientePLSQL c ON a.id_cliente = c.id_cliente
JOIN AutoPLSQL au ON a.id_auto = au.id_auto;`

3.2. Mostrar los clientes que han realizado reservas en una sucursal específica (12).

**Rta:** Aquí, el enfoque es identificar a los clientes que han hecho reservas en una sucursal determinada. La consulta vincula las tablas de clientes y reservas para filtrar aquellos clientes que corresponden a una sucursal específica, identificada por su nombre.

`SELECT DISTINCT c.nombre
FROM ClientePLSQL c
JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente
WHERE r.id_sucursal = (SELECT id_sucursal FROM SucursalPLSQL WHERE nombre = 'NombreSucursal');`

3.3. Mostrar los autos que han sido alquilados junto con los nombres de los clientes (13).

**Rta:** Esta consulta cruza datos entre las tablas de alquileres, clientes y autos para presentar una relación entre los autos alquilados y los clientes que los alquilaron. Se extraen y se muestran juntos los detalles de los autos (marca y modelo) y los nombres de los clientes asociados a cada alquiler.

`SELECT c.nombre, au.marca, au.modelo
FROM ClientePLSQL c
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente
JOIN AutoPLSQL au ON a.id_auto = au.id_auto;`

3.4.Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales (14).

**Rta:** La consulta tiene como objetivo proporcionar un panorama detallado de las reservas realizadas, incluyendo los nombres de los clientes que las hicieron y las ciudades de las sucursales donde se realizaron las reservas. Esto se logra uniendo las tablas de clientes, reservas y sucursales.

`SELECT c.nombre, s.ciudad, r.fecha_reserva
FROM ClientePLSQL c
JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente
JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal;`

3.5. Mostrar los clientes que no han realizado ninguna reserva (15).

**Rta:** Esta consulta especial utiliza una técnica de unión izquierda para identificar a aquellos clientes que no figuran en la tabla de reservas, lo que indica que no han realizado ninguna reserva. Se seleccionan solo los nombres de estos clientes, excluyendo a los que han hecho al menos una reserva.

`SELECT c.nombre
FROM ClientePLSQL c
LEFT JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente
WHERE r.id_reserva IS NULL;`

### 4. Agregación y Agrupamiento:

En las consultas desarrolladas en esta sección se utilizaran funciones de agregación como COUNT, AVG, y SUM para calcular estadísticas clave a partir de los datos. El agrupamiento (GROUP BY) es esencial para dividir los datos en subconjuntos lógicos sobre los cuales se calculan estas agregaciones. En algunos casos, como en la búsqueda del cliente con más alquileres, se utilizaran también ordenamiento (ORDER BY) y limitación de resultados (FETCH FIRST ROW ONLY) para identificar elementos específicos de interés. Estas técnicas son fundamentales en SQL para realizar análisis de datos complejos, permitiendo obtener insights a partir de grandes volúmenes de datos

4.1. Contar cuántos autos hay de cada marca en la tabla "Auto" (16).

**Rta:** Esta consulta utiliza la función COUNT(*) para contar el número total de autos para cada marca en la tabla AutoPLSQL. La cláusula GROUP BY marca agrupa los resultados por la columna marca, asegurando que el conteo se realice por cada marca diferente.

`SELECT marca, COUNT(*) AS cantidad
FROM AutoPLSQL
GROUP BY marca;`

4.2. Calcular la duración promedio de los alquileres (17).

**Rta:** Aquí, la función AVG calcula el promedio de la duración de los alquileres. La duración se determina restando fecha_inicio de fecha_fin para cada alquiler en la tabla AlquilerPLSQL.

`SELECT AVG(fecha_fin - fecha_inicio) AS duracion_promedio
FROM AlquilerPLSQL;`

4.3. Mostrar el número total de reservas realizadas en cada sucursal (18).

**Rta:** Esta consulta cuenta el número total de reservas (COUNT(*)) realizadas en cada sucursal. La agrupación se realiza por id_sucursal usando GROUP BY.

`SELECT id_sucursal, COUNT(*) AS total_reservas
FROM ReservaPLSQL
GROUP BY id_sucursal;`

4.4. Encontrar el cliente que ha realizado la mayor cantidad de alquileres (19).

**Rta:** Aquí, contamos el número de alquileres por cliente (COUNT(*)) y los agrupamos por id_cliente. Luego, ordenamos los resultados en orden descendente (ORDER BY cantidad_alquileres DESC) y seleccionamos el primero, que será el cliente con más alquileres.

`SELECT id_cliente, COUNT(*) AS cantidad_alquileres
FROM AlquilerPLSQL
GROUP BY id_cliente
ORDER BY cantidad_alquileres DESC
FETCH FIRST ROW ONLY;`

4.5. Calcular el promedio de años de los autos en la tabla "Auto" (20).

**Rta:** En esta consulta, se calcula el promedio de la antigüedad de los autos. Usamos EXTRACT(YEAR FROM SYSDATE) para obtener el año actual y lo restamos del año (ano) de cada auto en la tabla AutoPLSQL, luego calculamos el promedio con AVG.

`SELECT AVG(EXTRACT(YEAR FROM SYSDATE) - ano) AS promedio_anos
FROM AutoPLSQL;`

### 5. Subconsultas:

5.1. Mostrar los clientes que han realizado al menos una reserva (21).

**Rta:** Esta consulta selecciona los nombres de los clientes que han realizado al menos una reserva. Utiliza una subconsulta en la cláusula WHERE para identificar los id_cliente presentes en la tabla ReservaPLSQL, y luego selecciona solo esos clientes de la tabla ClientePLSQL.

`SELECT DISTINCT nombre
FROM ClientePLSQL
WHERE id_cliente IN (SELECT id_cliente FROM ReservaPLSQL);`

5.2. Mostrar los autos que no han sido alquilados aún (22).

**Rta:** La consulta identifica los autos que no han sido alquilados utilizando una subconsulta. La subconsulta crea una lista de id_auto de la tabla AlquilerPLSQL, y la consulta principal selecciona los autos de AutoPLSQL que no están en esa lista.

`SELECT marca, modelo
FROM AutoPLSQL
WHERE id_auto NOT IN (SELECT id_auto FROM AlquilerPLSQL);`

5.3. Encontrar los clientes que han alquilado el mismo auto más de una vez (23).

**Rta:** Esta consulta utiliza EXISTS y una subconsulta para identificar clientes que han alquilado el mismo auto más de una vez. La subconsulta agrupa los alquileres por id_auto y cuenta cuántas veces cada auto ha sido alquilado por el mismo cliente.

`SELECT c.nombre
FROM ClientePLSQL c
WHERE EXISTS (
  SELECT 1
  FROM AlquilerPLSQL a
  WHERE a.id_cliente = c.id_cliente
  GROUP BY a.id_auto
  HAVING COUNT(a.id_auto) > 1);`

5.4. Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven (24).

**Rta:** En esta consulta, se realizan JOIN entre las tablas ClientePLSQL, AlquilerPLSQL y SucursalPLSQL. Luego, se filtra para seleccionar solo aquellos clientes cuya dirección contenga el nombre de la ciudad de la sucursal donde realizaron el alquiler.

`SELECT DISTINCT c.nombre
FROM ClientePLSQL c
JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente
JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal
WHERE c.direccion LIKE '%' || s.ciudad || '%';`

5.5. Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva (25).

**Rta:** Esta consulta busca autos que han sido alquilados en sucursales donde también se han realizado reservas. Se une AutoPLSQL con AlquilerPLSQL y luego se usa una subconsulta en WHERE para filtrar solo aquellos alquileres realizados en sucursales presentes en ReservaPLSQL.

`SELECT DISTINCT a.marca, a.modelo
FROM AutoPLSQL a
JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto
WHERE al.id_sucursal IN (
  SELECT id_sucursal
  FROM ReservaPLSQL);`

### 6. Actualizaciones y Eliminaciones:

Para realizar actualizaciones y eliminaciones en una base de datos SQL, utilizaremos las instrucciones UPDATE y DELETE. A continuación, se presentan las consultas para los ejercicios propuestos y una breve descripción de cada uno:

6.1. Actualizar la dirección de un cliente específico (26).

**Rta:** Esta instrucción UPDATE modifica la columna direccion en la tabla ClientePLSQL para el cliente con un id_cliente específico. Se reemplaza la dirección actual por 'Nueva Direccion'.

`UPDATE ClientePLSQL
SET direccion = 'Nueva Direccion'
WHERE id_cliente = (REMPLAZAR POR EL ID A CONSULTAR);`

6.2. Eliminar un auto de la tabla "Auto" (27).

**Rta:** La instrucción DELETE se utiliza para eliminar un registro de la tabla AutoPLSQL. Se especifica qué registro eliminar mediante la condición WHERE id_auto = 789, que identifica el auto por su ID.

`DELETE FROM AutoPLSQL
WHERE id_auto = 789;`

6.3. Marcar una reserva como completada actualizando la fecha de fin (28).

**Rta:** En esta consulta UPDATE, se actualiza el campo fecha_fin de un registro específico en la tabla ReservaPLSQL (identificado por id_reserva = 789) a la fecha actual del sistema (SYSDATE), marcando así la reserva como completada.

`UPDATE ReservaPLSQL
SET fecha_fin = SYSDATE
WHERE id_reserva = 789;`

6.4. Eliminar todas las reservas realizadas por un cliente específico (29).

**Rta:** Esta instrucción DELETE elimina todos los registros de la tabla ReservaPLSQL que corresponden a un cliente específico, identificado por su id_cliente (en este caso, 789).

`DELETE FROM ReservaPLSQL
WHERE id_cliente = 789;`

6.5. Actualizar el año de un auto en la tabla "Auto" (30).

**Rta:** La consulta UPDATE modifica el año (ano) de un registro específico en la tabla AutoPLSQL. El auto a modificar se identifica por su id_auto (en este caso, 789), y se establece su año a 2020.

`UPDATE AutoPLSQL
SET año = 2023
WHERE id_auto = 789;`