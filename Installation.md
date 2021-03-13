The Standards Information System is built upon XML technologies. The data are represented in XML and stored in an XML database engine, namely eXist-db which can be downloaded from the [eXist-db home page](http://exist-db.org/exist/apps/homepage/index.html). As of Spring 2021, the SIS uses eXist-db version 5.x.

Please follow the instructions below in order to get the SIS running on your computer.

1. Install eXist-db 5.x according to the [instructions in the eXist documentation](http://exist-db.org/exist/apps/doc/basic-installation). Note that you will be asked to create an admin password. Do make a note of it.

2. It is a good idea to start eXist for the first time in the GUI mode, because then it is going to detect the first run and ask you additional configuration questions. When that happens, set Jetty ports to **8889** (default) and **8444** (SSL), as shown in the bottom of the screenshot:
![configuring the ports](https://github.com/clarin-eric/standards/wiki/img/configure_eXist.png)

Upon saving, you will be asked about whether it's OK with you that the `data/` directory is not empty. Just hit "OK" to move on and then wait for the splash screen that will update you on what is being installed.

3. In many cases, you will run eXist from a desktop shortcut (or Start menu) of your system. In some cases (e.g. under Ubuntu), it seems less troublesome to run it from the command line. In order to do that, execute:

    `./{eXist-db-installation-folder}/bin/startup.sh`

(naturally, it may be easier to first switch to the directory `./{eXist-db-installation-folder}/bin/` and then run `./startup.sh`, but we'll keep to the convention above in what follows)

Under Linux and when running `startup.sh` in a terminal, you should see a number of reports ending with something like the following:

```
11 Mar 2021 01:15:32,017 [main] INFO  (JettyStart.java [run]:285) - ----------------------------------------------------- 
11 Mar 2021 01:15:32,017 [main] INFO  (JettyStart.java [run]:286) - Server has started, listening on: 
11 Mar 2021 01:15:32,017 [main] INFO  (JettyStart.java [run]:288) - 	http://127.0.1.1:8889/ 
11 Mar 2021 01:15:32,018 [main] INFO  (JettyStart.java [run]:288) - 	https://127.0.1.1:8444/ 
11 Mar 2021 01:15:32,018 [main] INFO  (JettyStart.java [run]:291) - Configured contexts: 
11 Mar 2021 01:15:32,018 [main] INFO  (JettyStart.java [run]:297) - 	/ 
11 Mar 2021 01:15:32,019 [main] INFO  (JettyStart.java [run]:312) - '/iprange' 
11 Mar 2021 01:15:32,020 [main] INFO  (JettyStart.java [run]:297) - 	/exist 
11 Mar 2021 01:15:32,020 [main] INFO  (JettyStart.java [run]:312) - '/exist/iprange' 
11 Mar 2021 01:15:32,021 [main] INFO  (JettyStart.java [run]:318) - ----------------------------------------------------- 
```

From this point on, you can continue either leaning more on your browser (this is going to be indicated with the **[web-based]** tag, or leaning more on your command line.

4. **[web-based]** You should be able to test whether eXist runs by pointing your browser to `http://localhost:8889/` -- though be warned that, for example under Linux, you should rather use Chrome than Chromium (in the latter, you will see the splash screen but then the dashboard is blank, although the database runs fine). Under Chrome, you should see something like the following:
![eXist dashboard](https://github.com/clarin-eric/standards/wiki/img/eXist_dashboard.png)

5. **[web-based]** If you then choose to log in as the user "admin" (with the password you set during the installation process), you are going to see something like:
![eXist dashboard, admin view](https://github.com/clarin-eric/standards/wiki/img/eXist_dashboard_admin.png)

From here, you may want to check for potential updates to the installed parts of eXist, but we leave that at your discretion. Note that the eXist installation documentation suggests that you should see an application called "Collections" in the Dashboard. In version 5.2 that app no longer exists, however, so you need to either use the eXide app from the Dashboard, or abandon the web-based way and use the Java client.

6. **[web-based]**

6. **[alternative]** Activate the [admin client](http://exist-db.org/exist/apps/doc/java-admin-client) by running the following in your terminal:

     `./{eXist-db-installation-folder}/bin/client.sh`

Note that you need to modify the port in the initial client window. The screenshot below also shows that this setting may be saved in the "Favourites" section, to make the future logins faster:

![starting the client](https://github.com/clarin-eric/standards/wiki/img/eXist_client-start.png)

The initial window of the client, after you've logged in, should be as shown below. We will now target the "apps" section, as that is where, by default, eXist expects to see new document collections.

![client - bare view](https://github.com/clarin-eric/standards/wiki/img/eXist_client-fresh.png)

7. From now on, we will assume that you have either cloned the SIS repository (`git clone https://github.com/clarin-eric/standards.git`) or downloaded the zipped archive from https://github.com/clarin-eric/standards and unpacked it. Please note that you only need the part under the directory called `SIS`.

In theory, we are now going to create a new collection under "apps" and call it "clarin", and then populate it with the content of the `SIS/clarin/` directory from the cloned (or unzipped) repository. In practice, this can be done in a single action. Let us then double-click on "apps" and proceed to add files (either by Ctrl+S or by clicking the icon with a little '+' in the bottom right).

At this point, you need to navigate, inside the client, to where you have cloned or unzipped the SIS package from GitHub, and make sure to select the `clarin` directory:

![client - add files](https://github.com/clarin-eric/standards/wiki/img/eXist_client-add_files.png)

You may see some scary messages as the files are being added -- be brave and wait until the process completes. After that, you should see a single directory under `SIS`, called `clarin`. Click on it to enter the SIS source:

![client - inside clarin](https://github.com/clarin-eric/standards/wiki/img/eXist_client-inside_clarin.png)

One further steps that you need to perform is adjusting the permissions of the `controller.xql` -- make sure that the file is executable for 'Other' (note the tick in the 'Execute' column, in the row for "Other"). Remember to "save" the modification!

![client - adjust_permissions](https://github.com/clarin-eric/standards/wiki/img/eXist_client-adjust_permissions.png)

**TODO: BELOW, I need to correct the URLs for the newly added SIS collection!**

8. **URLs**. Depending on when you happen to download the SIS, it might be set up for either running at its official URL or to run on your machine, for testing and tinkering. If the former happens to be the case, you will need to adjust the URLs for the system to show up in your browser. That means commenting out the official URLs and uncommenting the default localhost URLs, and for that purpose, in the admin client or in your XML editor, go to <tt>clarin/modules/app.xql</tt> and change the <tt>$app:base</tt> and <tt>$app:securebase</tt> variables to the desired URL.

This is the relevant fragment of `app.xql` set for local use:
```xquery
(: Base URL :)
(:declare variable $app:base as xs:string := "http://standards.clarin.eu/sis/";
declare variable $app:securebase as xs:string := "http://standards.clarin.eu/sis/";
:)

(: Local Base URL :)
declare variable $app:base as xs:string := "http://localhost:8889/exist/apps/clarin/";
declare variable $app:securebase as xs:string := "https://localhost:8444/exist/apps/clarin/";
```

The installation is done. You can now go to the website URL in a browser (by default, to <tt>http://localhost:8889/exist/apps/clarin/</tt> or <tt>https://localhost:8444/exist/apps/clarin/</tt>). 

To synchronize eXist-db and **oXygen XML Editor**, refer to the [documentation at the oXygen Website](http://oxygenxml.com/xml_editor/eXist_support.html) and/or the [documentation provided by eXist](http://exist-db.org/exist/apps/doc/oxygen).
