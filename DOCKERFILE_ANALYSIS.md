version: '3.8'

services:
api:
build: .
ports: - "8000:8000"
environment: - DATABASE_URL=postgresql://postgres:postgres@db:5432/orders_db
depends_on: - db

db:
image: postgres:15-alpine
ports: - "5432:5432"
environment: - POSTGRES_USER=postgres - POSTGRES_PASSWORD=postgres - POSTGRES_DB=orders_db
volumes: - postgres_data:/var/lib/postgresql/data

volumes:
postgres_data:# Docker Analysis and Best Practices for MM Order API

## Project Overview

The `mm-order-api` is a FastAPI-based order management system that uses:

- Python 3.13
- FastAPI web framework
- PostgreSQL database with SQLAlchemy ORM
- UV package manager for dependency management
- Multi-stage Docker build for optimization

## Current Dockerfile Analysis

### Dockerfile Breakdown

```dockerfile
# Multi-stage Docker build for Python FastAPI application

# Build stage - includes build tools and compilers
FROM python:3.13-slim as builder

# Set working directory
WORKDIR /app

# Install system dependencies needed for building
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Install UV package manager
RUN pip install uv

# Copy project files
COPY pyproject.toml uv.lock ./

# Install dependencies using UV (this creates .venv directory)
RUN uv sync --frozen

# Runtime stage - minimal image for running the application
FROM python:3.13-slim as runtime

# Set working directory
WORKDIR /app

# Install only runtime system dependencies (no build tools)
RUN apt-get update && apt-get install -y \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

# Copy the virtual environment from builder stage
COPY --from=builder /app/.venv /app/.venv

# Copy application code
COPY app/ ./app/

# Make sure we use venv
ENV PATH="/app/.venv/bin:$PATH"

# Set environment variables
ENV PYTHONPATH=/app
ENV DATABASE_URL=postgresql://user:password@localhost:5432/orders_db

# Expose the port the app runs on
EXPOSE 8000

# Run the application using the virtual environment
CMD ["python", "app/main.py"]
```

## Best Practices Currently Implemented

### ✅ **Multi-Stage Build**

- **What it does**: Uses two stages - `builder` for compiling dependencies and `runtime` for running the app
- **Benefits**: Reduces final image size by excluding build tools and dependencies from runtime image
- **Impact**: Significantly smaller production images (often 50-70% size reduction)

### ✅ **Slim Base Images**

- **What it does**: Uses `python:3.13-slim` instead of full Python image
- **Benefits**: Smaller attack surface, faster pulls, reduced storage
- **Impact**: Base image is ~100MB vs ~800MB+ for full Python image

### ✅ **Dependency Caching Optimization**

- **What it does**: Copies `pyproject.toml` and `uv.lock` before application code
- **Benefits**: Docker layer caching - dependencies only rebuild when these files change
- **Impact**: Faster builds during development

### ✅ **Package Cache Cleanup**

- **What it does**: `rm -rf /var/lib/apt/lists/*` after apt installations
- **Benefits**: Removes package manager cache, reducing image size
- **Impact**: Several MB saved per apt-get operation

### ✅ **Runtime-Only Dependencies**

- **What it does**: Builder stage has `gcc` and `libpq-dev`, runtime only has `libpq5`
- **Benefits**: Runtime image doesn't include build tools, reducing size and attack surface
- **Impact**: More secure and smaller production image

### ✅ **Modern Package Manager**

- **What it does**: Uses UV instead of pip for faster dependency resolution
- **Benefits**: Faster installs, better dependency resolution, deterministic builds
- **Impact**: Significantly faster build times

### ✅ **Frozen Dependencies**

- **What it does**: Uses `uv sync --frozen` which respects the lock file exactly
- **Benefits**: Reproducible builds, consistent dependency versions
- **Impact**: Eliminates "works on my machine" issues

## Recommendations for Improvement

### 🔧 **Security Enhancements**

#### 1. Remove Hardcoded Database Credentials

**Current Issue**:

```dockerfile
ENV DATABASE_URL=postgresql://user:password@localhost:5432/orders_db
```

**Recommended Fix**:

```dockerfile
# Remove the hardcoded DATABASE_URL completely
# Let it be passed at runtime via docker run -e or docker-compose
```

**Why**: Hardcoded credentials in images are a major security vulnerability.

#### 2. Use Non-Root User

**Add before EXPOSE**:

```dockerfile
# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser
RUN chown -R appuser:appuser /app
USER appuser
```

**Benefits**: Follows principle of least privilege, reduces security risks.

#### 3. Use Specific Image Tags

**Current**:

```dockerfile
FROM python:3.13-slim as builder
```

**Recommended**:

```dockerfile
FROM python:3.13.0-slim as builder
```

