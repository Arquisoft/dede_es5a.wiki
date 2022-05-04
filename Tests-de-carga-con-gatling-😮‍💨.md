# 🤔 Descripción
Hemos realizado diversas pruebas de carga con el objetivo de comprobar cómo respondería la página web ante situaciones en las que muchos usuarios estuviesen conectados e interactuando con el sistema. Los ficheros con el resultado bonito 😄 están compartidos a través de OneDrive pulsando [aquí](https://unioviedo-my.sharepoint.com/:f:/g/personal/uo276406_uniovi_es/EkCXQVjQnNdMt-FqwBNl_f4BhyS21BhiR2sz96vGwSBphg?e=5N8ORW).
También están disponibles online 😉 :
- [P1](https://uo276406.github.io/ArquisocksLoadTests/p1-20220429155339720/)
- [P1 (sobre heroku)](https://uo276406.github.io/ArquisocksLoadTests/p1-20220504154331953/)
- [P2](https://uo276406.github.io/ArquisocksLoadTests/p2-20220429163850305/)
- [P2 (sobre heroku)](https://uo276406.github.io/ArquisocksLoadTests/p2-20220504160234344)

# 1️⃣ P1: 2 usuarios por segundo durante 60 segundos. 
## El usuario visualiza los productos y visita varias veces la página de inicio de sesión sin llegar a iniciar sesión como tal.

Se observa en los resultados que somos capaces de responder al 77% de las peticiones en menos de 800 ms.

![image](https://user-images.githubusercontent.com/79643267/165982138-d48de61d-c570-4994-99c3-163fc66d9039.png)

[Código fuente](https://github.com/Arquisoft/dede_es5a/files/8592218/p1.-.copia.txt)


# 1️⃣ P1: 2 usuarios por segundo durante 60 segundos. Esta vez sobre **heroku**.
## El usuario visualiza los productos y visita varias veces la página de inicio de sesión sin llegar a iniciar sesión como tal.

En este caso dado que se está probando en remoto los resultados son del 50% de las peticiones son respondidas en menos de 800 ms.

![imagen](https://user-images.githubusercontent.com/79643267/166721791-59ebe13e-9c19-4446-b20f-7f9af9944aa8.png)


# 2️⃣ P2: 50 usuarios por segundo durante 60 segundos. 
## El usuario visualiza los productos y realiza una compra de varios productos

En este caso de prueba los resultados son aún mejores ya que el porcentaje de peticiones por debajo de 800ms se incrementa al 87%.

![image](https://user-images.githubusercontent.com/79643267/165987624-f26e2392-7ce2-4b07-a318-0969bc57f339.png)

[Código fuente](https://github.com/Arquisoft/dede_es5a/files/8592357/p2.-.copia.txt)

# 2️⃣ P2: 50 usuarios por segundo durante 60 segundos. Esta vez sobre **heroku**.
## El usuario visualiza los productos y realiza una compra de varios productos

En este caso de prueba los resultados son aún mejores ya que el porcentaje de peticiones por debajo de 800ms se incrementa al 90%.

![imagen](https://user-images.githubusercontent.com/79643267/166723270-a0415b96-8c97-4564-9ec3-90e26217eda2.png)






