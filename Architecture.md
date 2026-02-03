# Architecture

## Architectuurstijl
De applicatie is opgebouwd volgens een **client-server architectuur** en maakt gebruik van het **MVC-pattern** binnen Laravel.

## Backend
- Laravel verzorgt routing, businesslogica en dataverwerking
- Controllers handelen gebruikersacties af
- Models communiceren met de database

## Frontend
- Frontend assets worden beheerd via Node.js
- Styling gebeurt met Tailwind CSS
- Views worden gerenderd via Laravel resources

## Communicatie
- Frontend communiceert met backend via HTTP requests
- Realtime communicatie is momenteel niet geïmplementeerd
