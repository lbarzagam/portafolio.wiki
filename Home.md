Proyecto API RestFull

En este proyecto se hace uso de las habilidades para el desarrollo backend con Java Spring Boot, utilizando tecnicas tales como Swagger, Schedule, RabbitMQ, JPA, Hibernate, PostgreSQL, asi como el desarrollo del performance para ejecutar y visualizar aplicaciones, la Api Rest se basa en obtener un listado de productos con sus categorias, consumiendo una API Rest que existe en la url: "https://api.escuelajs.co/api/v1/products", con una funcion de Schedule que se ejecuta cada cierto tiempo haciendo consultas a la api antes mencionada, guardando en Bases de Datos solamente los productos de menor precio, con sus respectivas categorias, al finalizar este proceso se envia para una cola las categorias que se guardaron en esta ejecucion, que las leera el microservicio de categorias, para su posterior analisis, la consulta de la Api externa para obtener los productos tambien se puede realizar desde un endpoint existente en el controlador Productos que se refleja en el swagger de la Api realizada.



![image](https://github.com/lbarzagam/portafolio/assets/96958033/cf1d2e50-6247-4e71-8a95-7881ebe59e92)


Ejecutando el endpoint para obtener los productos de la api escuela

![image](https://github.com/lbarzagam/portafolio/assets/96958033/3f7b0af4-74a2-4d14-ade9-10979d32ca9b)
