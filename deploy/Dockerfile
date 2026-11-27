# 11_01: 내 PC에서 만든 JAR를 Java 17 실행 환경과 묶어 이미지로 만든다
FROM eclipse-temurin:17-jre
RUN useradd --system app
WORKDIR /app
COPY product-review.jar app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
