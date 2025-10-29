# Makefile for Docker Compose and Trivy scanning

# Variables
IMAGE_NAME = trivy-secure
IMAGE_TAG = latest

.PHONY: build start scan logs down

build:
	docker build -f Dockerfile.secure -t $(IMAGE_NAME):$(IMAGE_TAG) .

start:
	docker-compose up -d

scan:
	trivy image --severity HIGH,CRITICAL --format json --output trivy-secure-report.json --exit-code 1 $(IMAGE_NAME):$(IMAGE_TAG)

logs:
	docker-compose logs --tail=50

down:
	docker-compose down -v