# Proyecto Final DevOps

Aplicación web desarrollada con FastAPI y ejecutada en un contenedor Docker. La imagen se publica automáticamente en Docker Hub mediante GitHub Actions, utilizando Git y GitFlow para el control de versiones.

## Grupo 4

- Giovanni Xavier Baño Jaya
- César Paúl Jara Pauta

## Tecnologías

- Python y FastAPI
- Git y GitFlow
- Docker
- GitHub Actions
- Docker Hub

## Repositorios

- GitHub: `https://github.com/PaulJara84/proyecto-final-devops`
- Docker Hub: `https://hub.docker.com/r/pauljara84/devops-final-project`
- Imagen: `pauljara84/devops-final-project:v1`

## Ejecución

```bash
docker run -d \
  --name devops-final-project-grupo4 \
  -p 8004:8000 \
  -e GROUP_NAME="Grupo 4" \
  -e GROUP_MEMBERS="Giovanni Xavier Baño Jaya, César Paúl Jara Pauta" \
  -e COURSE_NAME="Curso de Profesionalización en DevOps" \
  pauljara84/devops-final-project:v1
```

Abrir en el navegador:

```text
http://localhost:8004
```
