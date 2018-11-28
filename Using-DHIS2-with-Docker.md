DHIS2 Docker image: https://github.com/pgracio/dhis2-docker

Creo que al final había encontrado que docker-compose stop y docker-compose restart eran los comandos que no borraban la base de datos, mientras que docker-compose up -d limpia la base de datos.

Quizás antes de continuar agregando cosas, probá agregar algo custom y luego hacer 

docker-compose stop

docker-compose restart