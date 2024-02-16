Proyecto API RestFull

En este proyecto se hace uso de las habilidades para el desarrollo backend con Java Spring Boot, utilizando técnicas tales como Swagger, Schedule, RabbitMQ, JPA, Hibernate, PostgreSQL, así como el desarrollo del performance para ejecutar y visualizar aplicaciones, la Api Rest se basa en obtener un listado de productos con sus categorías, consumiendo una API Rest que existe en la url: "https://api.escuelajs.co/api/v1/products", con una función de Schedule que se ejecuta cada cierto tiempo haciendo consultas a la api antes mencionada, guardando en Bases de Datos solamente los productos de menor precio, con sus respectivas categorías, al finalizar este proceso se envía para una cola las categorías que se guardaron en esta ejecución, que se leerán en el micro servicio de categorías, para su posterior análisis, la consulta de la Api externa para obtener los productos también se puede realizar desde un endpoint existente en el controlador Productos que se refleja en el swagger de la Api realizada

Info del Swagger de la Api

![image](https://github.com/lbarzagam/portafolio/assets/96958033/cf1d2e50-6247-4e71-8a95-7881ebe59e92)

Endpoint del microservicio
![image](https://github.com/lbarzagam/portafolio/assets/96958033/8db828e5-854a-40e6-a6d5-810418b268e6)

Ejecutando el endpoint para obtener los productos de la api escuela
![image](https://github.com/lbarzagam/portafolio/assets/96958033/3f7b0af4-74a2-4d14-ade9-10979d32ca9b)


