## ¿ Que es una base de datos?

Las bases de datos son necesarias porque al cerrar un programa sin tener una la informacion que se ingreso se pierde, para no perderla se crea
una base de datos que son tablas de tamaño modificable que guardan la informacion que ingresen las personas.
Por ejemplo en una aplicación de comida a cada cliente le corresponde un pedido, y esa informacion no puede no estar en una base de datos porque
si se guarda en la ram directamente se perdera.

## Como crear una tabla

Entonces para crear una base de datos necesitamos una tabla, que se crea con 'CREATE TABLE' (en mayusculas por convencion).

```SQL
CREATE TABLE clientes(

);
```

Ahora con eso se creo la tabla pero faltan las columnas, lo que hace surgir la pregunta de que informacion
debe contener un cliente de una aplicación de comida rapida.


- Un id unico que identifique a cada cliente
- nombre
- email

Como es un ejemplo tiene eso, pero podria tener mas cosas como el numero de telefono, su direccion , etc.
Ahora como se crean las columnas?

Para crear una columna se pone el nombre primero y despues el tipo de dato.
Lo mas importante es que la primera columna es un identificador unico, definido como PRIMARY KEY que es un numero que identifica de forma unica a 
cada cliente, osea no puede haber un cliente con un id= 1 y otro con el mismo, por eso es unico.
Ahora como a ese cliente tiene un id ese id esta vinculado con un pedido, osea que hay que hacer algo para vincular dos tablas.
Para la vinculacion se usa la llave foranea FK, que es una columna en una tabla que vincula con otra tabla.

Ahora, los tipos de datos no son int o string son los siguientes:
- SERIAL (contador automatico)
- INTEGER (numero entero)
- Varchar (String)
- Numeric (numeros con parte decimal)

Ahora con los tipos y lo demás construimos las tablas.

```SQL
CREATE TABLE clientes(
id_cliente SERIAL PRIMARY KEY,
nombre VARCHAR(100) NOT NULL,
email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE pedidos(
id_pedido SERIAL PRIMARY KEY,
fecha DATE NOT NULL,
total NUMERIC(10,2) NOT NULL,
id_pedido INTEGER NOT NULL REFERENCES clientes(id_cliente)

);
```

Como ya se esta haciendo extenso se va a continuar en 'Base de datos 2.md'. 


