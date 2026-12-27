# Modelo Fisico Relacional

*** Las relaciones son las tablas ***

### ¿Que son las tablas o relaciones?

Tabla Personas (Entidad)

DNI | Apellido |Nombre | FechaNac
---------------------------------
---------------------------------
* Tablas o Relaciones 
* Los atributos son columnas
* Las Filas o Tuplas 
* Cada dato tiene un nombre y un tipo (integer, String, DateTime). 
* Dominio es el rango de valores posibles dentro de un tipo. Son las restricciones que va a tener, un rango.

PERSONAS=(DNI,APELLIDO,NOMBRE,FECHNAC) , el DNI es la clave primaria.

Tabla ALUMNOS 

DNI | Apellido |Nombre | FechaNac| Legajo
-----------------------------------------
-----------------------------------------

- ahora tengo 2 claves candidatas DNI y LEGAJO, de todas las candidatas elijo una sola clave primaria.

Tabla MATERIAS (codigo,nombre) 

- Cursan va a poseer un cardiinal N -> N , simpre se usa la cardimalidad maxima con la maxima.

CURSAN=(LEGJO,CODIGO,AÑO) hay que poner un clave primaria para esta tupla o fila... por eso debo definir.
(1,DBD,2026)
(2,DBD,2026)

- Las tres juntas pueden ser un identificador univoco...
- Si la regla de negocio define que solo se puede cursar una sola vez por año una materia
se podria usar solo COD y nombre

ES_CORRELATIVA=(CODIGO_CORRELATIVA,COD) 

* las dos atributos son clave primaria
CODIGO_CORRELATIVA|CODIGO
FOD               |DBD
DBD               |TTPS
DBD               |ISO
ISO               |Redes



* Si la cardinalidad (0,1) ---Las cardinalidades son deterministicas--
[ALUMNOS] --(0,N)<Cursan> --(0,N). (N,N)[MATERIAS] solo necesito CURSAN=(Legajo)
Con esta cardinalidad puedo modelar sin la tabla de relacion Cursan , que sean todos atribustos de alumno.Pero si tengo que buscar los alumnnos que cursan tengo que recorrer todos los que no cursan y es mas procesamiento.
Con la relacion Cursan puedo ver solo a los que cursan.
Las relaciones dependen del dominio si tengo mas cursan que no cursan me conviene no tener relacion.

[ALUMNOS] --(1,1)<Cursan> --(0,N)[MATERIAS](1,N)(todos los alumno cursan) me conviene mas no tener la relacion. 

[ALUMNOS] --(1,1)<Cursan> --(1,1)[MATERIAS] (1,1)

[ALUMNOS] --(0,1)<Cursan> --(0,1)[MATERIAS] (1,1)

### CLAVE FORANEA es una clave primaria que se encuntra en un tabla que no es la propia y da referencia. 

## Relaciones Ternarias

AULAS=(nro)
CURSAN=(Legajo,COD,Ano,Nro) siempre necesito una variable menos para poder detereminar una tupla. Si hay mas de una aula por una materia voy necesitar agregar nro de aulas como otro identificador mas. Si solo se se puede cuersar en un sola aula porque solo hay un horario el id es solo (Legajo,COD,Ano,Nro).


[EncabezadoFactura] --- (1,N)--<Tiene>--(1,1) [Renglones Fact] 
(Fecha, nro)                                    (cant,codProd)                                

EncabezadoFactura=(Fecha,nro) id=nro

RenglonesFact=(nro,codPro,cant)---- el id en conjunto son el nro y codPro--- Entidad debil