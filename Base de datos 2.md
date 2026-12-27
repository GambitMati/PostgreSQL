## Como agregarle información a una tabla

Para agregar datos en una tabla se usa INSERT INTO

Aunque antes primero hay que tener las tablas creadas que las voy a sacar de la explicación anterior.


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
Ahora con las tablas creadas insertemos informacion:

```SQL
INSERT INTO clientes(nombre,email)
VALUES
('Carla Ruiz','carla@gmail.com'),
('Klein Moretti','klein@gmail.com'),
('Alger Wellinston','alger@gmail.com'),
('Señorita Justicia','justicia@gmail.com');

INSERT INTO pedidos(fecha,total,id_pedido)
VALUES
  ('2026-11-28', 15000.00,1),
  ('2026-11-29',20000.00,2),
  ('2026-11-30',10000.00,3);


```
A la Señorita la vamos a dejar sin con un propósito que vamos a ver despues.

Ahora datos en las dos tablas, se pueden usar filtros, actualizaciones, etc

## UPDATE

Supongamos que hubo un error en un pedido y su costo hay que cambiarlo, para eso usemos el UPDATE

```SQL
UPDATE pedidos
SET total = 5000.00
WHERE id_cliente = 2;
```

Es importante el where que actua como un if, porque sino el cambio lo haría en todos los pedidos.

## Mostrar las tablas 

Para mostrar las tablas sin hacer algo en ellas hay dos opciones mostrarla completa o con algun filtro,

- tabla completa : SELECT * FROM pedidos

tabla con filtro:

``` SQL
SELECT * FROM pedidos
WHERE total > 5000;
```



Y eso seria todo despues, hay que ver como vincular las dos tablas porque ahora mostramos toda la tabla de pedidos pero sin mostrar a los
clientes.







