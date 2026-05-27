# Frontend - EV2 Innovatech

Este proyecto corresponde a la capa de presentación de la solución para Innovatech Chile, desarrollada como parte de la Evaluación Parcial N°2 de la asignatura Introducción a Herramientas DevOps.

## 🏗️ Arquitectura Técnica
La aplicación se basa en una arquitectura de tres capas, utilizando **React.js** para la interfaz de usuario y **Nginx** como servidor web y proxy inverso.

- **Diseño**: Aplicación de página única (SPA).
- **Contenedorización**: Implementación de Docker con *multi-stage build* para optimizar el tamaño de la imagen final y garantizar seguridad mediante ejecución con usuario no root.
- **Proxy Inverso**: Nginx gestiona el tráfico y redirige las peticiones `/api/v1/` hacia los microservicios de backend desplegados en la red privada de AWS.

## 🚀 Pipeline CI/CD
El despliegue está automatizado mediante **GitHub Actions**.
1. **Trigger**: El pipeline se ejecuta automáticamente al realizar un `push` sobre la rama `deploy`.
2. **Build & Push**: Construye la imagen Docker y la publica en **Amazon ECR**.
3. **Deploy**: Utiliza **AWS Systems Manager (SSM)** para ejecutar comandos de actualización en la instancia EC2 pública sin necesidad de exponer puertos SSH.

## 🔐 Gestión de Seguridad
La aplicación sigue estrictas prácticas de seguridad DevOps:
- **Secrets**: Se utilizan *GitHub Repository Secrets* para la gestión segura de credenciales AWS (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`).
- **Network Policy**: El frontend actúa como único punto de entrada público, manteniendo los microservicios backend aislados en una subred privada, cumpliendo con las políticas de seguridad de AWS.

## 🛠️ Cómo ejecutar el proyecto
### Requisitos
- Docker y Docker Compose instalados.

### Despliegue Local
1. Clonar el repositorio.
2. Ejecutar el build: `docker build -t tienda-frontend .`
3. Levantar el servicio: `docker run -d -p 80:80 tienda-frontend`
