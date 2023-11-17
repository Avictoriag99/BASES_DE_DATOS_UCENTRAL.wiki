# CUADERNO PL/SQL

## EJERCICIOS TERCER CICLO (91-100):

80. CREATE TRIGGER trg_insert_auto BEFORE INSERT ON AutoPLSQL FOR EACH ROW BEGIN - - Actualizar el número de autos disponibles UPDATE AutoPLSQL SET numero_disponibles = numero_disponibles + 1 WHERE id_auto = NEW.id_auto; END;

**Rta:** Este trigger, denominado "TRG_INSERT_AUTO," se ejecuta previo a una inserción en la tabla "AutoPLSQL." Su principal objetivo es actualizar el contador de autos disponibles en la tabla "AutoPLSQL" durante el proceso de inserción. No obstante, el trigger presenta un error relacionado con la actualización de la columna "numero_disponibles" debido a que dicha columna no existe en la estructura de la tabla "AutoPLSQL."

81. CREATE TRIGGER trg_delete_auto BEFORE DELETE ON AutoPLSQL FOR EACH ROW BEGIN -- Actualizar el número de autos disponibles UPDATE AutoPLSQL SET numero_disponibles = numero_disponibles - 1 WHERE id_auto = OLD.id_auto; END;

**Rta:** Este trigger denominado "trg_delete_auto" se activa antes de ejecutar una operación de eliminación (DELETE) en la tabla "AutoPLSQL." Su tarea principal es modificar la cantidad de autos disponibles en la tabla. Sin embargo, el trigger presenta un error en la actualización de la columna "numero_disponibles" debido a que dicha columna no está presente en la estructura de la tabla "AutoPLSQL."

82. CREATE TRIGGER trg_update_auto BEFORE UPDATE ON AutoPLSQL FOR EACH ROW BEGIN -- Actualizar el número de autos disponibles IF NEW.numero_disponibles != OLD.numero_disponibles THEN UPDATE AutoPLSQL SET numero_disponibles = NEW.numero_disponibles WHERE id_auto = NEW.id_auto; END IF; END;

**Rta:** El trigger "trg_update_auto" se activa antes de llevar a cabo una operación de actualización (UPDATE) en la tabla "AutoPLSQL." Su principal tarea es actualizar la cantidad de autos disponibles en la tabla, pero únicamente cuando el valor de "numero_disponibles" ha experimentado un cambio en la fila que está siendo actualizada. Sin embargo, el trigger presenta un error en la actualización de la columna "numero_disponibles" debido a que dicha columna no está definida en la tabla "AutoPLSQL."

83. CREATE TRIGGER trg_insert_cliente BEFORE INSERT ON ClientePLSQL FOR EACH ROW BEGIN -- Actualizar el número de clientes UPDATE ClientePLSQL SET numero_clientes = numero_clientes + 1; END;

**Rta:** El trigger "trg_insert_cliente" se activa previo a la ejecución de una operación de inserción (INSERT) en la tabla "ClientePLSQL." Su finalidad es mantener actualizado el contador de clientes en la tabla cada vez que se inserta una nueva fila. No obstante, el trigger presenta un error en la actualización de la columna "numero_clientes" debido a que dicha columna no está presente en la estructura de la tabla "ClientePLSQL."

84. CREATE TRIGGER trg_delete_cliente BEFORE DELETE ON ClientePLSQL FOR EACH ROW BEGIN -- Actualizar el número de clientes UPDATE ClientePLSQL SET numero_clientes = numero_clientes - 1; END;

**Rta:** El trigger "trg_delete_cliente" se activa antes de llevar a cabo una operación de eliminación (DELETE) en la tabla "ClientePLSQL." Su propósito es mantener actualizado el contador de clientes en la tabla cada vez que se elimina una fila. Sin embargo, el trigger contiene un error en la actualización de la columna "numero_clientes" debido a que dicha columna no está definida en la estructura de la tabla "ClientePLSQL."

85. CREATE TRIGGER trg_update_cliente BEFORE UPDATE ON ClientePLSQL FOR EACH ROW BEGIN -- Actualizar el número de clientes IF NEW.numero_alquileres != OLD.numero_alquileres THEN UPDATE ClientePLSQL SET numero_alquileres = NEW.numero_alquileres WHERE id_cliente = NEW.id_cliente; END IF; END;

**Rta:** El trigger "trg_update_cliente" se activa antes de llevar a cabo una operación de actualización (UPDATE) en la tabla "ClientePLSQL." Su objetivo es mantener actualizado el contador de alquileres de un cliente en la tabla cuando se modifica este valor en una fila. No obstante, el trigger contiene un error en la actualización de la columna "numero_alquileres" debido a que dicha columna no está definida en la estructura de la tabla "ClientePLSQL."

