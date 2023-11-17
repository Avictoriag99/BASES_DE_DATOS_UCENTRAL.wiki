# CUADERNO PL/SQL

## EJERCICIOS TERCER CICLO (81-90):

70. CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central'; 

**Rta:** Este comando crea una vista llamada vista_clientes_alquilados_sucursal. La vista selecciona los nombres de los clientes (c.nombre), la marca y el modelo de los autos alquilados (a.marca, a.modelo) de las tablas ClientePLSQL, AlquilerPLSQL y SucursalPLSQL. La unión se hace en base a los identificadores de clientes (id_cliente) y sucursales (id_sucursal). 

71. CREATE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27'; 

**Rta:** Esta instrucción crea una vista llamada vista_autos_alquilados_cliente_fecha. La vista muestra la marca y el modelo de los autos (a.marca, a.modelo) que han sido alquilados por el cliente con id_cliente = 1 en la fecha especificada '2023-09-27'.

72. CREATE VIEW vista_alquileres_mas_7dias AS SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7; 

**Rta:** Esta vista, vista_alquileres_mas_7dias, muestra todos los registros de la tabla AlquilerPLSQL donde la duración del alquiler es superior a 7 días. La duración se calcula restando fecha_inicio de fecha_fin.

73. CREATE VIEW vista_clientes_mas_alquileres AS SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC; 

**Rta:** Crea la vista vista_clientes_mas_alquileres, mostrando el nombre del cliente y el número total de alquileres realizados. Agrupa los resultados por el nombre del cliente y los ordena de mayor a menor según el número de alquileres.

74. CREATE VIEW vista_autos_mas_alquileres AS SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC; 

**Rta:** Esta sentencia crea una vista llamada "vista_autos_mas_alquileres". Esta vista realiza una consulta que se une (JOIN) a dos tablas, "AutoPLSQL" y "AlquilerPLSQL", utilizando la condición de que el "id_auto" en la tabla "AutoPLSQL" sea igual al "id_auto" en la tabla "AlquilerPLSQL". Luego, se agrupan los resultados por la columna "marca" y "modelo" de la tabla "AutoPLSQL", contando cuántos registros hay para cada grupo y devolviendo ese recuento como "numero_alquileres". Finalmente, se ordenan los resultados en orden descendente según el recuento de alquileres.

75. CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC; 

**Rta:** Esta sentencia crea una vista llamada "vista_sucursales_mas_alquileres". Similar a la vista anterior, realiza una consulta que se une a las tablas "SucursalPLSQL" y "AlquilerPLSQL" utilizando la condición de que el "id_sucursal" en la tabla "SucursalPLSQL" sea igual al "id_sucursal" en la tabla "AlquilerPLSQL". Luego, se agrupan los resultados por la columna "nombre" de la tabla "SucursalPLSQL", contando cuántos registros hay para cada grupo y devolviendo ese recuento como "numero_alquileres". Finalmente, se ordenan los resultados en orden descendente según el recuento de alquileres.

76. CREATE VIEW vista_meses_mas_alquileres AS SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC;

**Rta:** Esta vista realiza una consulta en la tabla "AlquilerPLSQL" utilizando la función "EXTRACT" para extraer el mes (en formato numérico) de la columna "fecha_inicio". Luego, se agrupan los resultados por el mes extraído, contando cuántos registros hay para cada grupo y devolviendo ese recuento como "numero_alquileres". Finalmente, se ordenan los resultados en orden descendente según el recuento de alquileres.
 
77. CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC; 

**Rta:** Esta vista realiza una consulta en la tabla "AlquilerPLSQL" utilizando la función "EXTRACT" para extraer el día de la semana (en formato numérico) de la columna "fecha_inicio". Luego, se agrupan los resultados por el día de la semana extraído, contando cuántos registros hay para cada grupo y devolviendo ese recuento como "numero_alquileres". Finalmente, se ordenan los resultados en orden descendente según el recuento de alquileres.

78. CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC; 

**Rta:** Esta sentencia crea una vista llamada "vista_alquileres_mas_caros". La vista simplemente selecciona todos los registros de la tabla "AlquilerPLSQL" y los ordena en orden descendente según la columna "precio". Esto mostrará los registros de alquiler en orden de mayor a menor precio.

79. CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;

**Rta:** Esta código crea una vista llamada "vista_alquileres_mas_baratos". Similar a la vista anterior, selecciona todos los registros de la tabla "AlquilerPLSQL" y los ordena en orden ascendente según la columna "precio". Esto mostrará los registros de alquiler en orden de menor a mayor precio.
