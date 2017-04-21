# API REST
## ¿Qué es una API REST?

En primer lugar es necesario conocer el concepto de JSON. Es el acrónimo de JavaScript Object Notation, un formato de texto ligero para el intercambio de datos. Con la aparición de las API REST, JSON ha sustituido al XML como principal formato para este objetivo, el intercambio de datos.

Restricciones de REST: 
- Arquitectura cliente servidor. 
- Basada en capas. 
- Sin estado. 
- Cacheable. 
- Interfaz uniforme. 
- Código por demanda (opcional) 

Desarrollar una API que sea totalmente REST, RESTful API,  es muy difícil. De hecho se dice que se puede contar con los dedos de las dos manos la cantidad de API que son totalmente REST. Si es cierto que existen miles de servicios que tienen API y dicen que son REST, pero la realidad es que la mayoría no cumplen con todas las restricciones. 

Como apunte curioso y aunque está fuera de este trabajo me gustaría comentar la existencia de grupos de desarrolladores de APIS: los RESTafarians y los Pragmatic REST, los primeros son los que defienden que si se aplica REST se ha de aplicar con todas las consecuencias y el objetivo final es que sea totalmente REST, a consta de la usabilidad, la eficiencia, etc. Por otro lado los pragmáticos defienden que REST tiene que ser una herramienta que nos ayude a diseñar una API, a construirla, que sea fácil de usar, mantenibe, etc. REST no es un objetivo final sino una herramienta para la creación de la API.

## ¿Qué define una buena API? 

Una API debe de ser:

- Intuitiva: para facilitar el trabajo de aquellos que usan la API y el de aquellos que la mantienen. Cuando hablamos de REST podemos decir que estamos hablando de  recursos (conjunto de datos) y acciones sobre los mismos.  Por ejemplo: la URL debe de identificar al recurso y no a la operación sobre dicho recurso:


| MAL         | BIEN     |
|-------------|----------|
| getArtists  | artists  |
| getAlbums   | albums   |
| getPlaylist | playlist |
| getGenres   | genres   |
| getUsers    | users    |


Es más, utilizando el plural en teoría  aseguramos que solo se necesiten dos URL base por recurso: una para denotar la colección completa a los recursos de ese tipo y utilizando el ID un elemento particular de dicha colección: 
 
TODA LA COLECCIÓN UN ELEMENTO /artists /artists/{ID} 
 
Todas las operaciones que hemos dicho que no se pueden definir en la URL se realizan con los verbos http: 
 
- GET --> Retrieve resource 
- POST --> Create resource 
- PUT --> Update (full) resource 
- PATCH --> Update (partially) resource 
- DELETE --> Delete resource 
- HEAD --> Extract info on resource 
- OPTIONS --> Inspect operations on resource 
 
Por ejemplo: si queremos todos los artistas realizaremos una operación GET  al recurso artists, GET ENDPOINT/artists 
 
Como hemos dicho, al utilizar HTTP, nos permite utilizar los verbos del mismo.  
 
- Segura: al ser un servicio que se ofrece a través de la red. 
- Flexible: el software cambia a lo largo del tiempo, cuanto mejor se adapte a los cambios es mejor tanto para los desarrolladores como para los clientes, consumidores de esa API. 