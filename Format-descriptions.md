The SIS does not pretend to becoming an encyclopaedia of formats -- there are already several sources of this kind of information on the net, from respectable institutions. What we aim for is to provide (relatively) unique reference points in the formatsphere, in the context of the data that the centres that the SIS serves are sensitive to. This means, primarily, linguistic and language-resource-oriented contexts, but we do not exclude the option of serving neighbouring disciplines -- because linguistics and text technology are not firmly circumscribed and they overlap with numerous other fields.

Format description files reside in `clarin/data/formats/`.

## Overall structure of format descriptions
A format description file is contained within a `<format>` element, and the first thing is to set the ID of the format, which has to be unique -- as a schema-aware XML editor will immediately let you know, especially if you begin creating your new format description by using another as your template. In fact, starting a new format by selecting a description of a similar one and "saving as..." is the recommended way to go -- this way, you keep all the infrastructural extras and at least some of the keywords in.

The overall internal structure of the `<format/>` element is as follows:

* naming section: `<titleStmt>`
* keyword section: `<keyword>`
* external references: `<extId>` and `<extDoc>`
* (mostly) prose information: `<info>`
* standards references: `<relation>`
* format-related labels: `<mimeType>` and `<fileExt>`
* formal family anchoring: `<formatFamily>`

This is how the information in this document is organised, starting with the envelope, i.e. the `<extId>` element.

## Top level: `@id`
The Schematron check for the uniqueness of `@id` works on the contents of the disk, so it will only go away when the file is saved after a modification.

There is no strict identity between the ID and the file name on the one hand, and the abbreviated name on the other. However, there is a strong preference to keep the ID identical to the file name, and very similar to the `abbrev`iated name (a notorious counterexample to the latter is fTextPlain vs. "PlainText"; but is that really a counterexample?).

Do not worry about the vestigious `@display` attribute; it is currently not supported and just dangles there.

## Naming section: `<titleStmt>`

```xml

  <titleStmt>
    <title>Structured Query Language</title>
    <abbr>SQL</abbr>
  </titleStmt>

```

`<title>` can be a fairly precise long name for the format.

`<abbrev>` has two main roles: it is used for table-based display, where we mind the length of the text field (to an extent), and it may also be used as an identifier of a node in the formal format family. For example, "XML" is the root of an entire subtree (or subgraph) of the formal family tree (see below), and that's only possible because the file [fXML.xml](https://standards.clarin.eu/sis/views/view-format.xq?id=fXML) has `<abbrev>XML</abbrev>`. In other words, it's a relatively sensitive element.

<img width="436" height="275" alt="image" src="https://github.com/user-attachments/assets/ef36c302-cd0a-4bdb-8018-aa380096920d" />

## Keyword section: `<keyword>`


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

The constraint layer is based on GDFR (Global Digital Format Registry) recommendations, or rather a pertinent subset of them, extracted from GDFR Classification v. 1.0.5, mirrored in our [vault](https://github.com/clarin-eric/standards/tree/master/docs/vault). 

GDFR-constrained keywords await a dedicated project. Please let us know if you feel like participating in it.

Keywords make up the cloud on the [home page](https://standards.clarin.eu/sis/index.xq).

## External references: `<extId>` and `<extDoc>`
## (Mostly) prose information: `<info>`
## Standards references: `<relation>`
## Format-related labels: `<mimeType>` and `<fileExt>`
## Formal family anchoring: `<formatFamily>`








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




