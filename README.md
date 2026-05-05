# SpringAIDemo

SpringAIDemo is a sample Spring Boot application demonstrating how to integrate AI-related functionality into a Java/Spring application. This repository provides a clean starting point for building services that connect to AI APIs, process requests, and expose simple REST endpoints.

> Note: This README is intentionally generic. Update the sections below with repository-specific details (endpoints, configuration names, credentials, examples) as you add features.

## Table of Contents

- Project overview
- Features
- Tech stack
- Prerequisites
- Getting started
  - Configuration
  - Run locally
  - Build
  - Docker (optional)
- API / Endpoints
- Tests
- Contributing
- License

## Project overview

This project is intended as a demo and template for adding AI capabilities to a Spring Boot application. Common use-cases include:

- Calling external AI services (e.g., OpenAI, Hugging Face, custom models)
- Processing and storing text or embeddings
- Exposing REST endpoints to accept prompts and return AI responses
- Implementing request/response logging, rate limiting, and retry patterns

## Features

- Spring Boot web application
- REST API endpoints for demo AI operations
- Configuration for external AI providers via environment variables or application properties
- Unit/integration test structure

## Tech stack

- Java 17+ (or the Java version used by this project)
- Spring Boot
- Maven (or Gradle — adjust commands below if using Gradle)
- (Optional) Docker

## Prerequisites

- Java 17+ SDK installed
- Maven 3.6+ (if using Maven)
- An API key for any external AI provider used (set via environment variable or properties file)

## Getting started

1. Clone the repository

   git clone https://github.com/badrman/SpringAIDemo.git
   cd SpringAIDemo

2. Configuration

Applications typically read configuration from src/main/resources/application.yml (or application.properties) and environment variables.

Common environment variables (adjust to your implementation):

- AI_PROVIDER_API_KEY - API key for the AI provider (e.g. OpenAI)
- AI_PROVIDER_BASE_URL - Base URL for the AI provider (optional)

You can also create an `application-local.yml` and set `spring.profiles.active=local` when running locally.

Example (Linux/macOS):

   export AI_PROVIDER_API_KEY="your_api_key_here"

Or provide configuration in `src/main/resources/application.yml` (avoid committing secrets to source control).

3. Run locally (Maven)

   mvn spring-boot:run

Or run the packaged jar after building:

   mvn clean package
   java -jar target/spring-ai-demo-0.0.1-SNAPSHOT.jar

Adjust the artifact name to match your project's artifactId and version.

4. Docker (optional)

- Build image:

   docker build -t spring-ai-demo .

- Run container (example passing API key):

   docker run -e AI_PROVIDER_API_KEY=$AI_PROVIDER_API_KEY -p 8080:8080 spring-ai-demo

## API / Endpoints

Add concrete endpoints and examples once the controllers are implemented. Example placeholder endpoints:

- POST /api/v1/ai/generate
  - Request: { "prompt": "Write a short poem about Spring" }
  - Response: { "text": "...generated text..." }

- POST /api/v1/ai/embeddings
  - Request: { "text": "Some text to embed" }
  - Response: { "embedding": [0.1, 0.2, ...] }

Use curl or HTTP client tools to test endpoints.

Example curl:

   curl -X POST http://localhost:8080/api/v1/ai/generate -H "Content-Type: application/json" -d '{"prompt":"Hello"}'

## Tests

Run unit and integration tests with Maven:

   mvn test

Add integration tests that mock external AI providers or use recorded responses to avoid calling live APIs in CI.

## Contributing

Contributions are welcome. Suggested workflow:

1. Fork the repository
2. Create a feature branch: git checkout -b feature/your-feature
3. Commit your changes and push the branch
4. Open a pull request describing your changes

Please follow Java and Spring idioms and include tests for new functionality.

## Security

- Do not commit secrets (API keys, credentials) to the repository.
- Use environment variables, secrets management, or encrypted configuration for production.

## License

Specify your preferred license here (e.g., MIT, Apache-2.0). If you don't have a license yet, add one to the repository root as LICENSE.

---

If you want, I can:

- Inspect the repository and update this README with concrete endpoints and setup instructions based on the actual code.
- Add a CONTRIBUTING.md or LICENSE file.
- Create example env files or Docker Compose for local development.

Tell me how you'd like to proceed.