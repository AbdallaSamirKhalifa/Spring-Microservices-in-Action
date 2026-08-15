# Stage 1
FROM eclipse-temurin:11-jdk-alpine AS build

LABEL authors="Abdalla Khalifa <abdallasamirkhalifa@gmail.com>"

ARG JAR_FILE

COPY ${JAR_FILE} app.jar

RUN mkdir -p target/dependency && (cd target/dependency; jar -xf /app.jar)

# Stage 2
FROM eclipse-temurin:11-jre-alpine

VOLUME /tmp

ARG DEPENDENCY=/target/dependency
# Cpying application libraries and dependencies
COPY --from=build ${DEPENDENCY}/BOOT-INF/lib /app/lib
# Cpying my compiled code
COPY --from=build ${DEPENDENCY}/BOOT-INF/classes /app
# Copying application meta data
COPY --from=build ${DEPENDENCY}/META-INF /app/META-INF

ENTRYPOINT ["java", "-cp", "app:app/lib/*", "com.optimagrowth.license.LicenseServiceApplication"]
