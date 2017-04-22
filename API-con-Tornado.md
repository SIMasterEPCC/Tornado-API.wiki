Bienvenido a la wiki de la API realizada con Tornado en la asignatura Sistemas Inteligentes en el curso 2016-2017 del Master en Ingeniería Informática de la Escuela Politécnica de Cáceres.

En este documento explicamos los detalles de la API REST que hemos creado para el proyecto. [+Info sobre API REST](https://github.com/SIMasterEPCC/Tornado-API/wiki/Informaci%C3%B3n-sobre-API-REST)


## Sobre la API

La forma más sencilla para construir una API REST en Python es utilizando Tornado. Tornado es un framework web y una librería para redes asíncronas desarrollada por FriendFeed.

### Instalación 
#### Prerrequisitos 
Tornado 4.3 se puede ejecutar sobre: Python 2.7, 3.3+ para Python 2. Es recomendable utilizar una versión 2.7.9 o superior por la mejora del soporte SSL. Todos los requerimientos serán instalados automáticamente por pip. 

Para instalar Tornado tenemos que ejecutar el siguiente comando:

```bash
pip install tornado
```

(OPTIONAL) Si no tenemos pip instalado necesitaremos ejecutar:

```bash
sudo easy_install pip
```


### Ejecución 
Una vez instalado podemos partir del siguiente ejemplo base para ejecutar nuestra API REST:

```python
import tornado.ioloop
import tornado.web

class MainHandler(tornado.web.RequestHandler):
    def get(self):
        self.write("Hello, world")

def make_app():
    return tornado.web.Application([
        (r"/", MainHandler),
    ])

if __name__ == "__main__":
    app = make_app()
    app.listen(8888)
    tornado.ioloop.IOLoop.current().start()
```

Es un ejemplo muy básico, pero es la base para comprender lo que tenemos en nuestro proyecto. Al ejecutar este script estamos levantando una API en nuestro servidor que recibe peticiones por el puerto 8888 y en el que definimos que el recurso principal tiene el manejador "MainHandler".

Para ejecutar el script usamos python:

```bash
python2.7 script.py
```

En el momento que esté levantada, si vamos a un navegador y abrimos la web: http://IP-DEL-SERVIDOR:8888/, aparecerá por pantalla "Hello, world".

## Nuestra API.

La API que hemos construido para esta asignatura tiene dos funciones básicas: Guardar las medidas capturadas por el Arduino en Mongo y obtener todas las medidas guardadas para ser consumidas por una aplicación de Android, una web, etc.

En este caso, solo vamos a definir un recurso: medidas. Y por otro lado, manejamos las peticiones GET y POST que se realicen sobre el mismo.

Empecemos por la petición GET:

```python
 def get(self):
        db = self.application.database
        medidasdb = db.medidas
        cursor = medidasdb.find({},{"_id":0})
        medidas = list(cursor)
        self.write("{\"medidas\":[")
        for document in medidas[:len(medidas)-1]:
            self.write(document)
            self.write(",")
        self.write(medidas[-1])
        self.write("]}")
```

Solamente tenemos que realizar la conexión con la base de datos y obtener los valores de la colección de medidas. Para que pueda ser consumido, lo devolvemos en formato JSON.

Sobre la operación POST:

```python
    def post(self):
        db = self.application.database
        data = self.request.body.decode('utf-8')
        values = data.split("&")
        temperature = values[0].split("=")[1]
        humidity = values[1].split("=")[1]
        data = "{\"Temperatura\":" + str(temperature) + ", \"Fecha\":\"" + str(datetime.now().strftime('%Y/%m/%d %H:%M:%S')) + "\", \"Dispositivo\":1, \"Humedad\":\"" + str(humidity) + "\"}"
        jsonValue = json.loads(data)
        d = ast.literal_eval(str(jsonValue))
        db.medidas.insert(d)
        print(json)
```

Al igual que con GET, realizamos la conexión con la base de datos, pero al ser una petición POST, la función es justo la contraria: almacenar información en la base de datos.

Con ```self.request.body.decode('utf-8')``` obtenemos el cuerpo de la petición y después formamos el JSON que queremos almacenar en mongo: ```db.medidas.inser(d)```.

Y eso es todo, como se puede comprobar, no tiene complejidad.

Para conectar Tornado con MongoDB hemos utilizado PyMongo. 

```python
from pymongo import MongoClient

...

self.con = MongoClient()
self.database = self.con["medidas"]
```

**Instalación de PyMongo**
```bash
python -m pip install pymongo
```