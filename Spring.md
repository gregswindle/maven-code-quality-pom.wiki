![Spring Boot logo][spring-boot-image]

> [![Note][icon-spring-note]][anchor-top] Spring and Maven tips.


## Table of contents
<!-- toc -->
<!-- tocend -->

## Installing the Spring Boot CLI with OSX Homebrew
> ![Note][icon-spring-note] [View Spring Boot docs :arrow_upper_right:](https://docs.spring.io/spring-boot/docs/1.5.8.RELEASE/reference/htmlsingle/#getting-started-installing-the-cli)

```bash
$ brew update
$ brew tap pivotal/tap
$ brew install springboot
$ spring help
```

## Create a Spring Boot REST application
> ![Requires a Terminal/command-line interface][icon-console-gray] **Open a Terminal/CLI to begin.**

  1. Create a a Maven `pom.xml` file:

  ```bash
  $ atom pom.xml
  ```
  
  <details>
    <summary><img src="./icon-xml-40.png" height="40" width="40" > Toggle sample Maven <tt>pom.xml</tt> view.</summary>
    <pre><code class="xml">
    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>

        <groupId>com.example</groupId>
        <artifactId>myproject</artifactId>
        <version>0.0.1-SNAPSHOT</version>

        <parent>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-parent</artifactId>
            <version>1.5.8.RELEASE</version>
        </parent>

        <!-- Spring dependencies -->

        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-web</artifactId>
            </dependency>
        </dependencies>

        <!--/Spring dependencies -->
    </project>
    </code></pre>
  </details>

  1. Confirm installation:

  ```bash
  $ mvn dependency:tree
  ```


## Run a Spring Boot application
> ![Requires a Terminal/command-line interface][icon-console-gray] **Open a Terminal/CLI to begin.**

  1. From the same directory that hosts your `pom.xml` file, run:

  ```bash
  $ mvn spring-boot:run
  ```

  1. Open a web browser and go to http://localhost:8080.

---

:copyright: 2017, Greg Swindle

[anchor-top]: #
[icon-console]: ./icon-console-40.png
[icon-console-gray]: ./icon-console-gray-40.png
[icon-spring-note]: https://docs.spring.io/spring-boot/docs/1.5.8.RELEASE/reference/htmlsingle/images/note.pngΩµ
[icon-xml]: ./icon-xml-40.png
[spring-boot-image]: ./icon-spring-boot-100.png
