# Guía Completa de SQL: Comandos, Cláusulas y Funciones

Esta guía divide el lenguaje SQL en sus categorías principales, explicando el uso de cada comando junto con un ejemplo práctico de implementación.

---

## 1. DML (Data Manipulation Language)
Se usan para consultar, agregar, modificar o eliminar la información dentro de las tablas.

### `SELECT`
* **Uso:** Recupera datos de una o más tablas. Es el comando base para cualquier consulta.
```sql
-- Trae el nombre y la edad de todos los clientes
SELECT Nombre, Edad FROM Clientes;
```

### `INSERT INTO`
* **Uso:** Agrega nuevos registros (filas) a una tabla.
```sql
-- Agrega un nuevo cliente especificando las columnas
INSERT INTO Clientes (Nombre, Apellido, Edad) 
VALUES ('Juan', 'Pérez', 30);
```

### `UPDATE`
* **Uso:** Modifica los datos de registros que ya existen. **Importante:** Siempre debe llevar la cláusula `WHERE`, de lo contrario, modificará todas las filas.
```sql
-- Cambia la edad a 31 solo para el cliente Juan Pérez
UPDATE Clientes 
SET Edad = 31 
WHERE Nombre = 'Juan' AND Apellido = 'Pérez';
```

### `DELETE`
* **Uso:** Elimina registros completos de una tabla. Requiere un `WHERE` para no vaciar toda la tabla.
```sql
-- Elimina a los clientes que tengan menos de 18 años
DELETE FROM Clientes 
WHERE Edad < 18;
```

---

## 2. Cláusulas, Operadores y JOINs
Acompañan al `SELECT` para filtrar, ordenar, agrupar y cruzar información.

### `WHERE`
* **Uso:** Establece condiciones para filtrar qué filas deben devolverse.
```sql
SELECT * FROM Productos WHERE Precio > 1000;
```

### `ORDER BY`
* **Uso:** Ordena los resultados de manera ascendente (`ASC`, por defecto) o descendente (`DESC`).
```sql
SELECT Nombre, Precio FROM Productos ORDER BY Precio DESC;
```

### `GROUP BY` y `HAVING`
* **Uso:** `GROUP BY` agrupa filas con valores idénticos para calcular resúmenes. `HAVING` filtra esos grupos formados (es el equivalente al `WHERE` pero para grupos).
```sql
SELECT Categoria, COUNT(*) as Total_Productos
FROM Productos
GROUP BY Categoria
HAVING COUNT(*) > 5;
```

### `JOIN` (INNER, LEFT, RIGHT)
* **Uso:** Combina filas de dos o más tablas basándose en una columna en común (generalmente usando `ON`).
```sql
-- Trae el nombre de la persona y el nombre de la ciudad donde vive
SELECT P.Nombre, C.Nombre_Ciudad
FROM Personas P
INNER JOIN Ciudades C ON P.ID_Ciudad = C.ID_Ciudad;
```

---

## 3. Funciones de Agregación
Realizan cálculos sobre un conjunto de valores y devuelven un único resultado. Se usan casi siempre junto a `GROUP BY`.

### `COUNT()`
* **Uso:** Cuenta la cantidad de filas o registros no nulos.
```sql
SELECT COUNT(*) FROM Empleados WHERE ID_Departamento = 10;
```

### `SUM()` y `AVG()`
* **Uso:** `SUM` suma los valores de una columna numérica. `AVG` calcula el promedio.
```sql
SELECT SUM(Sueldo) AS Total_Sueldos, AVG(Sueldo) AS Promedio FROM Empleados;
```

### `MAX()` y `MIN()`
* **Uso:** Encuentran el valor máximo o mínimo de una columna (sirve para números, fechas y textos).
```sql
SELECT MAX(Precio) AS Mas_Caro, MIN(Precio) AS Mas_Barato FROM Productos;
```

---

## 4. Funciones de Texto (Strings)
Sirven para manipular cadenas de caracteres.

### `CONCAT()`
* **Uso:** Une dos o más textos en una sola columna.
```sql
SELECT CONCAT(Nombre, ' ', Apellido) AS Nombre_Completo FROM Asociados;
```

### `UPPER()` y `LOWER()`
* **Uso:** Convierte un texto a todo MAYÚSCULAS o todo minúsculas.
```sql
SELECT UPPER(Apellido) AS Apellido_Mayus, LOWER(Email) AS Correo FROM Usuarios;
```

### `SUBSTRING()`
* **Uso:** Extrae una parte específica de un texto.
```sql
SELECT SUBSTRING(Telefono, 1, 3) AS Codigo_Area FROM Contactos;
```

---

## 5. Funciones Matemáticas
Operan sobre datos numéricos.

### `ROUND()`
* **Uso:** Redondea un número a una cantidad específica de decimales.
```sql
SELECT ROUND(Precio, 2) AS Precio_Final FROM Carrito;
```

### `CEIL()` y `FLOOR()`
* **Uso:** `CEIL` redondea hacia arriba al entero más próximo. `FLOOR` redondea hacia abajo.
```sql
SELECT CEIL(4.2), FLOOR(4.8); -- Devuelven 5 y 4 respectivamente.
```

---

## 6. Funciones de Fecha y Hora

### `CURRENT_DATE()` o `GETDATE()`
* **Uso:** Devuelve la fecha actual del sistema.
```sql
INSERT INTO Ventas (ID_Venta, Fecha) VALUES (101, CURRENT_DATE());
```

### `YEAR()`, `MONTH()`, `DAY()`
* **Uso:** Extraen el año, mes o día de una fecha.
```sql
SELECT Nombre FROM Clientes WHERE YEAR(Fecha_Nacimiento) = 1990;
```

---

## 7. DDL (Data Definition Language)
Se usan para definir o modificar la estructura de la base de datos, no los datos en sí.

### `CREATE TABLE`
* **Uso:** Crea una nueva tabla.
```sql
CREATE TABLE Empleados (
    ID INT PRIMARY KEY,
    Nombre VARCHAR(50),
    Sueldo DECIMAL(10,2)
);
```

### `ALTER TABLE`
* **Uso:** Modifica la estructura de una tabla existente.
```sql
ALTER TABLE Empleados ADD FechaIngreso DATE;
```

### `DROP TABLE` y `TRUNCATE TABLE`
* **Uso:** `DROP` elimina la tabla por completo (estructura y datos). `TRUNCATE` borra todos los datos, pero deja la tabla vacía.
```sql
TRUNCATE TABLE Empleados; -- Borra datos
DROP TABLE Empleados;     -- Borra estructura y datos
```

---

## 8. TCL (Transaction Control Language)
Controlan los cambios realizados por los comandos DML.

### `COMMIT`
* **Uso:** Guarda de forma permanente todos los cambios.
```sql
DELETE FROM Carrito WHERE Estado = 'Abandonado';
COMMIT; 
```

### `ROLLBACK`
* **Uso:** Deshace todos los cambios realizados en la transacción actual.
```sql
UPDATE Cuentas SET Saldo = 0; 
ROLLBACK; 
```

---

## 9. DCL (Data Control Language)
Gestionan la seguridad y los permisos.

### `GRANT` y `REVOKE`
* **Uso:** `GRANT` otorga permisos. `REVOKE` los quita.
```sql
GRANT SELECT ON Clientes TO analista;
REVOKE DELETE ON Clientes FROM analista;
```