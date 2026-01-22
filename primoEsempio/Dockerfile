FROM eclipse-temurin:21-jdk-alpine
ARG NOME_FILE=miojar.jar
COPY ${NOME_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]