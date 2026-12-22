Dadas las siguientes tablas: 

Cliente = (idcliente, nombre, renta anual, idciudad) 
Envio = (idenvio, idcliente, peso, fecha, idtransporte, idciudad) 
Transporte = (idtransporte, nombreconductor, idtipotransporte) 
Ciudad = (idciudad, nombre) 
TipoTransporte = (idtipotransporte, descripción) 


Resolver las siguientes consultas en SQL:
 a. Nombre del cliente cuyo id es 321. 
b. Fecha del envío número 1134. 
c. Ciudad de destino de los envíos de más de 50 unidades de peso. 
d. ¿A qué ciudad fueron los envíos de más de 20 kilogramos? 
e. Presentar una lista alfabética de clientes de Buenos Aires.
t. Presentar los id de todos los dientes ordenado de mayor a menor. 
g. Presentar la fecha del envío y el cliente que lo realizó, para todos los envíos de Mayo del 2009. 
h. Presentar el nombre del cliente y el peso del envío, para todos aquellos envíos realizados por dientes que vivan en la misma ciudad hacia donde se realiza el envio. 
i. Nombres de los dientes que tienen una H como segunda letra del nombre. 
j. De los nombres de los clientes cuya renta anual esté entre 200000 y 500000 pesos.
k. Nombre de los clientes que han enviado paquetes a Bariloche. Resuelva el ejercicio con subconsulta. 
l. Total de kg. enviados por el cliente cuyo id es 34 durante el 2008. 
rn. Nombre de las ciudades que recibieron envíos el 3 de enero del 2009. Ordenado por nombre de ciudad. Utilizar para resolverlo una subconsulta. 
n. Nombre del clientes con mayor renta anual. 
o. Nombre de los clientes que hayan realizado envíos a todas las localidades. 
p. Conductores que hayan realizado viajes a todas las ciudades. 
q. Conductores que hayan visitado más de 15 ciudades. 
r. Total de kg. recibidos por cada localidad. 
s. Clientes que realizaron envíos en todos los medios de transporte. 
t. ¿Cuál es el peso promedio de los envíos realizados por avión? 
u infamar el código del envio más pesado de cada cliente: 
v. ¿Cuántos envios han sido realizados por el cliente 433 a Villa La Angostura durante 2008? 
w. Agregue la ciudad de Bahía Blanca a la tabla ciudades. 
x. Agregue el cliente Gómez, Alberto. con renta anual de 140.0110S, y que es de Bahía Blanca. Para ello, debe tener en cuenta que el atributo idciudad debe contener el código asignado en la tabla ciudades a Bahía Blanca. 
y. Borre los tipos de transporte que no tengan.definido ningún transporte. 
z. Los pesos de los envíos están expresados en Kg. Genere una modificación de la tabla envíos para expresarlos en gramos. 



respuestas
 a)
 SQL
SELECT nombre
FROM Cliente
WHERE idcliente = 321;


b)
SELECT fecha
FROM Envio
WHERE idenvio = 1134;

c)

SELECT DISTINCT c.nombre
FROM Envio e
JOIN Ciudad c ON e.idciudad

d)
SELECT DISTINCT c.nombre
FROM Envio e
JOIN Ciudad c ON e.idciudad = c.idciudad
WHERE e.peso > 20;

e)
SELECT cl.nombre
FROM Cliente cl
JOIN Ciudad ci ON cl.idciudad = ci.idciudad
WHERE ci.nombre = 'Buenos Aires'
ORDER BY cl.nombre ASC;
f)
SELECT idcliente
FROM Cliente
ORDER BY idcliente DESC;
g)
ELECT e.fecha, cl.nombre
FROM Envio e
JOIN Cliente cl ON e.idcliente = cl.idcliente
WHERE e.fecha >= '2009-05-01' AND e.fecha < '2009-06-01';
h)
SELECT cl.nombre, e.peso
FROM Envio e
JOIN Cliente cl ON e.idcliente = cl.idcliente
WHERE cl.idciudad = e.idciudad;
i)
SELECT nombre
FROM Cliente
WHERE nombre LIKE '_H%';
j)
SELECT nombre
FROM Cliente
WHERE "renta anual" BETWEEN 200000 AND 500000;
k)
SELECT nombre
FROM Cliente
WHERE idcliente IN (
    SELECT DISTINCT e.idcliente
    FROM Envio e
    WHERE e.idciudad = (
        SELECT idciudad
        FROM Ciudad
        WHERE nombre = 'Bariloche'
    )
);
l)
SELECT SUM(peso) AS total_kg
FROM Envio
WHERE idcliente = 34
  AND fecha >= '2008-01-01' AND fecha < '2009-01-01';
