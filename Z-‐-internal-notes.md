These are internal notes that it makes sense to keep, but not necessarily to bother a centre recommendations curator with.
They have been removed from the wiki document at https://github.com/clarin-eric/standards/wiki/BaseX-installation

Before step 6 ("Run `basexhttp`")

6. To enable Rest service without authentication, modify the REST servlet by adding the `<init-param>` element as follows.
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

After step 6:
8. Create a new "rest-user" in the database
  * Open `http://localhost:[port]/dba`. That should take you to:

<p align="left">
<img width="429" height="150" alt="image" src="https://github.com/user-attachments/assets/58790cb0-854d-49d3-b98e-0723159cd5c1" />
</p>

The default credentials for a fresh install are 'admin', with the temporary password getting generated upon the first run, or after you delete the `users.xml` file from `{BaseXdir}/data/`. In the log, `{BaseXdir}/data/.logs`, you should see a line mentioning the temporary passwd:

```
17:11:28.616	SERVER	admin	OK	Server was started (port: 1984).		
17:11:28.665	SERVER	admin	INFO	Initial admin password (change after first login): f000ea4b-02a0-40dc-abd4-b4bdff0af402		
17:11:28.689	SERVER	admin	OK	HTTP Server was started (port: 8040).
```

Your target is the INFO line. Copy the string and paste it where it belongs. You can then change your password from within the DBA, by opening the 'Users' tab and clicking on 'admin':
<p align="left">
<img width="429" height="150" alt="image" src="https://github.com/user-attachments/assets/5f146230-a22d-4b57-a453-8a73f398902c" />
</p>

  * Select "Users" from the top menu
  * Click "Create" 
```
    Name : rest-user
    Password: 
    Permission: read
 ```
  * (Keep the password empty)

Expected result:
<p align="left">
<img width="242" height="135" alt="image" src="https://github.com/user-attachments/assets/8738bfd5-b950-47f2-a923-b8c4775979bd" />
</p>
