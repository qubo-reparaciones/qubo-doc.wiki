## Arquitectura

La plataforma de **Qubo reparaciones!** está desarrollada en dos módulos, uno el backend, que a través de una API, maneja la lógica de los pedidos y la administración de la plataforma. Construído a partir del framework ***Spring boot*** y con ***java*** como lenguaje. Por el lado del frontend, tenemos un cliente hecho con **React**, que consume la API y tiene los estilos de **Qubo reparaciones!** e interactúá con el cliente.

## Stack tecnológico

 - En el backend se utilizan las siguientes tecnologías: 
  - **Mapstruct** para el mapeo de propiedades, **JPA** para la persitencia del modelo de objetos, sobre una base de datos **postgress**, donde se almacena toda la información.
  - **OAUTH** para el manejo de la autenticación y autorización sobre los recursos que entrega el backend.
  - y **Sendgrid** para la administración de los mails.
 - En el frontend: 
  - **React** para el renderizado de las pantallas.