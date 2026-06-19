# Fitlife Orchestration

Repositorio de orquestación para FitLife. Este repositorio contiene el archivo `docker-compose.yml` que orquesta todos los microservicios y componentes de la aplicación.

## Componentes

### Microservicios
- **MS-gateway**: API Gateway (puerto 8080)
- **MS-usuarios**: Gestión de usuarios (puerto 8085)
- **MS-reservas**: Gestión de reservas (puerto 8083)
- **MS-gestionPago**: Gestión de pagos (puerto 8086)
- **MS-notificaciones**: Sistema de notificaciones (puerto 8084)
- **MS-location**: Gestión de ubicaciones (puerto 8082)

### Frontend
- **Fitlife-frontend**: Aplicación web React (puerto 3000)

### Infraestructura
- **MySQL**: 5 bases de datos (una por microservicio)
- **RabbitMQ**: Sistema de mensajería

## Requisitos Previos

Antes de ejecutar este docker-compose, asegúrate de:

1. **Tener las imágenes de Docker Hub disponibles**:
   - Cada microservicio debe tener su imagen en Docker Hub
   - Reemplaza `TU_USUARIO` en `docker-compose.yml` con tu usuario de Docker Hub

2. **Configurar los repositorios individuales**:
   - Cada microservicio debe estar en su propio repositorio con GitHub Actions
   - Los GitHub Actions deben construir y subir las imágenes a Docker Hub

## Uso

### Iniciar todos los servicios
```bash
docker-compose up -d
```

### Detener todos los servicios
```bash
docker-compose down
```

### Ver logs de un servicio específico
```bash
docker-compose logs ms-usuarios
```

### Reiniciar un servicio específico
```bash
docker-compose restart ms-usuarios
```

## Configuración

### Variables de Entorno

Edita `docker-compose.yml` y reemplaza `TU_USUARIO` con tu usuario de Docker Hub:

```yaml
ms-gateway:
  image: TU_USUARIO/fitlife-gateway:latest

ms-usuarios:
  image: TU_USUARIO/fitlife-usuarios:latest

# ... etc para cada servicio
```

### Puertos

| Servicio | Puerto |
|----------|--------|
| MS-gateway | 8080 |
| MS-usuarios | 8085 |
| MS-reservas | 8083 |
| MS-gestionPago | 8086 |
| MS-notificaciones | 8084 |
| MS-location | 8082 |
| Frontend | 3000 |
| RabbitMQ UI | 15672 |

## Arquitectura

```
Frontend (React)
    ↓
API Gateway (Spring Cloud Gateway)
    ↓
├── MS-usuarios (Spring Boot)
├── MS-reservas (Spring Boot)
├── MS-gestionPago (Spring Boot)
├── MS-notificaciones (Spring Boot)
└── MS-location (Spring Boot)
    ↓
RabbitMQ (Mensajería)
```

## Repositorios Relacionados

Este repositorio orquesta los siguientes repositorios individuales:

- [Fitlife-usuarios](https://github.com/TU_USUARIO/Fitlife-usuarios)
- [Fitlife-reservas](https://github.com/TU_USUARIO/Fitlife-reservas)
- [Fitlife-gestionPago](https://github.com/TU_USUARIO/Fitlife-gestionPago)
- [Fitlife-notificaciones](https://github.com/TU_USUARIO/Fitlife-notificaciones)
- [Fitlife-location](https://github.com/TU_USUARIO/Fitlife-location)
- [Fitlife-gateway](https://github.com/TU_USUARIO/Fitlife-gateway)
- [Fitlife-frontend](https://github.com/TU_USUARIO/Fitlife-frontend)

## Flujo de Trabajo

1. **Desarrollo**: Cada microservicio se desarrolla en su propio repositorio
2. **CI/CD**: GitHub Actions construye y sube las imágenes a Docker Hub
3. **Despliegue**: Este repositorio orquesta todas las imágenes desde Docker Hub

## Troubleshooting

### Servicio no inicia
```bash
# Ver logs del servicio
docker-compose logs nombre-servicio

# Verificar si la imagen existe
docker images | grep fitlife
```

### Error de conexión a base de datos
- Verifica que los contenedores MySQL estén saludables
- Espera a que los health checks pasen antes de iniciar los microservicios

## Contribución

Este repositorio es principalmente para orquestación. Los cambios en la lógica de negocio deben hacerse en los repositorios individuales de cada microservicio.

## Licencia

Este proyecto es parte de FitLife Gym Management System.
