The SIS does not pretend to becoming an encyclopaedia of formats -- there are already several sources of this kind of information on the net, from respectable institutions. What we aim for is to provide (relatively) unique reference points in the formatsphere, in the context of the data that the centres that the SIS serves are sensitive to. This means, primarily, linguistic and language-resource-oriented contexts, but we do not exclude the option of serving neighbouring disciplines -- because linguistics and text technology are not firmly circumscribed and they overlap with numerous other fields.

Format description files reside in `clarin/data/formats/`.

## Syntax of format descriptions

A format description file is contained within a `<format>` element, and the first thing is to set the ID of the format, which has to be unique (as a schema-aware XML editor will immediately let you know, especially if you begin creating your new format description by using another as your template).


```xml

  <titleStmt>
    <title>Structured Query Language</title>
    <abbr>SQL</abbr>
  </titleStmt>

```

Is there a perfect match between the abbr and the ID? Is there a match between the ID and the file name?

```xml

<keyword>database</keyword>

```

Keywords have not yet been heavily constrained. They can be both free, as above, and constrained, as in

```xml

  <keyword>annotation format</keyword>
  <keyword>corpus encoding</keyword>
  <keyword>format family</keyword>
  <keyword type="gdfr">form:text</keyword>
  <keyword type="gdfr">genre:text</keyword>
  <keyword type="gdfr">role:family</keyword>
```

Link to GDFR, mirror to our vault.

```xml

  <extId type="LOC">fdd000075</extId>
  <extId type="PRONOM">fmt/101</extId>
  <extId type="Wikidata">Q2115</extId>
```

```xml

  <extId type="LOC" label="v. 1.2">fdd000247</extId>
  <extId type="PRONOM" label="v. 1.2">fmt/291</extId>
  <extId type="PRONOM" label="v. 1.3">fmt/1756</extId>
  <extId type="Wikidata" label="v. 1.2">Q27203601</extId>
  <extId type="Wikidata" label="v. 1.3">Q114074169</extId>
```




