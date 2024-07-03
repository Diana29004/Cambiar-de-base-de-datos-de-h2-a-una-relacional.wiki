Se debe descargar el Spring con las extensiones de Spring Web, PostgreSQL Driver y Spring Data JPA.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/aae0a4dc-85fd-4384-bc38-1852240ba6fd)

Debemos crear las siguientes carpetas y clases: una carpeta controllers que contenga la clase HotelController.java, otra carpeta model que incluya la clase Hotel.java, una carpeta repositories con la clase HotelRepository.java, y finalmente, una carpeta services con dos clases: HotelService.java y HotelServiceImp.java.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/dd0a98f6-1d3c-402c-82ef-ace286ac83ef)

Presentación brevemente de las clases que se realizó.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/6319e164-5901-424d-bb9e-b8cfff5d06fb)
![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/1c35e0f7-19e7-4268-9464-5dd7dceceb79)
![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/0e6a701a-aa3a-4d74-9d86-b42f1b17ce38)
![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/4fed13a9-edb2-4705-b5ac-0da1bf7762bd)
![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/9c77aced-aa23-455e-9753-137caa83d78c)

En la carpeta de resources en application.properties se hace la conexión a la base relacional.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/565709e1-b6d3-4db4-9d56-e760223f4b85)

Presentación de lo que se implementó en application.properties, debemos colocar el nombre de la base de datos que sería bookingdb y colocar la contraseña de la base relacional que se vaya a utilizar que sería PostgreSQL.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/edf8940e-b498-4984-b506-ea1daa1a8b70)

En la carpera de resources se crea el data.sql.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/ec99fdab-4c33-45ea-b11b-a893ba2e3ba6)

Dentro de la data.sql se hace la presente codificación.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/de1ca751-75bd-4941-9a1d-9d2d3fdce155)

Base relacional siendo PostgreSQL.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/56e5d3e8-8c3f-4f41-aed1-87320585c060)

Demostración de la tabla hotel con sus respectivas columnas.

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/84a32c7d-1212-4338-9981-93ba0b4eb8f3)

# Ejecución de la conexión de la base relacional PostgreSQL

![image](https://github.com/Diana29004/Cambiar-de-base-de-datos-de-h2-a-una-relacional/assets/170267544/2ded28e7-0ee1-4651-a1df-e7e8cb2677af)








