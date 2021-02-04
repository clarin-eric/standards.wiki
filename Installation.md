The website is developed upon XML technologies. The data are represented in XML and stored in an XML database engine, namely eXist-db which can be downloaded from the [eXist-db home page](http://exist-db.org/exist/apps/homepage/index.html). The current website uses eXist-db version 5.x.

Please follow the instructions below.

1. Install eXist-db 5.x according to the [instructions in the eXist documentation](http://exist-db.org/exist/apps/doc/basic-installation).

2. When asked, set ports 8889 (default) and 8444 (SSL). **TODO**: provide a screenshot

3. Run the eXist database from the desktop shortcut of your system or without GUI:

    ./{eXist-db-installation-folder}/bin/startup.sh

(You may be able to see the message "Server has started on ports 8889 8444.")

4. Activate the admin client from the eXist-db Dashboard (**TODO**: it's not clear how to do that from the new Dashboard) or run

     ./{eXist-db-installation-folder}/bin/client.sh

5. Login into the eXist-db admin client and restore the dump file, either from the compressed archive, or by accessing the file <tt>\_\_contents\_\_.xml</tt> located in <tt>db/apps/clarin/modules/</tt>, if you use a working copy of the GitHub repository directly.

6. URLs. In order to streamline the update process, the source is designed to run from the official URL. Since you will most probably be running it at your own computer, you need to modify the URLs. In most cases, this is going to involve commenting out the official URLs and uncommenting the default localhost URLs, and for this purpose, in the admin client or Oxygen XML-Editor, go to <tt>/apps/clarin/modules/app.xql</tt> and change the <tt>$app:base</tt> and <tt>$app:securebase</tt> variables to the desired URL.

The installation is done. You can now go to the website URL on a browser (by default, to <tt>http://localhost:8889/exist/apps/clarin/</tt> or <tt>https://localhost:8444/exist/apps/clarin/</tt>). To synchronize eXist-db and Oxygen XML Editor, refer to the [documentation in the Oxygen Website](http://oxygenxml.com/xml_editor/eXist_support.html).
