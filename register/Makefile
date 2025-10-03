#!/bin/bash

# Makefile for register
# Author: Sergio Moreno
# Date: 2025-10-02

OS = $(shell uname) # Detecta el sistema operativo
UID = $(shell id -u) # Obtiene el UID del usuario actual
DOCKER_BE = register_service_backend # Nombre del servicio backend de registro
NAMESERVER_IP = $(shell ip address | grep docker0) # IP del nameserver (para Linux, se puede ajustar según sea necesario)

# Determina el sistema operativo y asigna la IP del nameserver en consecuencia
ifeq ($(OS),Darwin) # macOS
	NAMESERVER_IP = host.docker.internal
else ifeq ($(NAMESERVER_IP),) # Windows
	NAMESERVER_IP = $(shell grep nameserver /etc/resolv.conf | cut -d ' ' -f 2)
else # Linux
	NAMESERVER_IP = $(NAMESERVER_IP) # Replace this IP with your "docker0" IP if needed (run `ip address` to find it)
endif

#help: ## Muestra esta ayuda
#	@echo "Makefile para contenedores Docker del servicio de registro"
#	@echo ""
#	@echo "Uso: make [opción]"
#	@echo ""
#	@echo "opción:"
#	@grep '^[a-zA-Z0-9_-]\+:\s*##' ${MAKEFILE_LIST} | column -t -c 2 -s ':#'

help: ## Muestra esta ayuda
	@printf "\n"
	@printf "\033[1;34mMakefile para contenedores Docker del servicio de registro\033[0m\n\n"
	@printf "\033[1;32m>>> Uso:\033[0m make [opción]\n\n"
	@printf "\033[1;33mOpciones disponibles:\033[0m\n"
	@grep '^[a-zA-Z0-9_-]\+:\s*##' ${MAKEFILE_LIST} | column -t -c 2 -s ':#'
	@printf "\n"

start: ## Inicia los contenedores Docker
	docker network create microservices_network || true
	cp -n docker-compose.yml.dist docker-compose.yml || true
	cp -n .env.dist .env || true
	U_ID=${UID} docker-compose up -d

stop: ## Detiene los contenedores Docker
	U_ID=${UID} docker-compose stop

restart: ## Reinicia los contenedores Docker
	$(MAKE) stop && $(MAKE) start

build: ## Reconstruye todos los contenedores Docker
	docker network create microservices_network || true
	cp -n docker-compose.yml.dist docker-compose.yml || true
	cp -n .env.dist .env || true
	U_ID=${UID} docker-compose build --no-cache

prepare: ## Ejecuta tareas de preparación (instala dependencias, etc.)
	$(MAKE) composer-install

# Backend commands
composer-install: ## Instala las dependencias de Composer en el contenedor backend
	U_ID=${UID} docker exec --user ${UID} -it ${DOCKER_BE} composer install --no-interaction
be-logs: ## Tails the Symfony dev log
	U_ID=${UID} docker exec -it --user ${UID} ${DOCKER_BE} tail -f var/log/dev.log
# End backend commands

ssh-be: ## Abre una shell en el contenedor backend
	U_ID=${UID} docker exec -it --user ${UID} ${DOCKER_BE} bash

code-style: ## Aplica las reglas de PHP CS Fixer al código fuente en el contenedor backend
	U_ID=${UID} docker exec -it --user ${UID} ${DOCKER_BE} php-cs-fixer fix src --rules=@Symfony
	#U_ID=${UID} docker exec -it --user ${UID} ${DOCKER_BE} php-cs-fixer fix tests --rules=@Symfony