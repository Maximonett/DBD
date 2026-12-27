# Guía Completa de Funciones en SQL

Las funciones en SQL te permiten realizar cálculos sobre los datos, manipular textos y formatear resultados. Se dividen en varias categorías principales.

---

## 1. Funciones de Agregación (Agrupación)
Estas funciones operan sobre un conjunto de valores y devuelven un único valor de resumen. Se usan muchísimo junto con `GROUP BY`.

### `COUNT()`
* **Uso:** Cuenta el número de filas que coinciden con una condición.
* **Ejemplo:** Saber cuántos clientes hay en total.
```sql
SELECT COUNT(*) AS Total_Clientes FROM Clientes;
```

### `SUM()`
* **Uso:** Suma todos los valores de una columna numérica.
* **Ejemplo:** Calcular el total de ventas de un mes.
```sql
SELECT SUM(Total_Factura) AS Ingresos_Totales FROM Ventas WHERE Mes = 'Octubre';
```

### `AVG()`
* **Uso:** Calcula el promedio (media aritmética) de una columna numérica.
* **Ejemplo:** Conocer el salario promedio de los empleados.
```sql
SELECT AVG(Salario) AS Salario_Promedio FROM Empleados;
```

### `MAX()` y `MIN()`
* **Uso:** Encuentran el valor más alto (`MAX`) o el más bajo (`MIN`) de una columna. Sirve para números, fechas o texto (alfabético).
* **Ejemplo:** Encontrar el producto más caro y el más barato.
```sql
SELECT MAX(Precio) AS Mas_Caro, MIN(Precio) AS Mas_Barato FROM Productos;
```

---

## 2. Funciones de Texto (Strings)
Sirven para manipular cadenas de caracteres. Muy útiles para limpiar y formatear datos visualmente.

### `CONCAT()`
* **Uso:** Une (concatena) dos o más textos en una sola columna.
* **Ejemplo:** Unir nombre y apellido en una columna "Nombre Completo".
```sql
SELECT CONCAT(Nombre, ' ', Apellido) AS Nombre_Completo FROM Asociados;
```

### `UPPER()` y `LOWER()`
* **Uso:** Convierte un texto a todo MAYÚSCULAS (`UPPER`) o todo minúsculas (`LOWER`).
* **Ejemplo:** Estandarizar la visualización de los correos electrónicos.
```sql
SELECT UPPER(Apellido) AS Apellido_Mayus, LOWER(Email) AS Correo FROM Usuarios;
```

### `LENGTH()` (o `LEN()` en SQL Server)
* **Uso:** Devuelve la cantidad de caracteres que tiene un texto.
* **Ejemplo:** Encontrar contraseñas que sean muy cortas.
```sql
SELECT Username FROM Cuentas WHERE LENGTH(Password) < 8;
```

### `SUBSTRING()`
* **Uso:** Extrae una parte específica de un texto. (Se indica la columna, la posición de inicio y cuántos caracteres extraer).
* **Ejemplo:** Obtener solo los primeros 3 números de un teléfono (código de área).
```sql
SELECT SUBSTRING(Telefono, 1, 3) AS Codigo_Area FROM Contactos;
```

### `REPLACE()`
* **Uso:** Reemplaza una parte de un texto por otra.
* **Ejemplo:** Cambiar la palabra "Avenida" por "Av." en las direcciones.
```sql
SELECT REPLACE(Direccion, 'Avenida', 'Av.') AS Direccion_Corta FROM Locales;
```

---

## 3. Funciones Matemáticas
Operan sobre datos numéricos para redondear o calcular valores específicos.

### `ROUND()`
* **Uso:** Redondea un número a una cantidad específica de decimales.
* **Ejemplo:** Redondear un precio a 2 decimales.
```sql
SELECT ROUND(Precio_Calculado, 2) AS Precio_Final FROM Carrito;
```

### `CEIL()` y `FLOOR()`
* **Uso:** `CEIL()` siempre redondea un decimal hacia ARRIBA al entero más próximo. `FLOOR()` siempre redondea hacia ABAJO.
* **Ejemplo:** 
```sql
SELECT CEIL(4.2), FLOOR(4.8); 
-- Resultado: CEIL devuelve 5, FLOOR devuelve 4.
```

### `ABS()`
* **Uso:** Devuelve el valor absoluto (positivo) de un número.
* **Ejemplo:** Ver la diferencia en dinero sin importar si es pérdida o ganancia.
```sql
SELECT ABS(Balance_Cuenta) FROM Finanzas;
```

---

## 4. Funciones de Fecha y Hora
Varían un poco dependiendo del motor de base de datos (MySQL, SQL Server, PostgreSQL), pero la lógica es la misma.

### `CURRENT_DATE()` o `GETDATE()`
* **Uso:** Devuelve la fecha (y hora) actual del sistema.
* **Ejemplo:** Registrar el momento exacto en que se hace una compra.
```sql
INSERT INTO Ventas (ID_Venta, Fecha) VALUES (101, CURRENT_DATE());
```

### `YEAR()`, `MONTH()`, `DAY()`
* **Uso:** Extraen solo el año, el mes o el día de una fecha completa.
* **Ejemplo:** Buscar a los clientes que nacieron en 1990.
```sql
SELECT Nombre FROM Clientes WHERE YEAR(Fecha_Nacimiento) = 1990;
```

### `DATEDIFF()`
* **Uso:** Calcula la diferencia (en días, meses o años) entre dos fechas.
* **Ejemplo:** Saber cuántos días pasaron desde un alquiler.
```sql
-- La sintaxis exacta puede variar por motor, en MySQL es:
SELECT DATEDIFF(CURRENT_DATE(), Fecha_Alquiler) AS Dias_Transcurridos FROM Alquileres;
```