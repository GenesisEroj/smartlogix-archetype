# SmartLogix Microservice Archetype

Arquetipo Maven para generar microservicios SmartLogix basados en **Spring Boot**.
Proporciona una estructura base lista para usar, con configuración JPA y convenciones del proyecto.

## Estructura generada

```
nuevo-microservicio/
├── src/
│   └── main/
│       ├── java/
│       │   └── Application.java       # Clase principal Spring Boot
│       └── resources/
│           └── application.properties # Configuración base
└── pom.xml                            # Dependencias Spring Boot + JPA + MySQL
```

## Requisitos

- Java 17+
- Maven 3.9+

## Paso 1 — Instalar el arquetipo en el repositorio local

```bash
git clone https://github.com/GenesisEroj/smartlogix-archetype.git
cd smartlogix-archetype
mvn install
```

## Paso 2 — Generar un nuevo microservicio

```bash
mvn archetype:generate \
  -DarchetypeGroupId=com.smartlogix \
  -DarchetypeArtifactId=smartlogix-microservice-archetype \
  -DarchetypeVersion=1.0.0 \
  -DgroupId=com.smartlogix \
  -DartifactId=smartlogix-ms-nuevo \
  -Dversion=1.0.0 \
  -DinteractiveMode=false
```

El comando generará el proyecto en la carpeta `smartlogix-ms-nuevo/`.

## Paso 3 — Ejecutar el microservicio generado

```bash
cd smartlogix-ms-nuevo
mvn spring-boot:run
```

## Personalización

Edita `src/main/resources/application.properties` con los datos de tu base de datos:

```properties
server.port=808X
spring.datasource.url=jdbc:mysql://localhost:3306/smartlogix_nuevo
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
```

## Patrones incluidos en la plantilla

| Patrón | Descripción |
|---|---|
| **Repository** | Acceso a datos desacoplado vía Spring Data JPA |
| **DTO** | Transferencia de datos entre capas |
| **Factory Method** | Creación estandarizada de entidades |

## Equipo

- Genesis Eroj
- Francisco Monsalve

**DSY1106 - Desarrollo Fullstack III**