86. CREATE PROCEDURE proc_calcular_precio_alquiler ( IN id_alquiler INT, IN id_auto INT, IN fecha_inicio DATE, IN fecha_fin DATE ) AS BEGIN -- Calcular el precio del alquiler DECLARE precio_base NUMERIC(10, 2); dias_alquiler INT; BEGIN precio_base := (SELECT precio FROM AutoPLSQL WHERE id_auto = id_auto); dias_alquiler := (fecha_fin - fecha_inicio) + 1; SET NEW.precio = precio_base * dias_alquiler; END; END;

**Rta:** El procedimiento almacenado "proc_calcular_precio_alquiler" está diseñado para calcular el costo de un alquiler de automóvil basándose en la fecha de inicio, la fecha de finalización y el precio base del automóvil. Sin embargo, se ha detectado un error en el procedimiento, ya que la sintaxis utilizada parece estar dirigida a SQL Server en lugar de Oracle PL/SQL. Además, la consulta intenta hacer uso de la columna "precio" en las tablas "AlquilerPLSQL" y "AutoPLSQL," pero estas tablas no contienen una columna con ese nombre. Por lo tanto, es necesario corregir tanto la sintaxis como la referencia a las columnas correctas para que el procedimiento funcione adecuadamente en el entorno de Oracle PL/SQL.

87. CREATE PROCEDURE proc_listar_alquileres_cliente ( IN id_cliente INT ) AS BEGIN -- Listar los alquileres del cliente SELECT * FROM AlquilerPLSQL WHERE id_cliente = id_cliente; END;

**Rta:** El procedimiento almacenado "proc_listar_alquileres_cliente" tiene como objetivo proporcionar una lista de los alquileres realizados por un cliente específico en la base de datos. Sin embargo, se ha identificado un error en el procedimiento, ya que la sintaxis utilizada parece estar dirigida a SQL Server en lugar de Oracle PL/SQL. Para que el procedimiento funcione adecuadamente en el entorno de Oracle, es necesario corregir la sintaxis y adaptarla a las normas y funciones específicas de Oracle PL/SQL. Esto garantizará que el procedimiento pueda recuperar con precisión la lista de alquileres para el cliente en cuestión.

88. CREATE PROCEDURE proc_listar_autos_sucursal ( IN id_sucursal INT ) AS BEGIN -- Listar los autos de la sucursal SELECT * FROM AutoPLSQL WHERE id_sucursal = id_sucursal; END;

**Rta:** El procedimiento almacenado "proc_listar_autos_sucursal" está destinado a enumerar los automóviles asociados a una sucursal particular en la base de datos, utilizando el ID de sucursal como parámetro de entrada. Sin embargo, se han detectado dos errores en el procedimiento. En primer lugar, la sintaxis utilizada parece estar dirigida a SQL Server en lugar de Oracle PL/SQL, lo que debe corregirse para que sea compatible con el entorno de Oracle. En segundo lugar, se menciona la columna "id_sucursal," que no existe en la tabla "AutoPLSQL." Es necesario ajustar el procedimiento para que utilice las columnas y la sintaxis correctas de Oracle PL/SQL, y así pueda listar los automóviles asociados a la sucursal de manera adecuada.

89. CREATE PROCEDURE proc_agregar_auto ( IN marca VARCHAR(255), IN modelo VARCHAR(255), IN ano INT, IN numero_disponibles INT ) AS BEGIN -- Insertar un nuevo auto INSERT INTO AutoPLSQL (marca, modelo, ano, numero_disponibles) VALUES (marca, modelo, ano, numero_disponibles); END;

**Rta:** El procedimiento almacenado "proc_agregar_auto" tiene la función de registrar un nuevo automóvil en la base de datos. Para llevar a cabo esta acción, es necesario proporcionar los parámetros de marca, modelo, año y cantidad de unidades disponibles de este automóvil como entrada. No obstante, se ha identificado un error en el procedimiento, ya que la sintaxis empleada parece estar diseñada para SQL Server en lugar de ser compatible con Oracle PL/SQL. Es necesario corregir la sintaxis para asegurar que el procedimiento funcione correctamente en el entorno de Oracle PL/SQL.

90. CREATE PROCEDURE proc_eliminar_auto ( IN id_auto INT ) AS BEGIN -- Eliminar un auto DELETE FROM AutoPLSQL WHERE id_auto = id_auto; END;

**Rta:** Este codigo crea un procedimiento almacenando denominado proc_eliminar_auto que cuenta un parametro de entrada id auto de tipo INT, se diseño para eliminar un registro de la tabla AutoPLSQL con el id_auto, sin embargo genera error debido a un error de sintaxis:

`CREATE PROCEDURE proc_eliminar_auto ( IN id_auto INT ) AS BEGIN proc_eliminar_auto (); END;`