m)
SELECT nombre
FROM Ciudad
WHERE idciudad IN (
    SELECT DISTINCT idciudad
    FROM Envio
    WHERE fecha = '2009-01-03'
)
ORDER BY nombre ASC;
n)
SELECT nombre
FROM Cliente
WHERE "renta anual" = (
    SELECT MAX("renta anual")
    FROM Cliente
);
o)
SELECT cl.nombre
FROM Cliente cl
WHERE NOT EXISTS (
    SELECT c.idciudad
    FROM Ciudad c
    WHERE NOT EXISTS (
        SELECT 1
        FROM Envio e
        WHERE e.idcliente = cl.idcliente
          AND e.idciudad = c.idciudad
    )
p)
SELECT t.nombreconductor
FROM Transporte t
WHERE NOT EXISTS (
    SELECT c.idciudad
    FROM Ciudad c
    WHERE NOT EXISTS (
        SELECT 1
        FROM Envio e
        WHERE e.idtransporte = t.idtransporte
          AND e.idciudad = c.idciudad
    )
);
q)
SELECT t.nombreconductor
FROM Transporte t
JOIN Envio e ON t.idtransporte = e.idtransporte
GROUP BY t.idtransporte, t.nombreconductor
HAVING COUNT(DISTINCT e.idciudad) > 15;
r)
SELECT c.nombre, COALESCE(SUM(e.peso), 0) AS total_kg
FROM Ciudad c
LEFT JOIN Envio e ON c.idciudad = e.idciudad
GROUP BY c.idciudad, c.nombre;

s)
SELECT cl.nombre
FROM Cliente cl
WHERE NOT EXISTS (
    SELECT tt.idtipotransporte
    FROM TipoTransporte tt
    WHERE NOT EXISTS (
        SELECT 1
        FROM Envio e
        JOIN Transporte t ON e.idtransporte = t.idtransporte
        WHERE e.idcliente = cl.idcliente
          AND t.idtipotransporte = tt.idtipotransporte
    )
);
t)
SELECT AVG(e.peso) AS peso_promedio
FROM Envio e
JOIN Transporte t ON e.idtransporte = t.idtransporte
JOIN TipoTransporte tt ON t.idtipotransporte = tt.idtipotransporte
WHERE tt.descripción = 'Avión';
u)
SELECT e.idcliente, e.idenvio, e.peso
FROM Envio e
WHERE e.peso = (
    SELECT MAX(e2.peso)
    FROM Envio e2
    WHERE e2.idcliente = e.idcliente
);
v)
SELECT COUNT(*) AS cantidad_envios
FROM Envio e
JOIN Ciudad c ON e.idciudad = c.idciudad
WHERE e.idcliente = 433
  AND c.nombre = 'Villa La Angostura'
  AND e.fecha >= '2008-01-01' AND e.fecha < '2009-01-01';
w)
INSERT INTO Ciudad (nombre)
VALUES ('Bahía Blanca');
x)
INSERT INTO Cliente (nombre, "renta anual", idciudad)
SELECT 'Gómez, Alberto', 140010, idciudad
FROM Ciudad
WHERE nombre = 'Bahía Blanca';
y)
DELETE FROM TipoTransporte tt
WHERE NOT EXISTS (
    SELECT 1
    FROM Transporte t
    WHERE t.idtipotransporte = tt.idtipotransporte
);
z)
UPDATE Envio
SET peso = peso * 1000;

ALTER TABLE Envio
ALTER COLUMN peso TYPE NUMERIC(12, 2);


y. Borre los tipos de transporte que no tengan.definido ningún transporte. 
z. Los pesos de los envíos están expresados en Kg. Genere una modificación de la tabla envíos para expresarlos en gramos. 
