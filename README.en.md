# jar2docker

A simple web service for uploading JAR files and building Docker images based on selected Dockerfile templates.

## Features

- Upload JAR files through a web interface
- Support for selecting different Dockerfile templates
- Automatically generates recommended Docker image names
- Support for building and pushing Docker images (if Docker is available)

## Installation Requirements

Ensure the following dependencies are installed:

- Python 3.x
- Docker (optional; if Docker is not available, it will enter simulation mode)

## Usage Instructions

1. Start the service:

   ```bash
   python jar2docker.py
   ```

2. Open a browser and visit `http://localhost:8000`.

3. Upload a JAR file and select a Dockerfile template.

4. Enter the image name and tag, then click the "Build" button to start building the Docker image.

## Configuration

- Modify the `config.yml` file to configure server and Docker settings.
- Template files are stored in the `templates` directory.

## Example Template

A simple Dockerfile template is provided by default:

```Dockerfile
FROM openjdk:11-jre
COPY app.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

## Contributions

Code contributions and improvements are welcome! Please submit a Pull Request to this repository.

## License

This project is licensed under the MIT License. For details, please refer to the LICENSE file in the repository.