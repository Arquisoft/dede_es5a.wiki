* Dividir backend y frontend
* Definir "producto"
* Ver arquitecturas MERN
* Mongo es una buena opción de BBDD
* Hacer un diagrama de secuencia cada uno

### Frontend
* React
* Crear objetos (Productos) de pega
* webapp

### Backend
* Node.js
* Postman (Para probar peticiones)
* restapi

* Revisar dependencias (package.json)
* Ver npm install -g (global) y -d (developer)
* MUI para los componentes de interfaz (A decidir)
* Dependencias en el gitignore
* Hablar rol de administrador
* Revisar las versiones
* BBDD Atlas usuario y constraseña con variables de entorno [(Secrets Github)](https://docs.github.com/es/actions/security-guides/encrypted-secrets)

- Cambiar despliegue Heroku al .yml
- Investigar el módulo api-mocks que puede estar bien para las pruebas unitarias


Presentación
- Mapa de navegación está muy cuadrado
- Podríamos haber explicado la decisión sobre la sesión, el stock en el modelo de dominio, las direcciones (...Y no me acuerdo más)
- Es mejor que los pedidos estén ordenados por fecha de más reciente a más antiguo. No se muestre el código o hacer que el código se vea más pequeño (mejorar la usabilidad).
- Si algún proveedor de SOLID no funciona bien por tema de librerías o algo, quitar el proveedor.
- En cuanto a los tests, si no se alcanza el objetivo, mejor no ponerlos.

Documentación
- Diagrama de casos de uso RARO
- Confidencialidad - Guardar datos desde la app en el POD o no ponerlo si no lo tenemos
- 5.2.1: Building block view : Level 2 añadir más librerías
- 6.6. Register the sale event: Cambiar el rectángulo de MapAPI por interfaz de PLANTUML
- 8.2 Esquema diagrama de MERN stack: Cambiar Server y Web por RestAPI y Webapp
- 7.1: Separar Webapp y restapi
- Interfaz de usuario: Utilizar cuadrados para mostrar navegación. Imágenes más pequeñas. Solo los más importantes