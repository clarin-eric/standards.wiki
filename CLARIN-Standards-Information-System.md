**Clarin Standard Guidance Documentation**

*Eliza Margaretha and Antonina Werthmann*

May 2014

Latest update: September 2016

<span id="_Toc387158089" class="anchor"></span>**Table of Content**

1\. Introduction 3

2\. Installation 3

3\. System 4

3.1 Architecture 4

3.2 Users and Features 4

4\. Database *Clarin* 5

4.1 Data 5

4.1.1 Doc 5

4.1.2 Review 5

4.1.3 Specifications 6

4.1.4 Standard Body XML Data 6

4.1.5 Topic XML Data 6

4.1.6 User XML Data 6

4.2 Edit 6

4.3 Model 7

4.4 Modules 7

4.5 Resources 7

4.5.1 CSS 7

4.5.2 Images 7

4.5.3 Libraries 7

4.5.4 Scripts 7

4.6 Schemas 7

4.6.1 XML XSD Data 7

4.6.2 Catalog XSD Data 8

4.6.3 Spec XSD Data 8

4.6.3.1 Schema for the Specifications 8

Spec 8

TitleStmt, Title, Abbr, RespStmt 8

Scope 9

Keyword 9

Info, BiblStruct 9

Features 9

Address 10

Relation 10

Part 10

Version 10

Asset 10

4.6.3.2 Schema for Standard Body 10

Sbs 10

Sb 10

4.6.3.3 Schema for Topic 11

4.7 Search 11

4.8 User 11

4.9 Views 11

4.10 Controller 11

4.11 Index 11

5\. Web Login 12

6\. Further Work 12

<span id="_Toc387736285" class="anchor"><span id="_Toc387158090"
class="anchor"></span></span>

# Introduction

