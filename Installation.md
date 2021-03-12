The website is developed upon XML technologies. The data are represented in XML and stored in an XML database engine, namely eXist-db which can be downloaded from the [eXist-db home page](http://exist-db.org/exist/apps/homepage/index.html). As of Spring 2021, the Standards Information System uses eXist-db version 5.x.

Please follow the instructions below.

1. Install eXist-db 5.x according to the [instructions in the eXist documentation](http://exist-db.org/exist/apps/doc/basic-installation).

2. When asked, set ports to **8889** (default) and **8444** (SSL). See the bottom of the screenshot:
![configuring the ports](https://github.com/clarin-eric/standards/wiki/img/configure_eXist.png)

3. Run the eXist database from the desktop shortcut of your system or without GUI:

    `./{eXist-db-installation-folder}/bin/startup.sh`

(naturally, it may be easier to first switch to the directory `./{eXist-db-installation-folder}/bin/` and then run `./startup.sh`, but we'll keep to the convention above in what follows)

You may be able to see the message "Server has started on ports 8889 8444.", although that is not guaranteed if you start from a desktop shortcut. Note also that, e.g. under Ubuntu, eXist started from the desktop tends towards non-standard visual behaviours (though that doesn't affect its functioning), so in order to push the weirdness out of the way, you are advised to start the database manually, from a terminal (that option will also make troubleshooting easier).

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

**[optional]** You should be able to test whether eXist runs by pointing your browser to `http://localhost:8889/` -- though be warned that, for example, you should rather use Chrome than Chromium (in the latter, you will see the splash screen but then the dashboard is blank, although the database runs fine). Under Chrome, you should see something like the following:
![eXist dashboard](https://github.com/clarin-eric/standards/wiki/img/eXist_dashboard.png)

**[optional]** If you then choose to log in as the admin (with the password you set during the installation process), you are going to see something like:
![eXist dashboard, admin view](https://github.com/clarin-eric/standards/wiki/img/eXist_dashboard_admin.png)

From here, you may want to check for potential updates to the installed parts of eXist, but we leave that at your discretion.

4. Activate the [admin client](http://exist-db.org/exist/apps/doc/java-admin-client), either from the eXist-db Dashboard (**TODO**: it's not clear how to do that from the new Dashboard), or by running the following in your terminal:

     `./{eXist-db-installation-folder}/bin/client.sh`

Note that you need to modify the port in the initial client window. The screenshot below also shows that this setting may be saved in the "Favourites" section, to make the future logins faster:
![starting the client](https://github.com/clarin-eric/standards/wiki/img/eXist_client-start.png)

The initial window of the client, after you've logged in, should be as follows:
![client - bare view](https://github.com/clarin-eric/standards/wiki/img/eXist_client-fresh.png)

5. From now on, we will assume that you have either cloned the SIS repository (`git clone https://github.com/clarin-eric/standards.git`) or downloaded the zipped archive from https://github.com/clarin-eric/standards and unpacked it. Please note that you only need the part under the directory called `SIS`.

Create a new collection (this is more or less optional, but it's a nice idea to keep the SIS separated, so that you can easily wipe and restore, etc.), call it e.g. "SIS". You can do that either by clicking a menu icon, or by `Ctrl+N`

![client - create new collection](https://github.com/clarin-eric/standards/wiki/img/eXist_client-add_collection.png)

click on `SIS` and then either do `Ctrl+S` or click the next icon to the right, in order to add files to your new collection. 
At this point, you need to navigate, inside the client, to where you have cloned or unzipped the SIS package from GitHub, and make sure to select the `clarin` directory:

![client - add files](https://github.com/clarin-eric/standards/wiki/img/eXist_client-add_files.png)

You may see some scary messages as the files are being added -- be brave and wait until the process completes. After that, you should see a single directory under `SIS`, called `clarin`. Click on it to enter the SIS source:

![client - inside clarin](https://github.com/clarin-eric/standards/wiki/img/eXist_client-inside_clarin.png)

One further steps that you need to perform is adjusting the permissions of the `controller.xql` -- make sure that the file is executable for 'Other' (note the tick in the 'Execute' column, in the row for "Other"). Remember to "save" the modification!

![client - adjust_permissions](https://github.com/clarin-eric/standards/wiki/img/eXist_client-adjust_permissions.png)

**TODO: BELOW, I need to correct the URLs for the newly added SIS collection!**

6. **URLs**. Depending on when you happen to download the SIS, it might be set up for either running at its official URL or to run on your machine, for testing and tinkering. If the former happens to be the case, you will need to adjust the URLs for the system to show up in your browser. That means commenting out the official URLs and uncommenting the default localhost URLs, and for this purpose, in the admin client or Oxygen XML-Editor, go to <tt>clarin/modules/app.xql</tt> and change the <tt>$app:base</tt> and <tt>$app:securebase</tt> variables to the desired URL.

This is the relevant fragment of `app.xql` set for local use:
```xquery
(: Base URL :)
(:declare variable $app:base as xs:string := "http://standards.clarin.eu/sis/";
declare variable $app:securebase as xs:string := "http://standards.clarin.eu/sis/";
:)

(: Local Base URL :)
declare variable $app:base as xs:string := "http://localhost:8889/exist/SIS/clarin/";
declare variable $app:securebase as xs:string := "http://localhost:8444/exist/SIS/clarin/";
```

The installation is done. You can now go to the website URL in a browser (by default, to <tt>http://localhost:8889/exist/SIS/clarin/</tt> or <tt>https://localhost:8444/exist/SIS/clarin/</tt>). 

To synchronize eXist-db and **oXygen XML Editor**, refer to the [documentation at the oXygen Website](http://oxygenxml.com/xml_editor/eXist_support.html) and/or the [documentation provided by eXist](http://exist-db.org/exist/apps/doc/oxygen).
