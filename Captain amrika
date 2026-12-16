name: Build
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 25
      - run: |
          unzip -o '*.zip' -d work
          P=$(find work -name pom.xml | head -1)
          G=$(find work -name 'build.gradle*' | head -1)
          if [ -n "$P" ]; then
            cd "$(dirname "$P")" && mvn -B package
          elif [ -n "$G" ]; then
            cd "$(dirname "$G")"
            if [ -f gradlew ]; then bash gradlew build; else gradle build; fi
          else
            Y=$(find work -path '*src/main/resources/plugin.yml' | head -1)
            cd "$(dirname "$Y")/../../.."
            cat > pom.xml <<'EOF'
          <project xmlns="http://maven.apache.org/POM/4.0.0">
            <modelVersion>4.0.0</modelVersion>
            <groupId>com.captainhero</groupId>
            <artifactId>CaptainAmericaHero</artifactId>
            <version>1.0.0</version>
            <properties>
              <maven.compiler.release>25</maven.compiler.release>
              <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
            </properties>
            <repositories>
              <repository>
                <id>papermc</id>
                <url>https://repo.papermc.io/repository/maven-public/</url>
              </repository>
            </repositories>
            <dependencies>
              <dependency>
                <groupId>io.papermc.paper</groupId>
                <artifactId>paper-api</artifactId>
                <version>[26.3.build,)</version>
                <scope>provided</scope>
              </dependency>
            </dependencies>
          </project>
          EOF
            mvn -B package
          fi
      - uses: actions/upload-artifact@v4
        with:
          name: plugin-jar
          path: |
            work/**/target/*.jar
            work/**/build/libs/*.jar
