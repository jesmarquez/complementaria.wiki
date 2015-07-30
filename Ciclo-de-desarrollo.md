El proyecto tienen tres ramas, la master es la versión que se encuentra en el servidor de producción, la testing que se clona en el servidor de pruebas y la develop que contiene los cambios que se encuentran en curso.

Para bajar actualizaciones de la rama de desarrollo ejecutar los siguientes comandos:

git push origin develop
php app/console doctrine:schema:update --force
php app/console cache:clear

Para bajar cambios a la rama develop: git pull origin develop

...