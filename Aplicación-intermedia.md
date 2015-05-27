Voy apuntando aquí cosas sueltas para luego ir creando las páginas del wiki

Primero me estoy basando el la programación del [Taller de cacharrismo para Familias](https://github.com/eltallerdiminuto/cacharrismo_para_familias) de Arnauti, o El Taller Diminuto.

Voy a usar el conmutador que hicimos en el taller para jugar un poco y aprender cómo controlar el Particle en remoto.

He creado una web que alojaré en el servidor para ir aprendiendo.
El código de control del botón está [aquí](https://github.com/hormigo69/moodbutton/blob/gh-pages/conmutador) 

Son dos simples enlaces que hacen unas llamadas post a través del api de spark con la estructura
'https://api.spark.io/v1/devices/' + spark_device_id + "/" +  spark_function + "?access_token=" + access_token
La vuelta la capturamos con alert() y mostramos ventanas de seguimiento en el navegador. 

Para probar las llamadas uso una extensión de chrome, en este caso Rest Console

## Siguientes pasos
Buscar una integración entre [If This Then That](http://ifttt.com/) o su app Do Button para poder encender y apagar el conmutador desde el móvil.
Para esto necesito algo que pueda enlazar con estas aplicaciones y mande la llamada post. [Este chico](https://www.marcus-povey.co.uk/2012/11/07/using-webhooks-with-ifttt-com/) parece que cuenta cómo.

La segunda parte sería conseguir capturar la respuesta y mandar notificaciones al móvil a través de Pushbullet o similar.