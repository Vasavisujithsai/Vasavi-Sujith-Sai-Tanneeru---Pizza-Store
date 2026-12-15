
# Stage 1: Build application
FROM maven:3.9.9-eclipse-temurin-22 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src
COPY static ./static

RUN mvn clean package -DskipTests

# Stage 2: Run application
FROM eclipse-temurin:22-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar
COPY --from=build /app/static ./static

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]

