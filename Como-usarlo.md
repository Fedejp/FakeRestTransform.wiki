1-  El repo ya está configurado. Cualquier cosa que quieran mostrar que no esté en el JSON deben agregarlo a "db.json". si crean otro documento, no se los va a leer.
2- db.json almacena (actualmente) dos arrays de objetos: Ideas y Productos. Pueden definir objetos sueltos (sólo si los necesitan, no muy recomendable) u otros arrays a gusto, lo único que tienen que hacer es **mantener la sintaxis de JSON correcta** y **no borrar nada de lo anterior**. Eso se hace simplemente editando el archivo db.json (ya sea bajandolo y sobreescribiendolo o desde el mismo editor de github)
3- Para pedir los objetos del JSON hay dos formas:
1. Un objeto único se pide haciendo fetch de un link de tipo:
http://my-json-server.typicode.com/Fedejp/[Nombre del array]/[indice] 
Ej:
http://my-json-server.typicode.com/Fedejp/FakeRestTransform/ideas/1
Va a devolver la idea de la posición 1
2. El array de objetos se pide haciendo fetch a un link: 
http://my-json-server.typicode.com/Fedejp/FakeRestTransform/[Nombre del array]
Ej:
http://my-json-server.typicode.com/Fedejp/FakeRestTransform/ideas
Esta es la forma más recomendada, así pueden hacer componentes que no importa si devuelven uno o mil resultados. 
4- Traten de usar los JSON que vamos a usar en la DB para modelar los objetos que planteen (Do as I say, not as I do)
