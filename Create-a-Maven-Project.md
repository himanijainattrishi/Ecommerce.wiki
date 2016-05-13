How to create Maven Project.

# •	File->new->Maven project.(maven project is not display. Unzip maven folder and then select maven folder)
•	Select workspace you want to be store your project
•	Select Archetype: In catalog (maven catalog)filter : type: maven-archetype-webapp(it will take some type for retrieving archetype)
•	Enter groupid(com.project name), enter artifcate id(project name)
•	Click ok

After that your project will display an error in index.jsp. because your servlet dependencies is not there. Add servlet dependencies in pom.xml file 

Groupid: javax.servlet
Artefact-id: javax.servlet-api
Version: 3.0.1

Right click on your project click property (java build path-> check JRE system and Maven dependencies. Then update maven project clean . build project and start your project.



