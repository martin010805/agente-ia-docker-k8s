# Agente de IA - Docker & Kubernetes Fundamentals

Este proyecto demuestra la contenedorización y orquestación de un agente de IA como parte del Módulo 1 del programa de Ingeniería de Software.

## Componentes
- **Dockerfile**: Configurado para crear una imagen ligera basada en Python 3.9-slim.
- **Kubernetes Deployment**: Manifiesto para desplegar 2 réplicas del agente, asegurando alta disponibilidad y escalabilidad horizontal.
- **Estrategia Cloud Native**: Implementación de infraestructura inmutable y microservicios.

## Cómo ejecutar
1. Construir imagen: `docker build -t mi-agente-ia:v1 .`
2. Desplegar en K8s: `kubectl apply -f deployment.yaml`
