Voy apuntando aquí cosas sueltas para luego ir creando las páginas del wiki

Primero me estoy basando el la programación del [Taller de cacharrismo para Familias](https://github.com/eltallerdiminuto/cacharrismo_para_familias) de Arnauti, o El Taller Diminuto.

Voy a usar el conmutador que hicimos en el taller para jugar un poco y aprender cómo controlar el Particle en remoto.

He creado una web que alojaré en el servidor para ir aprendiendo.
El código de control del botón está [aquí](https://github.com/hormigo69/moodbutton/blob/gh-pages/conmutador) 

Son dos simples enlaces que hacen unas llamadas post a través del api de spark con la estructura
'https://api.spark.io/v1/devices/' + spark_device_id + "/" +  spark_function + "?access_token=" + access_token
La vuelta la capturamos con alert() y mostramos ventanas de seguimiento en el navegador. 

Para probar las llamadas uso una extensión de chrome, en este caso Rest Console

## Control desde el móvil
Buscar una integración entre [If This Then That](http://ifttt.com/) o su app Do Button para poder encender y apagar el conmutador desde el móvil.
Para esto necesito algo que pueda enlazar con estas aplicaciones y mande la llamada post. [Este chico](https://www.marcus-povey.co.uk/2012/11/07/using-webhooks-with-ifttt-com/) parece que cuenta cómo.

**Update**. Funciona perfectamente. Pegando la llamada al api de Spark directamente en el body del supuesto post de wordpress llega al Core y lo interpreta. No acabo de entender por qué, según la documentación lo que manda lleva muchos más parámetros:
> The following information is passed along by the webhook in the raw body of the post request in json encoded format.

>     {

>    "user" : "username specified in ifttt",

>    "password" : "password specified in ifttt",

>    "title" : "title generated for the recipe in ifttt",

>    "categories" : ["array","of","categories","passed"]

>      }


La segunda parte sería conseguir capturar la respuesta y mandar notificaciones al móvil a través de Pushbullet o similar.
Investigar si puedo usar el mismo servicio:
> To get the data from the POST request, you can use any of the following:

> `    $data = json_decode(file_get_contents('php://input')); //php`
>     `data = JSON.parse(request.body.read) #ruby-sinatra`

Dos nuevas posibilidades: montar el código del "falso wordpress" en mi servidor, y validar el usuario y la contraseña que envío para asegurarme de que soy yo quién hace la petición.

**Update 2** parece que he hecho el listo y sí que hay conectores para spark desde IFTT. Revisar y ver qué se puede hacer. 
4/6 funciona bien y es muy sencillo integrar llamadas de IFTTT o Do Button con las funciones definidas een el código en el Spark

Notificación del Spark
IFTTT permite conexiones con el Spark. En un primer vistazo parece que la forma más útil de lanzar una notificación es a través de una receta con Spark - Pushbullet. 
Podemos monitorizar una variable:
> Monitor a variable
> This Trigger fires when a value on your Spark device changes to something interesting. Include spark.variable in your Spark code.

Pero para eso hay que definirla primero. 
Tarea: leer cómo definir una variable en spark, definirla y probar la receta que lance una notificación cuando la variable cambie. Hay documentación sobre esto en [http://docs.particle.io/core/ifttt/](http://docs.particle.io/core/ifttt/)