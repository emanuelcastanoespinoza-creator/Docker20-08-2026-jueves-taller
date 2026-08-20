# Escenario 1 - Ejercicio: WordPress + MariaDB + phpMyAdmin

## Como levantar el stack

1. Verifica que existe el archivo .env (ya incluido) con las credenciales.
2. Ejecuta:
   docker-compose up -d
3. Accede a:
   - WordPress: http://localhost:8080
   - phpMyAdmin: http://localhost:8081

## Detener
   docker-compose down

## Detener y borrar datos
   docker-compose down -v
