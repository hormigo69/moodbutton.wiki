4/6 ---- 

Voy a empezar a escribir el código para el Spark Core. Partiendo de la base de que no tengo NPI de programar y menos para estos bichos lo iré haciendo por el procedimiento cabeza-tabique hasta que vaya funcionando.

La primera parte es crear el programa en el interface de programación de Spark - Particle en la URL https://build.particle.io/build/556748396c438685b400000c

Jugando con los [ejemplos del Core](http://docs.particle.io/core/examples/#learning-about-particle-with-photoresistors-make-a-motion-detector-publish-and-the-dashboard) he visto la opción sencilla de hacer las llamadas al móvil. Puedo hacer unos botones que generen unos eventos, monitorizarlos con IFTT y hacer que haga unas notificaciones a IOS:

`  // Send a publish...
        Spark.publish("beamStatus","broken",60,PRIVATE);`

![Receta IFTTT](https://www.dropbox.com/s/jw3rv6cw97zhb6b/pantallaIFTTT.png?dl=0) 

