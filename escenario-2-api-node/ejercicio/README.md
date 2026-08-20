# Escenario 2 - API REST Node.js + PostgreSQL

API REST con CRUD completo de usuarios, conectada a PostgreSQL, con validacion de datos, migraciones automaticas y administracion visual via pgAdmin.

## Estructura

ejercicio/
  .env.example       # Plantilla de variables de entorno
  docker-compose.yml
  Makefile
  init-scripts/
    01-init.sql       # Migracion: crea tabla usuarios y datos semilla
  src/
    Dockerfile
    package.json
    server.js

## Como levantar el stack

1. Copia el archivo de ejemplo y ajusta los valores: cp .env.example .env
2. Levanta los contenedores: make build (o sin Makefile: docker-compose up -d --build)
3. Verifica que los 3 servicios esten arriba: docker-compose ps

## Servicios y puertos

- api: puerto 3001 (API REST Node.js + Express)
- db: puerto 5433 (PostgreSQL 15)
- pgadmin: puerto 5050 (Administracion visual de PostgreSQL)

## Variables de entorno (.env)

- DB_HOST: host de la base de datos (db)
- DB_PORT: puerto interno de PostgreSQL (5432)
- DB_USER: usuario de PostgreSQL
- DB_PASSWORD: password de PostgreSQL
- DB_NAME: nombre de la base de datos
- PORT: puerto interno de la API (3000)
- PGADMIN_EMAIL: email de acceso a pgAdmin
- PGADMIN_PASSWORD: password de acceso a pgAdmin

## Endpoints

### GET /health
Chequeo de estado del servicio.
curl http://localhost:3001/health

### GET /usuarios
Lista todos los usuarios.
curl http://localhost:3001/usuarios

### POST /usuarios
Crea un usuario. Valida que nombre no este vacio y que email tenga formato valido.
curl -X POST http://localhost:3001/usuarios -H "Content-Type: application/json" -d "{\"nombre\":\"Juan Perez\",\"email\":\"juan@test.com\"}"

### PUT /usuarios/:id
Actualiza nombre y email de un usuario existente.
curl -X PUT http://localhost:3001/usuarios/1 -H "Content-Type: application/json" -d "{\"nombre\":\"Juan Editado\",\"email\":\"juan.editado@test.com\"}"

### DELETE /usuarios/:id
Elimina un usuario por id.
curl -X DELETE http://localhost:3001/usuarios/1

## Migraciones

El script init-scripts/01-init.sql se ejecuta automaticamente la primera vez que se crea el volumen de PostgreSQL, creando la tabla usuarios y un registro semilla.

## pgAdmin

Accede en http://localhost:5050 con las credenciales de PGADMIN_EMAIL / PGADMIN_PASSWORD del .env. Al registrar el servidor, usa:
- Host: db
- Port: 5432
- Maintenance database: el valor de DB_NAME
- Usuario/password: los de DB_USER / DB_PASSWORD

## Comandos utiles (Makefile)

- make up: levanta los contenedores
- make down: detiene los contenedores
- make build: reconstruye y levanta
- make logs: muestra logs en vivo
- make ps: estado de los contenedores
- make restart: reinicia los servicios
- make clean: detiene y elimina volumenes