**Benefits**: Ensures reproducible builds by avoiding "latest" tag drift.

### 🚀 **Performance Optimizations**

#### 1. Optimize Layer Ordering

**Current order can be improved**:

```dockerfile
# Better layer ordering
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen

# Copy code last (changes most frequently)
COPY app/ ./app/
```

#### 2. Use .dockerignore File

**Create `.dockerignore`**:

```
__pycache__/
*.pyc
*.pyo
*.pyd
.git/
.pytest_cache/
.coverage
.env
.venv/
node_modules/
.DS_Store
```

**Benefits**: Faster builds, smaller build context.

### 🏗️ **Production Readiness**

#### 1. Health Check

**Add**:

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD python -c "import requests; requests.get('http://localhost:8000/health')" || exit 1
```

#### 2. Proper Signal Handling

**Current CMD**:

```dockerfile
CMD ["python", "app/main.py"]
```

**Recommended**:

```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Benefits**: Better signal handling, graceful shutdowns, production-ready server.

### 📊 **Build Optimization**

#### 1. BuildKit Features

**Add to top of Dockerfile**:

```dockerfile
# syntax=docker/dockerfile:1.4
```

#### 2. Cache Mounts for UV

```dockerfile
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen
```

## Complete Improved Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.4
# Multi-stage Docker build for Python FastAPI application

# Build stage - includes build tools and compilers
FROM python:3.13.0-slim as builder

# Set working directory
WORKDIR /app

# Install system dependencies needed for building
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# Install UV package manager
RUN pip install --no-cache-dir uv

# Copy dependency files
COPY pyproject.toml uv.lock ./

# Install dependencies using UV with cache mount
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen

# Runtime stage - minimal image for running the application
FROM python:3.13.0-slim as runtime

# Set working directory
WORKDIR /app

# Install only runtime system dependencies
RUN apt-get update && apt-get install -y \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

# Copy the virtual environment from builder stage
COPY --from=builder /app/.venv /app/.venv

# Copy application code
COPY app/ ./app/

# Change ownership to non-root user
RUN chown -R appuser:appuser /app

# Switch to non-root user
USER appuser

# Make sure we use venv
ENV PATH="/app/.venv/bin:$PATH"

# Set environment variables
ENV PYTHONPATH=/app
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Expose the port the app runs on
EXPOSE 8000

# Add health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

# Run the application using uvicorn for production
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Docker Best Practices Summary

### 🔒 **Security Best Practices**

1. **Never hardcode secrets** - Use environment variables or secrets management
2. **Use non-root users** - Run containers with least privileges
3. **Scan for vulnerabilities** - Use tools like `docker scan` or Snyk
4. **Use specific image tags** - Avoid `latest` in production
5. **Minimize attack surface** - Use minimal base images, remove unnecessary packages

### 📦 **Image Size Optimization**

1. **Multi-stage builds** - Separate build and runtime environments
2. **Use .dockerignore** - Exclude unnecessary files from build context
3. **Minimize layers** - Combine RUN commands where logical
4. **Clean package caches** - Remove apt cache and temp files
5. **Use slim/alpine images** - Choose minimal base images

### ⚡ **Build Performance**

1. **Order layers by change frequency** - Dependencies first, code last
2. **Use BuildKit** - Enable advanced Docker features
3. **Cache mount points** - Speed up package installations
4. **Leverage layer caching** - Structure Dockerfile for maximum cache hits

### 🚀 **Production Readiness**

1. **Health checks** - Enable container health monitoring
2. **Proper signal handling** - Use production WSGI/ASGI servers
3. **Resource limits** - Set memory and CPU constraints
4. **Logging configuration** - Structured logging for observability
5. **Environment-specific configs** - Use environment variables

### 🔧 **Development vs Production**

- **Development**: Fast builds, debugging tools, hot reloading
- **Production**: Security, minimal size, health checks, monitoring

## Usage Examples

### Build the image:

```bash
docker build -t mm-order-api:latest .
```

### Run with proper environment variables:

```bash
docker run -d \
  --name mm-order-api \
  -p 8000:8000 \
  -e DATABASE_URL="postgresql://user:password@db:5432/orders_db" \
  mm-order-api:latest
```

### Using Docker Compose (recommended):

```yaml
version: "3.8"
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/orders_db
    depends_on:
      - db

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=orders_db
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

## Monitoring and Observability

### Health Check Endpoint

The application includes a `/health` endpoint that:

- Tests database connectivity
- Returns service status
- Can be used by orchestrators (Kubernetes, Docker Swarm)

### Container Logs

```bash
# View logs
docker logs mm-order-api

# Follow logs
docker logs -f mm-order-api
```

This Dockerfile demonstrates modern containerization practices and provides a solid foundation for deploying FastAPI applications in production environments.
