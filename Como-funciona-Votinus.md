Pasos para crear una votación
-----------------------------

1. Seguir todos los pasos para [ejecutar el proyecto con docker](https://github.com/wadobo/votinus/#ejecutar-con-docker).

2. Entrar en http://localhost:8000/admin utilizando el usuario creado.

[FOTO]

3. Crear votación (Voting), importante añadirnos como autoridad.

[FOTO]

4. Antes de poder votar (http://localhost:8000/booth/<id_votacion>/), necesitamos completar los siguientes requisitos:

* La votación está abierta
* Intentas realizar el voto con un usuario que tenga los permisos necesarios (añadido en el censo)

NOTA: podemos ver el estado de una votación entrando en http://localhost:8000/visualizer/<id_votacion>/

4.1 Abrimos la votación

[FOTO]

4.2 Desde el admin (http://localhost:8000/admin), nos creamos diferentes usuarios y los añadimos al censo

[FOTO]

5. Votamos (http://localhost:8000/booth/<id_votacion>/)

6. Cerramos votación y hacemos el recuento. Al realizar el recuento, también se realiza un postprocesado de votos para aplicar identidad, cremallera, paridad o algún otro proceso de recuento.

[FOTO]

7. Visualizamos los resultados (http://localhost:8000/visualizer/<id_votacion>/)

[TODO] foto del recuento