Clarin Standard Guidance[^1^](#fn1){#fnref1 .footnoteRef} is a website
providing general information about standards used particularly in the
areas of linguistics and computer linguistics. Since a lot of standards
have been developed for various purposes by many different parties, such
a portal is useful to give users guidance in choosing a standard
suitable for their needs and to compare standards of similar purposes or
topics.

The website has been developed in the Institut für Deutsche Sprache
(IDS) within the CLARIN project since 2011. For more information about
CLARIN and this website, please contact Andreas Witt (

&lt;em&gt;witt@ids-mannheim.de&lt;/em&gt; (witt at ids-mannheim dot de)

). For more information regarding the content of the website, please
contact Antonina Werthmann (

&lt;em&gt;werthmann@ids-mannheim.de&lt;/em&gt; (werthmann at
ids-mannheim dot de)

).

This document summarizes information about the system running the
website and its content. It describes the installation steps, the system
architecture and features, the definition of the schema used and the
data contained in the system. In this documentation, the term “standard”
and “specification” are used interchangeably.

# <span id="_Toc387736286" class="anchor"><span id="_Toc387158091" class="anchor"><span id="_Toc462819329" class="anchor"></span></span></span>Installation

The website is developed based-on XML-technologies. The data are
represented in XML and stored in an XML database engine, namely eXist-db
which can be downloaded from the eXist-db home page[^2^](#fn2){#fnref2
.footnoteRef}. The current website uses eXist-db version 2.0. To install
the system, you need a dump file which can be requested from Antonina
Werthmann (

&lt;em&gt;werthmann@ids-mannheim.de&lt;/em&gt; (werthmann at
ids-mannheim dot de)

).

Please follow the instructions below.

1.  Install eXist-db 2.0 according to the instructions in the eXist
    documentation.[^3^](#fn3){#fnref3 .footnoteRef}

2.  Configure the Jetty port in the

{eXist-db-installation-folder}/tools/jetty/etc/jetty.xml

in the *Set connectors* section (currently the website uses the port
8889 and 8444 for SSL).

1.  Run the eXist database

./{eXist-db-installation-folder}/bin/startup.sh

1.  Activate the admin client from the eXist-db Dashboard or run

./{eXist-db-installation-folder}/bin/client.sh

1.  Login into the eXist-db admin client and restore the dump file.

2.  In the admin client or Oxygen XML-Editor, go to
    /apps/clarin/modules/app.xql and change the \$app:base and
    \$app-securebase variable to the actual website URL.

The installation is done. You can now go to the website URL on a
browser. To synchronize eXist-db and Oxygen XML Editor, refer to the
documentation in the Oxygen Website[^4^](#fn4){#fnref4 .footnoteRef}.

<span id="_Toc387736287" class="anchor"><span id="_Toc387158092"
class="anchor"></span></span>

# System

The system is mainly written in XQuery. The architecture of the system
is described in Section 3.1. The system provides features for different
kinds of users, which are explained in Section 3.2.

## <span id="_Toc387736288" class="anchor"><span id="_Ref387650110" class="anchor"><span id="_Ref387650077" class="anchor"><span id="_Toc387158093" class="anchor"><span id="_Toc462819331" class="anchor"></span></span></span></span></span>Architecture

A simple XQuery code may contain all the functions for accessing and
processing the XML data, as well as the user interface. However, a
separation between the functions and the user interface is useful to
have more structured codes, so that the user interface and the
application layer become independent to each other. Hence, the changes
in the application layer would not affect the user interface.

XQuery is a functional programming language by which we can define
functions belonging to an XQuery module. For the separation between the
user interface and the application layer, the functions in the
application layer can be defined to only manage and generate contents
for the user interface, and not to deal with the interface design. On
the other hand, the user interface is to contain an abstraction of what
should be in the web page, which practically calls the application layer
functions.

The system is designed in an MVC (Model-View-Controller) -like
architecture. The MVC components have different file extensions
representing their functions xqm (Model), xq (View), and xql
(Controller).

Since the data is written in XML, it has been modeled as a tree
structure which can be well navigated by using XPATH. Thus, the Model
component is not responsible to model the data, but only to perform
direct interactions with the XML data comparable to database queries,
such as selecting, storing and updating nodes. It also defines the paths
to the data.

The View component is basically the user interface layer. It describes
how the user interface should look like and what they should contain.

The Controller component deals with the nodes selected from the XML
files by the Model component, navigates through them, and selects some
more detailed information from them. The Controller is also a mediator
performing all the operations between the Model and the View. It manages
and generates contents for the View.

## <span id="_Toc387736289" class="anchor"><span id="_Ref387650175" class="anchor"><span id="_Ref387650163" class="anchor"><span id="_Toc387158094" class="anchor"><span id="_Toc462819332" class="anchor"></span></span></span></span></span>Users and Features

Users of the website are categorized into three categories based on
their roles: *guest*, *registered user* and *web-admin*. Guests can do
basics operations on the website such as browsing the standard
descriptions or searching for some standards by topics, standard body
and soon. Registered users and web-admins have the privilege to submit a
standard description, which is then generated into an XML file. The
standard description submitted by a registered user is stored in the
doc­/

folder (see Section 5) and to be reviewed by a web-admin. The standard
description submitted by a web-admin submit, however, is directly stored
in specifications/ folder. Since the generated XML file does not go
through a validation process against its schema (see Section 17.1.1.1),
the web-admin should check it personally. Additionally, web-admins can
edit the standard descriptions.

The following functions have been implemented in the system:

1.  User registration           

2.  Login

3.  Browsing (standards, standard bodies, standard topics)

4.  Searching for standards

5.  Submitting standard (including parts and versions)

6.  Editing standard description (including the standard parts
    and versions)

Additional features are:

-   Tag-clouds of standards on the homepage,

-   Tag-clouds of relevant keywords on the standard pages

-   Standard relation graphs at standard pages and the standard
    list page.

-   Standard body relation graphs

The standards are grouped by two categories: topics and standard bodies.
 Topics are various areas/fields in which the standards are used.
Standard bodies are organizations that have developed or maintain the
standards.

# <span id="_Toc387736290" class="anchor"><span id="_Toc387158095" class="anchor"><span id="_Toc462819333" class="anchor"></span></span></span>Database *Clarin*

The system database contains all the codes running the system, the XML
data collection, and the XML schemas structuring the XML data. The
database is run by eXist-db. Figure 4 shows the directory tree of the
database opened in Oxygen XML editor. The root directory is
/db/apps/clarin. 

## Data

The /data folder contains the collection of documents describing the
standards, standard bodies, topics, user information and other documents
referred in the website contents, such as examples of standard
applications. The standards, standard bodies, topics and user
information are written in XML. The schemas for the XML data are
described in Section 14.1.

### <span id="_Ref388357475" class="anchor"><span id="_Toc387736292" class="anchor"><span id="_Toc387158097" class="anchor"><span id="_Toc462819335" class="anchor"></span></span></span></span>Doc {#doc .Formatvorlage5}

The doc/ folder consists of any kinds of documents adding extra
information to the standard descriptions. For instance, it contains
examples of standard applications, such as annotation in MAF; or the
journal articles, conference papers, reviews about the standards. All
the documents in this folder must be legally available to be publicly
shared. Thus, it is important to check the licence or copyright of the
documents beforehand.

### <span id="_Toc387736293" class="anchor"><span id="_Toc387158098" class="anchor"><span id="_Toc462819336" class="anchor"></span></span></span>Review {#review .Formatvorlage5}

The review/ folder contains the standard descriptions submitted by
users. These documents are to be reviewed by an administrator. The
administrator should verify the document content before it can be moved
to the specifications/ folder.

![](media/image1.png){width="222" height="434"}

Figure 1: Database Structure

### <span id="_Toc387736291" class="anchor"><span id="_Toc387158096" class="anchor"><span id="_Toc387736294" class="anchor"><span id="_Toc387158099" class="anchor"><span id="_Toc462819337" class="anchor"></span></span></span></span></span>Specifications {#specifications .Formatvorlage5}

The specifications/ folder contains various standard descriptions
written in XML. The schema for the XML is described in detail in Section
17.1.1.1.

### <span id="_Toc387736295" class="anchor"><span id="_Toc387158100" class="anchor"><span id="_Toc462819338" class="anchor"></span></span></span>Standard Body XML Data {#standard-body-xml-data .Formatvorlage5}

The standards body XML data provides information about each organization
or group of experts that develop the standards listed in the
specifications/ folder. The description of standard bodies in sbs.xml is
defined according to the XML Schema Definition in Section 17.1.1.2.

### <span id="_Toc387736296" class="anchor"><span id="_Ref387652078" class="anchor"><span id="_Toc387158101" class="anchor"><span id="_Toc462819339" class="anchor"></span></span></span></span>Topic XML Data {#topic-xml-data .Formatvorlage5}

Topic describes the conceptual subject or area of interest, in which a
standard was/is developed, or in which areas its development and use are
particularly important. Like keywords, topics help to find similar
standards or standards in the same area.

The topics are listed in topics.xml according to the schema described in
Section 17.1.1.3.  

### <span id="_Toc387736297" class="anchor"><span id="_Toc387158102" class="anchor"><span id="_Ref462818887" class="anchor"><span id="_Toc462819340" class="anchor"></span></span></span></span>User XML Data {#user-xml-data .Formatvorlage5}

The users.xml contains information about registered users.

## <span id="_Toc387736298" class="anchor"><span id="_Toc387158103" class="anchor"><span id="_Toc462819341" class="anchor"></span></span></span>Edit

The edit/ folder contains XQuery controller codes for editing standard
descriptions. The editing is done via AJAX. The JavaScript on the client
side handles the editing request and response. The controller receives
the editing request from JavaScript, and sends the results back to the
JavaScript. The JavaScript will then update the web page according to
the results.

## <span id="_Toc387736299" class="anchor"><span id="_Toc387158104" class="anchor"><span id="_Toc462819342" class="anchor"></span></span></span>Model

The model/ folder contains the XQuery model codes facilitating direct
interactions (e.g. select, insert, update) with the XML data.

## <span id="_Toc387736300" class="anchor"><span id="_Toc387158105" class="anchor"><span id="_Toc462819343" class="anchor"></span></span></span>Modules

The modules/ folder contains XQuery controller codes for manipulating
XML data and generating contents of the web pages.

## <span id="_Toc387736301" class="anchor"><span id="_Toc387158106" class="anchor"><span id="_Toc462819344" class="anchor"></span></span></span>Resources

The resources/ folder contains the additional files the system needs,
such as images, CSS Stylesheets, Javascript codes and XQuery libraries.

### <span id="_Toc387736302" class="anchor"><span id="_Toc387158107" class="anchor"><span id="_Toc462819345" class="anchor"></span></span></span>CSS {#css .Formatvorlage5}

The css/ folder contains Cascading Style Sheets for designing the
web-pages and the tag-clouds.

### <span id="_Toc387736303" class="anchor"><span id="_Toc387158108" class="anchor"><span id="_Toc462819346" class="anchor"></span></span></span>Images {#images .Formatvorlage5}

The images/ folder contains all the image files used in the system.

### <span id="_Toc387736304" class="anchor"><span id="_Toc387158109" class="anchor"><span id="_Toc462819347" class="anchor"></span></span></span>Libraries {#libraries .Formatvorlage5}

The lib/ folder contains the libraries used by the XQuery codes.

### <span id="_Toc387736305" class="anchor"><span id="_Toc387158110" class="anchor"><span id="_Toc462819348" class="anchor"></span></span></span>Scripts  {#scripts .Formatvorlage5}

The scripts/ folder contains Javascripts for the tag-clouds, the graph
visualizations and some general functions used in editing standard
descriptions. The tag clouds use the tagcanvas
library[^5^](#fn5){#fnref5 .footnoteRef}, and the graph visualizations
use the D3[^6^](#fn6){#fnref6 .footnoteRef} library. Besides,
Tinymce[^7^](#fn7){#fnref7 .footnoteRef} is used as the XML editor for
writing the description element of the standards, and Dijit
ComboBox[^8^](#fn8){#fnref8 .footnoteRef} for choosing an existing
standard body or adding a new organization for the responsible statement
element of a standard.

## <span id="_Toc387736306" class="anchor"><span id="_Ref387678741" class="anchor"><span id="_Toc387158111" class="anchor"></span></span></span> Schemas

The schemas/ folder contains all the XML schemas structuring the XML
data collection. There are three schemas used in the system.

### <span id="_Toc387736307" class="anchor"><span id="_Ref387650248" class="anchor"><span id="_Toc387158112" class="anchor"><span id="_Toc462819350" class="anchor"></span></span></span></span>XML XSD Data {#xml-xsd-data .Formatvorlage5}

For more information about the XML XSD Data, please visit the web site
of W3C guidelines.[^9^](#fn9){#fnref9 .footnoteRef}

### <span id="_Toc387736308" class="anchor"><span id="_Toc387158113" class="anchor"><span id="_Toc462819351" class="anchor"></span></span></span>Catalog XSD Data {#catalog-xsd-data .Formatvorlage5}

For more information about the Catalog XSD Data, please visit the web
site of the OASIS guidelines.[^10^](#fn10){#fnref10 .footnoteRef}

### <span id="_Toc387736309" class="anchor"><span id="_Ref387651531" class="anchor"><span id="_Toc387158114" class="anchor"><span id="_Toc462819352" class="anchor"></span></span></span></span>Spec XSD Data {#spec-xsd-data .Formatvorlage5}

The specification schema (spec.xsd) defines the general structure and
the elements of the standard XML files, the list of standard topics
(topic.xml), and the list of standard bodies (sbs.xml).

#### <span id="_Toc387736310" class="anchor"><span id="_Ref387651013" class="anchor"><span id="_Ref387651001" class="anchor"><span id="_Toc462819353" class="anchor"></span></span></span></span>Schema for the Specifications {#schema-for-the-specifications .Formatvorlage6}

The purpose of this part of XML Schema is to define all the standard XML
files in the specifications/ folder. The root node of a standard XML
file is &lt;spec&gt;.

##### <span id="_Toc387736311" class="anchor"><span id="_Ref387650467" class="anchor"><span id="_Ref387650430" class="anchor"><span id="_Ref387650415" class="anchor"><span id="_Ref387650405" class="anchor"><span id="_Toc462819354" class="anchor"></span></span></span></span></span></span>Spec

A standard XML file has the root node &lt;spec&gt; and it has four
attributes: @id, @display, @topic and @standardSettingBody. The @id
defines the identifier of the standard file and must starts with “Spec”.
The @topic designates the topic ids of the standard topics. Multiple
topic ids are separated with a space. The @standardSettingBody
designates the current standard body managing the standard.

The &lt;spec&gt; must contains a &lt;titleStmt&gt;, a &lt;scope&gt;, at
least one &lt;info&gt; and at least one &lt;part&gt; or &lt;version&gt;.
Optionally, it can also contain the following elements: &lt;keyword&gt;,
&lt;features&gt;, &lt;address&gt;, &lt;relation&gt; and &lt;asset&gt;.
The elements in &lt;spec&gt; must follow a certain order, namely
&lt;titleStmt&gt;, &lt;scope&gt;, &lt;keyword&gt;, &lt;info&gt;,
&lt;features&gt;, &lt;address&gt;, &lt;relation&gt;, &lt;part&gt;,
&lt;version&gt;, &lt;asset&gt;.

##### <span id="_Toc387736312" class="anchor"><span id="_Toc462819355" class="anchor"></span></span>TitleStmt, Title, Abbr, RespStmt    

The element &lt;titleStmt&gt; stands for title statement. The node
&lt;titleStmt&gt; contains information about the title &lt;title&gt;,
abbreviation &lt;abbr&gt;, and responsible statement &lt;respStmt&gt;.
The title and abbreviation are obligatory, whereas the responsible
statement is optional. The &lt;title&gt; node is obligatory in the
&lt;spec&gt; and &lt;part&gt;, but optional in &lt;version&gt;, because
a standard version does not always have a title.

The node &lt;titleStmt&gt; also appears in the &lt;sbs&gt; (see Section
17.1.1.2) and &lt;topic&gt; (see Section 17.1.1.3).

For the tag clouds and relation graphs, abbreviations of standards and
versions are necessary. Therefore the &lt;abbr&gt; is obligatory in
&lt;spec&gt; and &lt;version&gt; (but not in &lt;part&gt;). However, the
abbreviation of a standard and a version is not always available. In
this case, an abbreviation must be created for the use in the website
and must be marked with the attribute value of @internal set to “yes”.
The creation of a version abbreviation should be in the format
\[part-abbr or standard-abbr\]-\[version-year\].

A &lt;titleStmt&gt; can have more than one &lt;respStmt&gt;, therefore
each &lt;respStmt&gt; must have an @id attribute. The @id is needed, for
instance to select which &lt;respStmt&gt; to update or remove. A
&lt;respStmt&gt; contains a &lt;resp&gt; and at least one &lt;name&gt;.
The &lt;resp&gt; designates the types of responsibility whose value is
restricted to editor, author, publisher, convenor, chair and secretary.
The &lt;name&gt; designates the name of the responsible entity(s) and
has the attribute type which can be an organization with the element
&lt;org&gt; or a person with the element &lt;person&gt;. If the
responsible entity happens to be a standard body listed in the sbs.xml,
the id of the standard body must be the value of @id of the
&lt;name&gt;.  This is necessary to create a reference or a link to the
standard body page.

##### <span id="_Toc387736313" class="anchor"><span id="_Toc462819356" class="anchor"></span></span>Scope

A &lt;scope&gt; describes the purpose of a standard and to what extent
it is useful. It may be similar to a standard topic, but it is not
limited to a pre-defined set of areas.    

##### <span id="_Toc387736314" class="anchor"><span id="_Toc462819357" class="anchor"></span></span>Keyword

The &lt;keyword&gt; nodes signify important hints about a standard. The
standard abbreviation is not allowed to be a keyword because it creates
redundancy in the standard tag cloud.

##### <span id="_Toc387736315" class="anchor"><span id="_Toc462819358" class="anchor"></span></span>Info, BiblStruct

An &lt;info&gt; has different functions based on its @type. For instance

-   &lt;info type=”description”&gt; contains general textual information
    about the standard.

-   &lt;info type=”recReading”&gt; contains a bibliography or references
    to related papers, which are recommended to be read, and are defined
    by the element &lt;biblStruct&gt;.

> The &lt;biblStruct&gt; node defines a reference to a paper or a book
> about the standard. The bibliographic structure of the node is adopted
> from TEI P5 Guidelines.[^11^](#fn11){#fnref11 .footnoteRef}

##### <span id="_Toc387736316" class="anchor"><span id="_Toc462819359" class="anchor"></span></span>Features    

A &lt;features&gt; node defines the information about technical and
formal aspects of a standard. Here can be specified, what meta language
(SGML vs. XML), respective grammar class or the notation (inline vs.
standoff) are used, what the constraint language defines the markup
language, or other information, that can be relevant for a standard. The
description of the feature set adopts the principles of TEI feature
structure representation.[^12^](#fn12){#fnref12 .footnoteRef}

The node &lt;features&gt; has an optional @name attribute for its
features name and can contain the elements &lt;fs&gt; or &lt;vColl&gt;.

The &lt;fs&gt; stands for “feature structure” and can be used to
represent different kinds of information.  The &lt;fs&gt; element has an
optional @type attribute, which indicates the type of feature structure
it represents. An &lt;fs&gt; element groups a sequence of feature-value
pairs together. A feature is defined as an element &lt;f&gt; with a
@name attribute indicating the name of the feature and any number of
associated values, such as &lt;binary&gt;, &lt;symbol&gt;,
&lt;numeric&gt;, and &lt;string&gt;.

The &lt;vColl&gt; element stands for “collection of values”. It allows
the encoding of lists, sets and bags (i.e., multisets) of the values.

##### <span id="_Toc387736317" class="anchor"><span id="_Toc462819360" class="anchor"></span></span>Address

An &lt;address&gt; element refers to a URL or a postal address.   

##### <span id="_Toc387736318" class="anchor"><span id="_Toc462819361" class="anchor"></span></span>Relation

A &lt;relation&gt; node describes an association between two standards
or standard versions. A &lt;relation&gt; has two attributes:  @type
signifying the kind of relation such as isVersionOf and @target
signifying the target of the relation. The relation types are defined in
the XML Schema (see Section 17). The &lt;relation&gt; nodes are used to
create the standard relation graphs.

##### <span id="_Toc387736319" class="anchor"><span id="_Toc462819362" class="anchor"></span></span>Part

A standard is sometimes divided into several parts. The &lt;part&gt;
node describes the information about a standard part. A part must have
an &lt;id&gt; and a &lt;title&gt;.  Besides, it can have other elements
that a &lt;spec&gt; can have. However, it cannot have a sub-part, thus
it must not consist of any &lt;part&gt;. Instead, a part must have at
least one version.

##### <span id="_Toc387736320" class="anchor"><span id="_Toc462819363" class="anchor"></span></span>Version

A standard is typically published more than one time, because the
standard may be improved from time to time. On each publication, a new
standard version is delivered. A &lt;version&gt; node describes
information about a standard version. A &lt;version&gt; has the
attribute @id whose value must starts with “Spec” like a standard id,
and @status  indicating the current status of the version such as
working draft, final and recommendation.

A &lt;version&gt; must have an &lt;abbr&gt; in its &lt;titleStmt&gt; and
a published date &lt;date&gt;. Besides, it can contain one or more
optional nodes: &lt;versionNumber&gt;, &lt;info&gt;, &lt;features&gt;,
&lt;address&gt;, &lt;relation&gt; and &lt;asset&gt;. A
&lt;versionNumber&gt; can have @type major or minor. A major version
number usually corresponds to a major revision with significant changes
in the standard version, whereas a minor one contains only small
changes.

##### <span id="_Toc387736321" class="anchor"><span id="_Toc462819364" class="anchor"></span></span>Asset

The &lt;asset&gt; node of a standard lists links referring to some
standard documents, such as examples of standard applications.

#### <span id="_Toc387736322" class="anchor"><span id="_Ref387651272" class="anchor"><span id="_Ref387651088" class="anchor"><span id="_Toc462819365" class="anchor"></span></span></span></span>Schema for Standard Body {#schema-for-standard-body .Formatvorlage6}

A standard body XML file has the root node &lt;sbs&gt; and stands for
**S**tandard **B**ody **S**et. It describes all the standards bodies
whose ids are referred in the attribute @standardSettingBody in
&lt;spec&gt;.

##### <span id="_Toc387736323" class="anchor"><span id="_Toc462819366" class="anchor"></span></span>Sbs

The &lt;sbs&gt; root element contains child elements &lt;sb&gt;
describing information about each standard body individually.

##### <span id="_Toc387736324" class="anchor"><span id="_Toc462819367" class="anchor"></span></span>Sb

The &lt;sb&gt; has three attributes: @id, @type and @display. The @id
defines the identifier for the standard body. It must start with “SB”
and in a normal case should be complemented with the short name or
acronym of a standard organization, for example “SBISO” for
*International Organization for Standardization* or “SBW3C” for *World
Wide Web Consortium.*

The &lt;sb&gt; must contain a &lt;titleStmt&gt; and an &lt;info&gt;.
Optionally it can also contain the elements &lt;address&gt; and
&lt;relation&gt;. The elements in &lt;sb&gt; must follow a certain
order, namely &lt;titleStmt&gt;, &lt;info&gt;, &lt;address&gt;,
&lt;relation&gt;.

Not only a standard organization can be defined as &lt;sb&gt;, but also
a technical committee, a subcommittee or a working group in a standard
organization. It can be defined in the @type which is optional. A
relation between standard organizations can be specified in a
&lt;relation&gt; element.

The attribute values “hide” and “show” of @display determines whether
the information about standard body will be shown on the web-page or
not. For instance, the standard body is hidden when its information is
still incomplete.

#### <span id="_Toc387736325" class="anchor"><span id="_Ref387651360" class="anchor"><span id="_Ref387651120" class="anchor"><span id="_Toc462819368" class="anchor"></span></span></span></span>Schema for Topic {#schema-for-topic .Formatvorlage6}

Each standard can be assigned to one or more topics. These topics should
be listed in the &lt;spec&gt; element as the value of the attribute
@topic. Multiple topics must be separated with a space character. By
means of these topics, standards of similar topics can be grouped
together.

The topic XML file has the root node &lt;topics&gt; with child elements
&lt;topic&gt;. The element &lt;topic&gt; includes the information about
each topic individually and has a mandatory attribute @id. The attribute
defines the identifier for the topic, which must start with “Topic” and
should be complemented with the short name or acronym of the topic name,
for example “TopicSemAnn” stands for Topic Semantic Annotation. A
&lt;topic&gt; must include the elements &lt;titleStmt&gt; and
&lt;info&gt;.

## <span id="_Toc387736326" class="anchor"><span id="_Toc387158115" class="anchor"></span></span> Search

The search /folder contains XQuery view codes for searching standard
descriptions.

## <span id="_Toc387736327" class="anchor"><span id="_Toc387158116" class="anchor"></span></span> User

The /user folder contains the XQuery view codes for user registration
and login.

## <span id="_Toc387736328" class="anchor"><span id="_Toc387158117" class="anchor"></span></span> Views

The /views folder contains XQuery view codes defining the web-pages.

## <span id="_Toc387736329" class="anchor"><span id="_Toc387158118" class="anchor"></span></span> Controller

The only controller XQuery needed, for example for
URLRewriting[^13^](#fn13){#fnref13 .footnoteRef}, is controller.xql.

## <span id="_Toc387736330" class="anchor"><span id="_Toc387158119" class="anchor"></span></span> Index

The index.xq manages the web homepage.

# <span id="_Toc387736331" class="anchor"><span id="_Toc387158120" class="anchor"><span id="_Toc462819374" class="anchor"></span></span></span>Web Login

The website has already a web-admin and a test user accounts. The
credentials of the accounts can be obtained from Antonina Werthmann (

&lt;em&gt;werthmann@ids-mannheim.de&lt;/em&gt; (werthmann at
ids-mannheim dot de)

). Although the website provides a registration feature for new users,
adding a new web-admin account has to be done manually. Please set the
email address and MD5 encoded password in the user XML Data (see section
4.1.6).

# Further Work

The following tasks are planned to be done in the future:

-   Expansion of the standard collection in the specifications/ folder
    with descriptions of further standards or best-practice guidelines
    exploited in CLARIN-D project and their relations to the project.
    For example, the collection lacks the standards for linguistic
    annotation, metadata annotation, data retention, data archiving and
    so on.

-   Extension and update of the existing standard descriptions including
    filling any information gaps that may exist.

-   Expansion of the collection of the examples in the doc/ folder for
    the existing standards with direct links to them.

-   Addition of actual bibliography entries for the standards.

-   Description and completion of missing information for all existing
    topics in the Section [REF \_Ref387652078 \\r
    \\h9](https://docs.google.com/document/d/1Ovufz4qKYNshfk-QWXVR51NzbRnOsG-V1q9-bx26rhc/edit#heading=h.6haoq82jp2l6)

-   Addition of new topics.

-   Links to external websites are to be continuously monitored,
    maintained and updated.

-   Extensive testing to make sure that each function works properly.

<span id="_Toc387736332" class="anchor"><span id="_Toc387158121"
class="anchor"></span></span>

<div class="footnotes">

------------------------------------------------------------------------

1.  <div id="fn1">

    </div>

    <http://clarin.ids-mannheim.de/standards/>[↩](#fnref1)

2.  <div id="fn2">

    </div>

    [*http://exist-db.org/exist/apps/homepage/index.html*](http://exist-db.org/exist/apps/homepage/index.html)[↩](#fnref2)

3.  <div id="fn3">

    </div>

    [*http://exist-db.org/exist/apps/doc/quickstart.xml*](http://exist-db.org/exist/apps/doc/quickstart.xml)[↩](#fnref3)

4.  <div id="fn4">

    </div>

    [*http://oxygenxml.com/xml\_editor/eXist\_support.html*](http://oxygenxml.com/xml_editor/eXist_support.html)[↩](#fnref4)

5.  <div id="fn5">

    </div>

    [*http://www.goat1000.com/tagcanvas.php*](http://www.goat1000.com/tagcanvas.php)[↩](#fnref5)

6.  <div id="fn6">

    </div>

    [*http://d3js.org/*](http://d3js.org/)[↩](#fnref6)

7.  <div id="fn7">

    </div>

    [*http://www.tinymce.com/*](http://www.tinymce.com/)[↩](#fnref7)

8.  <div id="fn8">

    </div>

    [*http://dojotoolkit.org/reference-guide/1.9/dijit/form/ComboBox.html*](http://dojotoolkit.org/reference-guide/1.9/dijit/form/ComboBox.html)[↩](#fnref8)

9.  <div id="fn9">

    </div>

    [*http://www.w3.org/2001/03/xml.xsd*](http://www.w3.org/2001/03/xml.xsd)[↩](#fnref9)

10. <div id="fn10">

    </div>

    [*https://www.oasis-open.org/committees/download.php/14809/xml-catalogs.html*](https://www.oasis-open.org/committees/download.php/14809/xml-catalogs.html)[↩](#fnref10)

11. <div id="fn11">

    </div>

    [*http://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-biblStruct.html*](http://www.tei-c.org/release/doc/tei-p5-doc/de/html/ref-biblStruct.html)[↩](#fnref11)

12. <div id="fn12">

    </div>

    [*http://www.tei-c.org/release/doc/tei-p5-doc/en/html/FS.html*](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/FS.html)[↩](#fnref12)

13. <div id="fn13">

    </div>

    http://exist-db.org/exist/apps/doc/urlrewrite.xml[↩](#fnref13)

</div>
