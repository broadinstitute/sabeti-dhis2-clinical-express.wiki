This project includes a servers side that communicates with the DHIS2 instance.

The source file [server/api/dhis.js](https://github.com/broadinstitute/sabeti-dhis2-clinical-express/blob/master/server/api/dhis.js) contains the calls to the required DHIS2 endpoints.

On the other hand, [app/Data.js](https://github.com/broadinstitute/sabeti-dhis2-clinical-express/blob/master/app/Data.js), is similar to [data.js](https://github.com/broadinstitute/sabeti-dhis2-clinical/blob/master/src/data.js) in the local version of the dashboard tool, but instead of reading the data from a local csv, there are calls to the internal API of the app:

```axios.get(`http://localhost:3000/api/dhis`)```

In fact, if the URL above is loaded from the browser, one can see the response (assuming that the credential and event ID are all correct).

Ahora que miro el repo que tengo local, hay dos lugares donde se hacen llamadas, pero creo que sólo estamos usando uno.

Si te vas a server > routes > index.js vas a ver que el API interno de la aplicación tiene tres "endpoints"

```
router.get('/api', appController.getMain);
router.get('/api/dhis', appController.getDhis);
router.get('/api/dataElements/:ids', appController.getDataElements);
```

Ve que todos referencian a appController.[algo].

appController está en '../../controllers/appController' o en otras palabras controllers > appController.js

Si abrís ese file, verás que de hecho estoy usando la autentificación simple (quizás no logré implementar oAuth). Por ejemplo, la línea 19:

```
exports.getDhis = async (req, res) => {

	let headers = {
    'Accept': 'application/json'
};

	let options = {
	    url: `http://localhost:8085/api/events.json?pageSize=300&program=${qd.programid}`,
	    headers: headers,
	    auth: {
	        'user': 'admin',
	        'pass': 'district'
	  }
	};

	await request(options, callback);
	res.send(content)
}
```

tiene un objeto que se llama options, que tiene un URL (el url del API de DHIS para obtener el ID del programa) y los headers, que son el username y el password de esa instancia de DHIS. Así que si no has cambiado el user y password, no hay que hacer más cambios ahí.

El cambio que habría que hacer es en la línea 7, el objeto qd.

```
let qd = {
	program: 'Kenema 2014 Outbreak',
	// programid: 'iMQ9InaUU5m',
	programid: 'vtHPxcCgu25',
	orgunit: 'kJq2mPyFEHo', //kenema
}
```

ese programID probablemente es nuevo y tenes que buscar el ID del programa (es decir, del tracker/event) que creaste, y reemplazarlo ahí.

Para probar, luego de levantar los servidores, si te vas a ```http://localhost:3000``` vas a ir al root del server, y desde ahí podés accesar el API interno. Cómo saber cuáles son los endpoints? Volviendo a  server > routes > index.js

```
router.get('/api', appController.getMain);
router.get('/api/dhis', appController.getDhis);
router.get('/api/dataElements/:ids', appController.getDataElements);
```

si vas a ```http://localhost:3000/api```, vas a ejecutar appController.getMain, que te va a responder:

```
exports.getMain = async (req, res) => {
  res.send('This is the internal API root'); <----- esta es la respuesta que verás en el browser
}
```