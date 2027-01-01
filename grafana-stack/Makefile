# Variables
APP_NAME := grafana-stack

# Include common definitions and targets
include ../common.mk

# Default target
all: help

# `make dns` from common.mk only adds the Grafana domain; add Loki and Alloy too
HOSTS_FILE ?= /etc/hosts
SUDO ?= sudo

dns: dns-extra

dns-extra: check-env
	@$(get_domain_vars); \
	for key in LOKI:loki ALLOY:alloy; do \
		prefix=$$(grep "^$${key%:*}_DOMAIN_PREFIX=" $(ENV_FILE) | cut -d '=' -f2 | tr -d ' "'); \
		host="$${prefix:-$${key#*:}}.$${DOMAIN_VALUE}"; \
		if grep -qwF "$${host}" $(HOSTS_FILE); then \
			printf "$(GREEN)✓ $${host} already exists in $(HOSTS_FILE).$(NC)\n"; \
		else \
			printf "$(YELLOW)Adding $${host} to $(HOSTS_FILE) (requires sudo)...$(NC)\n"; \
			echo "127.0.0.1       $${host}" | $(SUDO) tee -a $(HOSTS_FILE) > /dev/null || exit 1; \
		fi; \
	done

# Help message
help:
	@echo "Available commands:"
	@$(info $(COMMON_HELP))
	@echo "  traefik-logs   - View Traefik logs for Grafana"
	@echo "  help           - Show this help message"

# View Traefik logs filtered by app name
traefik-logs:
	@cd ../traefik && $(DOCKER_COMPOSE) logs -f | grep --line-buffered -i grafana

.PHONY: all help traefik-logs dns-extra
