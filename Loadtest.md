Plan de pruebas: 10000 usuarios realizando conexiones en un plazo de 30 segundos.

![Grafico tiempo de respuesta 10000 usuarios](https://github.com/GibioNewz/INF225-2024-1-Grupo-1/assets/68615199/76a3d3db-686e-4402-8966-4ae6370348ae)

Como se puede observar en este grafico del tiempo de respuesta de nuestro servicio en un inicio tenemos un tiempo de respuesta relativamente bajo incrementando gradualmente hasta que comienza a rechazar peticiones de conexión, lo cual nos supone que se sobrecargo el servidor o que estamos frente a un error de nuestra implementación. Al parecer el tamaño de las peticiones afectan en su conexión, las conexiones mayores a 2085 bytes son constantemente rechazadas. 


Véase la siguiente imagen:


![image](https://github.com/GibioNewz/INF225-2024-1-Grupo-1/assets/68615199/dd09e43e-b401-459b-ad05-2190e5277c0d)
Se puede observar que en nuestras pruebas que al superar los 2085 bytes no se pueda realizar una conexión con nuestro servicio.