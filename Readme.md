# 🚀 Modern Maven Project (No Archetype)

This guide shows how to create a **modern Maven project from scratch** — without using archetypes.

---

## 📦 1. Create Project Structure

```bash
mkdir my-app
cd my-app

mkdir -p src/main/java/com/example
mkdir -p src/test/java/com/example
```

## 📦 2. Create pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://www.maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-app</artifactId>
    <version>1.0.0</version>

    <properties>
        <!-- Modern Java -->
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <!-- JUnit 5 -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>

            <!-- Compiler Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
                <configuration>
                    <release>21</release>
                </configuration>
            </plugin>

            <!-- Test Runner -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>

        </plugins>
    </build>

</project>
```

## 🧑‍💻 3. Add Main Class

`src/main/java/com/example/App.java`

```java
package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Hello, modern Maven 🚀");
    }
}
```

## 🧪 4. Add Test (Optional)

`src/test/java/com/example/AppTest.java`

```java
package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Hello, modern Maven 🚀");
    }
}
```

## ⚙️ 5. Build Project

```bash
mvn clean install
```

## 📦 6. Run Application

```bash
java -cp target/classes com.example.HelloWorld
```

## 💡 Modern Maven Best Practices
- Use Java 17 or 21 (LTS)
- Avoid archetypes for new projects
- Define plugin versions explicitly
- Keep pom.xml minimal and clean
- Follow standard directory layout

## Project Structure

```
my-app/
├── pom.xml
└── src/
    ├── main/
    │   └── java/
    │       └── com/example/App.java
    └── test/
        └── java/
            └── com/example/AppTest.java
```

## How to Make the JAR Executable

🔧 Update `pom.xml`. Add this plugin inside `<build><plugins>`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <version>3.3.0</version>
    <configuration>
        <archive>
            <manifest>
                <mainClass>com.example.App</mainClass>
            </manifest>
        </archive>
    </configuration>
</plugin>
```

🚀 Run (Now Works)

```bash
java -jar target/my-app-1.0.0.jar
```