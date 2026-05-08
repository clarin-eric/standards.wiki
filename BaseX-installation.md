> See an error, omission, obsolete information below? Let us know by opening a [new issue report](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=documentation%2C+wiki&title=BaseX%20docs%20(wiki):%20issue%20found) with one click. Thanks! 

Time stamp: 08-05-2026.

# Installation instructions for the BaseX development branch

**Audience**: Those who would like to test their contributions to the CLARIN Standards Information System locally. The BaseX development line is most probably going to become the default for the SIS production instance in the course of 2026.

**Credits** for the documentation and coding effort: Eliza Margaretha Illig

**Basex installation steps**

1. Download the [BaseX zip package](https://basex.org/download/) and the [main branch of the SIS](https://github.com/clarin-eric/standards/tree/main)

2. (optional) change the port for basex in the following file: `{BaseXdir}/webapp/WEB-INF/jetty.xml`. The default port is 8080.

   ```
   <Set name="port">8040</Set>
   ```
(**@piotr**: I have removed the /opt directory and generalize it into {BaseXdir})

3. At the SIS root project directory, make a symlink of `SIS/clarin` in the `{BaseXdir}/webapp`

   ```
   ln -s {SISdir}/SIS/clarin {BaseXdir}/webapp/clarin
   ```

Make a symlink of main **(@margaretha: don't we want to say: of `SIS/clarin`?? @piotr: yes, sorry for my brevity)** in the directory `{BaseXdir}/webapp/clarin` (**or rather: `{BaseXdir}/webapp`, right?** @margaretha ? @piotr: Yes, I have updated the instruction above.)

Do we not want to end up with the following, @margaretha? Or is your structure different at this point? **@piotr**: the structure is similar, except I have a version basex117 under the basex director: `/opt/basex/basex117/webapp/clarin`

<img width="479" height="272" alt="image" src="https://github.com/user-attachments/assets/beed9ebd-aff5-453d-b9ba-9e90f8e2ef1e" />


4. Open the `basexgui` (located in `{BaseXdir}/bin`) and create a new database (CTRL+N) with input path `webapp/clarin/data`

**Is the name of the database relevant**, @margaretha?  (Incidentally: what's below won't work) **@piotr**: the name can be anything. data works for me with location `/opt/basex/basex117/webapp/clarin` Maybe it doesn't work due to permissions problem?

<img width="682" height="537" alt="image" src="https://github.com/user-attachments/assets/03476662-8911-4cc7-a455-9dabed964b3f" />

	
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
