# Welcome to the MyCars wiki!

## Running application

1. Clone project to Your IDE
2. Start Your MySQL server ( I am using XAMPP )  and there create a new database
3. In **application.properties** type in Your datasource url,username and password if You set one   

`spring.datasource.username=root`   
`spring.datasource.url=jdbc:mysql://localhost:3306/mycars?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC`  

4. If it's the first time You run application, set **spring.jpa.hibernate.ddl-auto** to *create* value
5. In **RunAtStart** class there is some sample data providen, so You can see how application works.  
6. If You don't want Your database to be dropped each time ( which You propably wouldn't ) , then change a value of 
**spring.jpa.hibernate.ddl-auto** to *update* . Also,what might be needed, remove **@PostConstruct** annotation from method `initialize()` in **RunAtStart** class

*Voila !*   
Application should start withour error, and if You go to *localhost:8080/home* in You browser,You should be redirected to login page

