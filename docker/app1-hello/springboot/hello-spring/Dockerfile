FROM eclipse-temurin:25-jre-alpine
WORKDIR /app
COPY target/hello-0.0.1-SNAPSHOT.jar hello-spring.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "hello-spring.jar"]
