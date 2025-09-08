# Ollama Docker Container

This project provides a Docker container setup for running Ollama models.

## Quick Start

1. Build and start the container:
```bash
docker-compose up -d
```

2. Pull a model (example with llama2):
```bash
docker exec ollama-server ollama pull llama2
```

3. Test the API:
```bash
curl http://localhost:11434/api/tags
```

## Usage

### Pulling Models
```bash
# Pull a specific model
docker exec ollama-server ollama pull <model-name>

# List available models
docker exec ollama-server ollama list
```

### Running Models
```bash
# Run a model interactively
docker exec -it ollama-server ollama run <model-name>

# Generate text via API
curl http://localhost:11434/api/generate -d '{
  "model": "llama2",
  "prompt": "Why is the sky blue?",
  "stream": false
}'
```

### Managing Models
```bash
# Remove a model
docker exec ollama-server ollama rm <model-name>

# Show model information
docker exec ollama-server ollama show <model-name>
```

## Configuration

- **Port**: 11434 (configurable in docker-compose.yaml)
- **Data persistence**: Models are stored in the `ollama_data` volume
- **Custom models**: Place custom models in the `./models` directory

## Health Check

The container includes a health check that verifies the Ollama API is responding. You can check the status with:

```bash
docker ps
```

## Stopping the Service

```bash
docker-compose down
```

To also remove the data volume:
```bash
docker-compose down -v
```
