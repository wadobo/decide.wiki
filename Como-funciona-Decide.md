Pasos para crear una votación
-----------------------------

### 1. Seguir todos los pasos para [ejecutar el proyecto con docker](https://github.com/wadobo/decide/#ejecutar-con-docker).

### 2. Entrar en http://10.5.0.1:8000/admin utilizando el usuario creado.

![Login admin](https://raw.githubusercontent.com/wadobo/decide/master/resources/login.png)

### 3. Crear votación (Voting), importante añadirnos como autoridad.

Click en Votings
![Admin](https://raw.githubusercontent.com/wadobo/decide/master/resources/admin.png)

Click en Add Voting 
![Votación](https://raw.githubusercontent.com/wadobo/decide/master/resources/voting.png)

Rellenar campos, incluida autoridad y nueva pregunta
Para la autoridad, utilizar la url: http://10.5.0.1:8000
![Nueva votación](https://raw.githubusercontent.com/wadobo/decide/master/resources/new_voting.png)

### 4. Antes de poder votar (http://10.5.0.1:8000/booth/<id_votacion>/), necesitamos completar los siguientes requisitos:

* La votación está abierta
* Intentas realizar el voto con un usuario que tenga los permisos necesarios (añadido en el censo)

NOTA: podemos ver el estado de una votación entrando en http://10.5.0.1:8000/visualizer/<id_votacion>/

#### 4.1 Abrimos la votación

Seleccionamos la votación, seleccionamos Start y pulsamos en GO.
![Comandos de votación](https://raw.githubusercontent.com/wadobo/decide/master/resources/command_votings.png)

#### 4.2 Desde el admin (http://10.5.0.1:8000/admin), nos creamos diferentes usuarios y los añadimos al censo

Entramos en User y añadimos nuevos usuarios
![Lista de usuarios](https://raw.githubusercontent.com/wadobo/decide/master/resources/users.png)

![Nuevo usuario](https://raw.githubusercontent.com/wadobo/decide/master/resources/new_user.png)

Los usuarios creados los añadimos al censo (Para ver el id de la votación y de los usuarios, podemos entrar en el usuario específico y ver en la url el id correspondiente):
![Censo](https://raw.githubusercontent.com/wadobo/decide/master/resources/new_census.png)

### 5. Votamos (http://10.5.0.1:8000/booth/<id_votacion>/)

![Login votación](https://raw.githubusercontent.com/wadobo/decide/master/resources/booth.png)

![Usuario logeado en votación](https://raw.githubusercontent.com/wadobo/decide/master/resources/booth_login.png)

![Voto de usuario sin permisos](https://raw.githubusercontent.com/wadobo/decide/master/resources/booth_unauth.png)

![Voto de usuario con permisos](https://raw.githubusercontent.com/wadobo/decide/master/resources/booth_success_vote.png)

### 6. Cerramos votación y hacemos el recuento. Al realizar el recuento, también se realiza un postprocesado de votos para aplicar identidad, cremallera, paridad o algún otro proceso de recuento.

Seleccionamos la votación, seleccionamos Stop y pulsamos en GO.
Seleccionamos la votación, seleccionamos Tally y pulsamos en GO.
![Comandos de votación](https://raw.githubusercontent.com/wadobo/decide/master/resources/command_votings.png)

### 7. Visualizamos los resultados (http://10.5.0.1:8000/visualizer/<id_votacion>/)

![Resultados](https://raw.githubusercontent.com/wadobo/decide/master/resources/visualizer_results.png)
