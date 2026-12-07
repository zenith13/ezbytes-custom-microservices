# Stage 1: Build the JAR file using Maven and JDK 25
FROM maven:3-eclipse-temurin-25 AS build
WORKDIR /app

# Copy the pom.xml and source code into the container
COPY pom.xml .
COPY src ./src

# Package the application into a JAR (skipping tests for faster builds)
RUN mvn clean package -DskipTests


# Stage 2: Create the final lightweight runtime image
FROM eclipse-temurin:25-jre

# Information around who maintains the image
LABEL "org.opencontainers.image.authors"="eazybytes.com"

# Copy the generated JAR from the build stage into this image
COPY --from=build /app/target/accounts-0.0.1-SNAPSHOT.jar accounts-0.0.1-SNAPSHOT.jar

# Execute the application
ENTRYPOINT ["java", "-jar", "accounts-0.0.1-SNAPSHOT.jar"]
