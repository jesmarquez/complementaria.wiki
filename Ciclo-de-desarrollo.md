El proyecto tienen tres ramas, la master es la versión que se encuentra en el servidor de producción, la testing que se clona en el servidor de pruebas y la develop que contiene los cambios que se encuentran en curso.

Para bajar actualizaciones de la rama de desarrollo ejecutar los siguientes comandos:

git pull origin develop
php app/console doctrine:schema:update --force
php app/console cache:clear

Para subir cambios a la rama develop: git push origin develop

Para llevar actualizaciones a la rama test en local:

git checkout testing
git merge develop

Para actualizar la instancia en el servidor de producción.

En el directorio de la aplicación y como root:
1. 1.  git pull origin master
1. 1.  git push origin master
1. 1.  php app/console doctrine:schema:update --force
1. 1.  php app/console cache:clear --env=prod --no-debug
1. 1.  php app/console assetic:dump --env=prod --no-debug
1. 1.  chmod -R 777 app/cache/
1. 1.  chmod -R 777 app/logs/

...