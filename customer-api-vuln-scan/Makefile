# Makefile for Docker Security Scanning with Trivy
.PHONY: all build scan clean help setup install-trivy install-deps build-baseline build-secure scan-baseline scan-secure compare

# Default target
all: build scan

# Variables
BASELINE_IMAGE = customer-api:baseline
SECURE_IMAGE = customer-api:secure

# Help target
help:
	@echo "Available targets:"
	@echo "  all           - Build and scan both images"
	@echo "  setup         - Setup environment and install all dependencies"
	@echo "  build         - Build both baseline and secure images"
	@echo "  scan          - Scan both images and compare results"
	@echo "  build-baseline - Build only baseline image"
	@echo "  build-secure  - Build only secure image"
	@echo "  scan-baseline - Scan only baseline image"
	@echo "  scan-secure   - Scan only secure image"
	@echo "  install-deps  - Install dependencies (curl)"
	@echo "  install-trivy - Install Trivy scanner"
	@echo "  compare       - Run complete comparison workflow"
	@echo "  clean         - Remove built images"

# Setup environment and dependencies
setup: install-deps install-trivy
	@echo "Environment setup completed"

# Install dependencies
install-deps:
	@echo "Installing dependencies (curl)..."
	@apk add --no-cache curl

# Install Trivy
install-trivy:
	@echo "Installing Trivy..."
	@curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b /usr/local/bin

# Build targets
build: build-baseline build-secure

build-baseline:
	@echo "Building BASELINE image: node:14 (full image, root user)..."
	@docker build -f Dockerfile.baseline -t $(BASELINE_IMAGE) .

build-secure:
	@echo "Building SECURE image: node:14-alpine (minimal, non-root user)..."
	@docker build -f Dockerfile.secure -t $(SECURE_IMAGE) .

# Scan targets
scan: scan-baseline scan-secure

scan-baseline:
	@echo "Scanning BASELINE: node:14 for HIGH/CRITICAL vulnerabilities..."
	@trivy image --severity HIGH,CRITICAL --ignore-unfixed $(BASELINE_IMAGE) || true

scan-secure:
	@echo "Scanning SECURE: node:14-alpine for HIGH/CRITICAL vulnerabilities..."
	@trivy image --severity HIGH,CRITICAL --ignore-unfixed $(SECURE_IMAGE)

# Complete comparison workflow
compare: build scan
	@echo "COMPARISON COMPLETE"
	@echo "Baseline vs Secure scan results above"

# Clean up
clean:
	@echo "Removing Docker images..."
	@docker rmi $(BASELINE_IMAGE) $(SECURE_IMAGE) 2>/dev/null || true
	@echo "Cleanup complete"