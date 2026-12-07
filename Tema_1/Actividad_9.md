# Actividad 9

Ejercicios de autenticación básica.

## Punto 1. Crea cinco usuarios: usuario1, usuario2, usuario3, usuario4, usuario5.

Creamos el archivo de contraseñas /etc/apache2/.htpasswd. Como vamos a introducir los datos del primer usuario usamos la opción -c. 

<img height="110" alt="image" src="https://github.com/user-attachments/assets/99f0cd40-d991-4b63-84a9-8f1527e17362" /> <br/>

Vamos a ver el contenido del archivo .htpasswd. 

<img height="20" alt="image" src="https://github.com/user-attachments/assets/ad52bf49-647c-4607-9c33-ad573dbae3f3" />

<img height="70" alt="image" src="https://github.com/user-attachments/assets/ca91d543-9243-4928-9d7f-fd075390ea26" /> <br/>

Ahora añadimos al usuario usuario2 al archivo de las contraseñas. Hacemos lo mismo para los otros usuarios. 

<img height="60" alt="image" src="https://github.com/user-attachments/assets/29716f3b-71fd-44af-9397-09dcbe85fe03" /> <br/>

Vamos a ver como queda el contenido del archivo .htpasswd. 

<img height="120" alt="image" src="https://github.com/user-attachments/assets/d1c6c68b-1c97-4c5b-a52c-6fd0ba8a7725" /> <br/>

## Punto 2. Crea dos grupos de usuarios, el primero formado por el usuario1 y el usuario2; y el segundo por el resto de usuarios.

En /etc/apache2 creamos con nano el archivo .htgroups. Ahí añadimos los grupos y los usuarios que conformarán cada grupo.

<img height="18" alt="image" src="https://github.com/user-attachments/assets/f6d02e04-8b87-476a-894b-ff2e0d37a2d7" />

<img  height="85" alt="image" src="https://github.com/user-attachments/assets/d2164f3e-f93b-4425-aa11-2cb23be61ce1" />

## Punto 3. Crea un directorio llamado privado1 que permita el acceso a todos los usuarios.

Nos vamos a /var/www/html y creamos la carpeta privado1.

<img height="20" alt="image" src="https://github.com/user-attachments/assets/02b9442e-44c2-430e-8cb1-c5ea2d28e957" />

Dentro de la carpeta privado1 creamos el fichero index.html.

<img height="20" alt="image" src="https://github.com/user-attachments/assets/86c91da8-150a-4670-9ed8-6dee783ebbff" />

<img height="120" alt="image" src="https://github.com/user-attachments/assets/69d677bb-dbb2-4eb9-9e87-cb50f2816939" />

Ahora nos vamos a /etc/apache2 y entramos en el archivo de configuración de apache2.conf para definir las características del directorio privado1.

<img height="20" alt="image" src="https://github.com/user-attachments/assets/9b55fbea-ae49-4160-8c9e-e826fbece24d" /> <br/>

<img height="85" alt="image" src="https://github.com/user-attachments/assets/df91de04-90e2-46ea-87e4-6c5db82585b9" />

Confirmamos que no tenemos fallos de sintaxis y reiniciamos Apache. 

<img height="75" alt="image" src="https://github.com/user-attachments/assets/361dffa3-a36f-4a1a-b524-4242bbd54cd1" />

Ahora nos vamos al navegador y accedemos al directorio privado1. Y vemos que nos pide la contraseña para entrar. 

<img height="250" alt="image" src="https://github.com/user-attachments/assets/9975f641-190d-46b7-8653-f8f407e31319" />

Ya podemos ver la página. Lo podemos hacer con el resto de usuarios. 

<img height="85" alt="image" src="https://github.com/user-attachments/assets/db7758d2-60e4-4286-8115-759d7f096869" /> <br/>

Podemos hacer la prueba también con curl. Le hacemos una petición sin contraseña. Vemos que nos rechaza. 

<img height="250" alt="image" src="https://github.com/user-attachments/assets/978b17d3-9c6b-4173-ad1b-d6dd13494305" />

Ahora hacemos de nuevo la petición, pero esta vez introduciendo un usuario y una contraseña. Vemos que ahora nos responde. 

<img height="230" alt="image" src="https://github.com/user-attachments/assets/10b0d83b-3f89-46f6-b272-769c8caad27e" /> <br/>

## Punto 4. Crea un directorio llamado privado2 que permita el acceso sólo a los usuarios del grupo1.

Nos vamos a /var/www/html y creamos la carpeta privado2.

<img height="20" alt="image" src="https://github.com/user-attachments/assets/9d2d67bd-79f7-4cbd-8ec4-6b6b71a2b073" />

Dentro de la carpeta privado2 creamos el fichero index.html.

<img height="20" alt="image" src="https://github.com/user-attachments/assets/3fec489f-f37a-44a3-a73d-42f96c1265c2" />

<img height="150" alt="image" src="https://github.com/user-attachments/assets/30a8b67f-9078-47db-8ca7-0c30ed767b70" />

Ahora nos vamos a /etc/apache2 y entramos en el archivo de configuración de apache2.conf para definir las características del directorio privado1.

<img height="20" alt="image" src="https://github.com/user-attachments/assets/390df4ed-5680-4ecd-9a74-35bc17b28849" /> <br/>

<img height="110" alt="image" src="https://github.com/user-attachments/assets/52305200-5802-469e-b271-e4f8be265e33" />

Ahora activamos el módulo authz_groupfile, que es necesario para autorizar usuarios mediante archivos de grupo. Y por último reiniciamos Apache. 

<img height="160" alt="image" src="https://github.com/user-attachments/assets/a1b82c1c-4e5d-4953-b053-1befa13babb5" />

Y ahora por último nos vamos al navegador y vamos a acceder al directorio privado2 con el usuario2, que pertenece al grupo1. Vemos que podemos acceder. 

<img height="200" alt="image" src="https://github.com/user-attachments/assets/273c0e5e-8ca3-46ad-ad7f-66df5a701bcf" />

<img height="100" alt="image" src="https://github.com/user-attachments/assets/21579d4f-8dae-4f27-a19b-300f293a136a" />

Por último vamos a intentar acceder con el usuario3, que pertenece al grupo2. Vemos que no podemos acceder. 

<img height="200" alt="image" src="https://github.com/user-attachments/assets/45295b56-ebb0-4102-a302-864f4b14b102" />

<img height="200" alt="image" src="https://github.com/user-attachments/assets/81755109-e997-4d24-89c3-4e188f01d522" />









