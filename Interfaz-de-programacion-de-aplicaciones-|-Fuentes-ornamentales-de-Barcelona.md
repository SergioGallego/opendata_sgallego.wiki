<h2> General </h2>

En esta API encontraras lo necesario para la gestion de datos de las fuentes ornamentales de Barcelona, las cuales incluyen su ubicaion, latitud y longitud. A continuación un pequeño resumen de lo que podras hacer con esa interfaz:

<b> - Gestion de fuentes ornamentales de Barcelona: </b> Acceder a la informacion de todas las fuentes ornamentales de Barcelona

<b> - Filtración de datos: </b> Filtrar las fuentes por identificacion o coordenadas.

<b> - Descarga de datos: </b> Descargar toda la informacion de una fuente en concreto en formato JSON

En otras palabras, esta API puede ejecutar las siguientes consultas:

- /api/fonts/

- /api/fonts/download/{id}

- /api/fonts/show/{x}

Entremos a hablar en profundidad de cada uno.

<hr>

## Find All

### /api/fonts/

Esta ruta devuelve todas las fuentes que se encuentran disponibles en el dataset de fuentes ornamentales de Barcelona. 

Para ver el codigo de esta ruta, accede al controlador haciendo click [aquí](https://github.com/SergioGallego/opendata_sgallego/blob/main/FontsSergioApi/app/Http/Controllers/FontController.php)

<table role="table">
<tbody><tr><th colspan="3">
Peticion
</th></tr>
<tr><th colspan="3">
GET /api/fonts/
</th></tr>
<tr>
</tbody></table>

<table role="table">
<tbody><tr><th colspan="3">
Respuesta : JSON
</th></tr>
<tr><th colspan="3">
GET /api/fonts/
</th></tr>
<tr>
<th>
Param
</th>
<th>
Values
</th>
<th>
Descripcion
</th>
</tr>
<tr>
<td>
NOM
</td>
<td>
string
</td>
<td>
Nombre de las fuentes
</td>
</tr>
<tr>
<td>
ADREÇA
</td>
<td>
string
</td>
<td>
Direccion de las fuentes
</td>
</tr>
<tr>
<td>
X_ETRS89
</td>
<td>
decimal
</td>
<td>
Coordenadas X de las fuentes
</td>
</tr>
<tr>
<td>
Y_ETRS89
</td>
<td>
decimal
</td>
<td>
Coordenadas Y de las fuentes
</td>
</tr>
<tr>
<td>
LATITUD
</td>
<td>
decimal
</td>
<td>
Latitud de las fuentes
</td>
</tr>
<tr>
<td>
LONGITUD
</td>
<td>
decimal
</td>
<td>
Longitud de las fuentes
</td>
</tr>
</tbody></table>

<hr>

## Download

### /api/fonts/download/{id}

En esta ruta podrás no solo acceder a la información de una fuente en concreto a partir de su id, si no que además podrás descargar dicha informacion en formato JSON accediendo desde el navegador.

Para ver el codigo de esta ruta, accede al controlador haciendo click  [aquí](https://github.com/SergioGallego/opendata_sgallego/blob/main/FontsSergioApi/app/Http/Controllers/FontController.php)

<table role="table">
<tbody><tr><th colspan="3">
Petición
</th></tr>
<tr><th colspan="3">
GET /api/fonts/download/{id}
</th></tr>
<tr>
<th>
Param
</th>
<th>
Values
</th>
<th>
Descripcion
</th>
</tr>
<tr>
<td>
id
</td>
<td>
integer
</td>
<td>
Identificador de la fuente
</td>
</tr>
</tbody></table>

<table role="table">
<tbody><tr><th colspan="3">
Respuesta : JSON
</th></tr>
<tr><th colspan="3">
GET /api/fonts/
</th></tr>
<tr>
<th>
Param
</th>
<th>
Values
</th>
<th>
Descripcion
</th>
</tr>
<tr>
<td>
NOM
</td>
<td>
string
</td>
<td>
Nombre de la fuente
</td>
</tr>
<tr>
<td>
ADREÇA
</td>
<td>
string
</td>
<td>
Direccion de la fuente
</td>
</tr>
<tr>
<td>
X_ETRS89
</td>
<td>
decimal
</td>
<td>
Coordenadas X de la fuente
</td>
</tr>
<tr>
<td>
Y_ETRS89
</td>
<td>
decimal
</td>
<td>
Coordenadas Y de la fuente
</td>
</tr>
<tr>
<td>
LATITUD
</td>
<td>
decimal
</td>
<td>
Latitud de la fuente
</td>
</tr>
<tr>
<td>
LONGITUD
</td>
<td>
decimal
</td>
<td>
Longitud de la fuente
</td>
</tr>
</tbody></table>

<hr>

## Show

### /api/fonts/show/{x}

En esta ruta podrás encontrar el nombre de una fuente en concreto a partir de sus coordenadas. Similar a la primera ruta, esta basa su búsqueda en otro campo diferente a la id y solo devuelve un campo en concreto y no todos los datos de la fuente.

Para ver el codigo de esta ruta, accede al controlador haciendo click  [aquí](https://github.com/SergioGallego/opendata_sgallego/blob/main/FontsSergioApi/app/Http/Controllers/FontController.php)

<table role="table">
<tbody><tr><th colspan="3">
Petición
</th></tr>
<tr><th colspan="3">
GET /api/fonts/show/{x}
</th></tr>
<tr>
<th>
Param
</th>
<th>
Values
</th>
<th>
Descripcion
</th>
</tr>
<tr>
<td>
x
</td>
<td>
decimal
</td>
<td>
Coordenada X de la fuente
</td>
</tr>
</tbody></table>

<table role="table">
<tbody><tr><th colspan="3">
Respuesta : JSOn
</th></tr>
<tr><th colspan="3">
GET /api/fonts/show/{x}
</th></tr>
<tr>
<th>
Param
</th>
<th>
Values
</th>
<th>
Descripcion
</th>
</tr>
<tr>
<td>
NOM
</td>
<td>
string
</td>
<td>
Nombre de la fuente
</td>
</tr>
</tbody></table>