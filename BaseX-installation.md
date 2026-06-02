> See an error, omission, obsolete information below? Let us know by opening a [new issue report](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=documentation%2C+wiki&title=BaseX%20docs%20(wiki):%20issue%20found) with one click. Thanks! 

Time stamp: 01-06-2026.

# Installation instructions for the BaseX development branch

**Audience**: Those who would like to test their contributions to the CLARIN Standards Information System locally. The BaseX development line is most probably going to become the default for the SIS production instance in the course of 2026.

**Credits** 
* Initial documentation and coding effort: Eliza Margaretha Illig;
* Verbosity and superfluous screenshots: Piotr Bański.

**Basex installation steps**

1. Download the [BaseX zip package](https://basex.org/download/) and the [main branch of the SIS](https://github.com/clarin-eric/standards/tree/main)
    * (indeed, any branch will do, and you will probably just clone the entire repository -- we mention `main` explicitly, because the current `main`, `formats` and `dev` are BaseX branches, while e.g. the `master` is an eXist branch)

In what follows, we use the variable `{BaseXdir}` for wherever you unzip the installation package. It can be under your home directory or e.g. in `/opt/basex` (or, more flexibly, e.g. `/opt/basex/basex123` to keep track of Bx versions -- the stable version that is current as of May 2026 happens to be version 12.3). Note that for installation under `/opt`, you may want to do `chown -R yourUname:yourUname basex/` (where 'yourUname' stands for your username). 

So, just to be on the safe side: assuming that your username is 'piotr' and that version 12.3 is the newest stable one, you could do:

```bash
cd /opt
sudo mkdir basex
sudo chown piotr:piotr basex/
cd basex
wget https://files.basex.org/releases/12.3/BaseX123.zip
unzip BaseX123.zip
mv basex basex123
```

The result is that your local BaseX installation sits in the directory `/opt/basex/basex123/` and you will be directing your attention to its `webapp/` subdirectory. (Note that screenshots were made in an installation without the intermediate 'basex123' dir.)


2. (optional) change the port for BaseX in the following file: `{BaseXdir}/webapp/WEB-INF/jetty.xml`. The default port is 8080.

   ```xml
   <Set name="port">8040</Set>
   ```

3. At the SIS root project directory, make a symlink of `SIS/clarin` in the `{BaseXdir}/webapp`

   ```bash
   ln -s {SISdir}/SIS/clarin {BaseXdir}/webapp/clarin
   ```

or, with some obvious assumptions:
   ```bash
   cd basex123/webapp/
   ln -s /home/piotr/projects/standards/SIS/clarin
   ```

You should end up with something like the following:
<p align="center">
<img width="479" height="272" alt="image" src="https://github.com/user-attachments/assets/beed9ebd-aff5-453d-b9ba-9e90f8e2ef1e" />
<p/>


4. Run the `basexgui` (located in `{BaseXdir}/bin`) and create a new database (CTRL+N) with input path `webapp/clarin/data`

You should end up with something like the following:

<p align="center">
<img width="482" height="286" alt="image" src="https://github.com/user-attachments/assets/d6579ee6-daa0-41f3-90d6-6f59c8393654" />
</p>

(Except it is possible that the file `commit-id.xml` is not going to be there -- do not worry if it's missing.)

And, afterwards:
<p align="center">
<img width="342" height="257" alt="image" src="https://github.com/user-attachments/assets/cddaaab3-46e0-4f6d-9c58-8d1216be0536" />
</p>

(You can kill the poor GUI afterwards. Just remember to update the database if you change something under `clarin/data`, as you probably are going to.)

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

7. Run `basexhttp` (located in `{BaseXdir}/bin`)

You should see something like:
```
/opt/basex/bin$ ./basexhttp
BaseX 12.3 [HTTP Server]
[main] INFO org.eclipse.jetty.server.Server - jetty-12.1.8; built: 2026-04-01T01:09:18.991Z; git: c9cdc9aaa434a3665b8a53b4d1cc3684992da649; jvm 21.0.10+7-Ubuntu-124.04
[main] INFO org.eclipse.jetty.ee9.webapp.StandardDescriptorProcessor - NO JSP Support for /, did not find org.eclipse.jetty.ee9.jsp.JettyJspServlet
[main] INFO org.eclipse.jetty.session.DefaultSessionIdManager - Session workerName=node0
Server was started (port: 1984).
[main] INFO org.eclipse.jetty.server.handler.ContextHandler - Started oeje9n.ContextHandler$CoreContextHandler@5c18016b{BaseX: The XML Database and XQuery Processor,/,b=file:///opt/basex/webapp/,a=AVAILABLE,h=oeje9n.ContextHandler$CoreContextHandler$CoreToNestedHandler@33aeca0b{STARTED}}
[main] INFO org.eclipse.jetty.server.AbstractConnector - Started oejs.ServerConnector@5bd82fed{HTTP/1.1, (http/1.1)}{0.0.0.0:8040}
[main] INFO org.eclipse.jetty.server.Server - Started oejs.Server@476b0ae6{STARTING}[12.1.8,sto=0] @442ms
HTTP STOP Server was started (port: 8081).
HTTP Server was started (port: 8040).
```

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

7. Open `http://localhost:[port]/clarin/` and you should see the home screen of the SIS. It may look a bit bad, but once you click on any of the links, the CSS kicks in and all is good.

(We're working on smoothing this experience out, for more see issue [#486](https://github.com/clarin-eric/standards/issues/486))
