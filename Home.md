Welcome to the log4jruntimelogger wiki!

It is plug and play App to use in any web application.

**How to use:**

**In Web.xml:**

<servlet>
        <servlet-name>RunTimeLoggerServlet</servlet-name>
        <servlet-class>com.servlet.RunTimeLoggerServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>RunTimeLoggerServlet</servlet-name>
        <url-pattern>/runtimeLogger/*</url-pattern>
    </servlet-mapping>

**In pom.xml :** 

    <dependency>
        <groupId>log4jruntimelogger</groupId>
        <artifactId>log4jruntimelogger</artifactId>
        <version>1.0.0</version>
    </dependency>


Access the web app like http://localhost:8080/myapp/runtimLogger


![screen](https://github.com/srinidutt/log4jruntimelogger/blob/master/Snip20170313_3.png)