# ====================== ETAPA 1: BUILD ======================
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app

# Copiar Maven wrapper y pom.xml
COPY mvnw* pom.xml ./
COPY .mvn .mvn

# Descargar dependencias (se cachea)
RUN ./mvnw dependency:go-offline -B --no-transfer-progress

# Copiar código fuente y compilar
COPY src ./src
RUN ./mvnw clean package -DskipTests -B --no-transfer-progress

# Extraer capas del JAR (mejora el caching)
RUN java -Djarmode=layertools -jar target/*.jar extract

# ====================== ETAPA 2: RUNTIME ======================
FROM eclipse-temurin:21-jre-alpine

RUN addgroup -S spring && adduser -S spring -G spring
USER spring

WORKDIR /app

COPY --from=builder /app/dependencies/ ./
COPY --from=builder /app/spring-boot-loader/ ./
COPY --from=builder /app/snapshot-dependencies/ ./
COPY --from=builder /app/application/ ./

EXPOSE 8080

ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -XX:+UseG1GC"

ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]