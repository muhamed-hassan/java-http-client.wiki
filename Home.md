![County-Antrim-Ireland](https://github.com/user-attachments/assets/ba153d96-be46-4ffe-84c3-775bc5921aa4)

***

# How to use it:

* Clone the repository

* Run `mvn clean install`

* Add this to your **pom.xml** to be used in your project as a 3rd party library
  - ```
    <dependency>
        <groupId>com.lib.integration</groupId>
        <artifactId>java-http-client</artifactId>
        <version>1.0</version>
    </dependency>
    ```
  - Extend this class [HttpClient](https://github.com/muhamed-hassan/java-http-client/blob/master/src/main/java/com/lib/integration/HttpClient.java)

