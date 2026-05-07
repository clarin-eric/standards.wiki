> See an error, omission, obsolete information below? Let us know by opening a [new issue report](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=documentation%2C+wiki&title=BaseX%20docs%20(wiki):%20issue%20found) with one click. Thanks! 

Time stamp: 07-05-2026.

# Installation instructions for the BaseX development branch

**Audience**: For now, the status of this document is: only for the curious. We are going to retire the eXist line in 2026 at the latest, though.

**Credits** for the documentation and coding effort: Eliza Margaretha

Basex installation steps

1. Download basex zip and the main branch of the SIS

2. (optional) change the port for basex in the following file: (**assumption**: you've extracted the zip into your `/opt` directory and added a subdirectory for the version)

> 	/opt/basex/basex117/webapp/WEB-INF/jetty.xml
> 	Default port: 8080

3. Make a symlink of main to the basex directory `webapp/clarin`

4. Open the basexgui and create a new database with input path `webapp/clarin/data`
	
5. Open the web.xml at `webapp/WEB-INF/web.xml` and add the following servlet mapping under the default servlet.
```xml
    <servlet-mapping>
      <servlet-name>default</servlet-name>
      <url-pattern>/clarin/resources/*</url-pattern>
    </servlet-mapping>
```
This way, the relevant fragment becomes:
<br clear="right" />
<img width="432" height="278" alt="image" src="https://github.com/user-attachments/assets/de42ee53-3cf0-4261-8e5a-019656071d3f" />


5a. To enable Rest service without authentication, modify the REST servlet by adding the `<init-param>` element as follows.
```xml
  <servlet>
    <servlet-name>REST</servlet-name>
    <servlet-class>org.basex.http.rest.RESTServlet</servlet-class>
    <init-param>
    	<param-name>org.basex.user</param-name>
    	<param-value>rest-user</param-value>
    </init-param>
  </servlet>
```
5b. Create a new "rest-user" in the database

  * Open `http://localhost:[port]/dba`
  * Select "Users" from the top menu
  * Click "Create" 
  * Keep the password empty
```
    Name : rest-user
    Password: 
    Permission: read
 ```
6. Run basexhttp

7. Open `http://localhost:[port]/clarin/index.xq`
