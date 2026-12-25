FROM docker.io/library/maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -q -B dependency:go-offline
COPY src/main ./src/main
RUN mvn -q -B package

FROM docker.io/library/eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/sistema-reserv-1.0-SNAPSHOT.jar app.jar
USER 1000
EXPOSE 8080
# O Render informa a porta na variável PORT
CMD ["sh", "-c", "exec java -Dserver.port=${PORT:-8080} -jar app.jar"]
