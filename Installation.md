The website is developed upon XML technologies. The data are represented in XML and stored in an XML database engine, namely eXist-db which can be downloaded from the [eXist-db home page](http://exist-db.org/exist/apps/homepage/index.html). As of Spring 2021, the Standards Information System uses eXist-db version 5.x.

Please follow the instructions below.

1. Install eXist-db 5.x according to the [instructions in the eXist documentation](http://exist-db.org/exist/apps/doc/basic-installation).

2. When asked, set ports 8889 (default) and 8444 (SSL). See the bottom of the screenshot:


3. Run the eXist database from the desktop shortcut of your system or without GUI:

    `./{eXist-db-installation-folder}/bin/startup.sh`

You may be able to see the message "Server has started on ports 8889 8444.", although that is not guaranteed if you start from a desktop shortcut.

Under Linux and when running `startup.sh` in a terminal, you should see something like the following:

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

4. Activate the [admin client](http://exist-db.org/exist/apps/doc/java-admin-client) from the eXist-db Dashboard (**TODO**: it's not clear how to do that from the new Dashboard) or run

     `./{eXist-db-installation-folder}/bin/client.sh`

5. From now on, we will assume that you have either cloned the SIS repository (`git clone https://github.com/clarin-eric/standards.git`) or downloaded the zipped archive from https://github.com/clarin-eric/standards and unpacked it. Please note that you only need the part under the directory called `SIS`.

Login into the eXist-db admin client and add the resource under the directory `clarin/`:


6. URLs. In order to streamline the update process, the source is designed to run from the official URL. Since you will most probably be running it at your own computer, you need to modify the URLs. In most cases, this is going to involve commenting out the official URLs and uncommenting the default localhost URLs, and for this purpose, in the admin client or Oxygen XML-Editor, go to <tt>/apps/clarin/modules/app.xql</tt> and change the <tt>$app:base</tt> and <tt>$app:securebase</tt> variables to the desired URL.

This is the relevant fragment of `app.xql` set for local use:
```xquery
(: Base URL :)
(:declare variable $app:base as xs:string := "http://standards.clarin.eu/sis/";
declare variable $app:securebase as xs:string := "http://standards.clarin.eu/sis/";
:)

(: Local Base URL :)
declare variable $app:base as xs:string := "http://localhost:8889/exist/apps/clarin/";
declare variable $app:securebase as xs:string := "http://localhost:8889/exist/apps/clarin/";
```

The installation is done. You can now go to the website URL on a browser (by default, to <tt>http://localhost:8889/exist/apps/clarin/</tt> or <tt>https://localhost:8444/exist/apps/clarin/</tt>). To synchronize eXist-db and Oxygen XML Editor, refer to the [documentation in the Oxygen Website](http://oxygenxml.com/xml_editor/eXist_support.html) and/or the [documentation provided by eXist](http://exist-db.org/exist/apps/doc/oxygen).
