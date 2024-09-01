# PHP CS Fixer

CS Fixer benötigt keine weiteren Konfigurationen. Das Script öffnet die `composer.json` installiert die benötigten
Packages (`require-dev`) und führt die dort bereitgestellten Scripte aus (`cs-dry` und `cs-fix`).
In der `.php-cs-fixer.dist.php` wird
das [Redaxo Regelset](https://github.com/redaxo/php-cs-fixer-config/blob/main/src/Config.php) integriert.

## PHP CS Fixer lokal ausführen

PHP CS Fixer kann auch lokal ausgeführt werden. Hierzu muss auf dem System einmalig
global [Composer](https://getcomposer.org/download) installiert werden.
Anschließend führt man in der Console einmalig `composer install` hiermit werden die Packages aus `require-dev` lokal
installiert.

Nun kann man jederzeit mit `composer cs-dry` aktuelle Fehler anzeigen lassen, und/oder mit `composer cs-fix` gefundene
Fehler beheben lassen.