Welcome to the complementaria wiki!

Actualización de symfony.

1. php composer.phar self-update
2. php composer.phar update

Actualización del aplicativo en servidor de producción
git pull origin master
php app/console cache:clear --env=prod --no-debug
php app/console assetic:dump --env=prod --no-debug
