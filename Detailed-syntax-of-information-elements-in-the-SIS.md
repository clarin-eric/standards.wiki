> (*** See an error, omission, obsolete information below? Let us know by opening a [new issue report](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=documentation%2C+wiki&title=Detailed%20syntax%20(wiki):%20issue%20found) with one click. Thanks! ***)

Time stamp: 05-11-2025.

Note on sustainability: this page started out as information on the `<info>` and `<comment>` elements, hence the title. While the scope of the page has broadened, we keep the title because it determines the external link to this document.

# Detailed syntax of format recommendations in the SIS

## 1. The easy way
First of all, if you choose to clone or fork the entire `standards` repository, editing XML information will be made easier thanks to the associated document grammars that provide some content completion or warn you about errors. That should work out of the box for any reasonably modern XML editor that recognises XML Schema and Schematron associations.

## 2. The target
Data deposition format recommendations are hiding in the directory `/SIS/clarin/data/recommendations/`. 

## 3. Digression: content
In the process of preparing format recommendations, some information is completely predefined: these are the [data domain names](https://clarin.ids-mannheim.de/standards/views/list-domains.xq) and the recommendation levels. XML Schema supplies them in the form of drop-down selections; otherwise you're down to copy & paste, and in the crucial places, the SIS makes that easier by providing buttons that automatically copy names into the clipboard. That is true of domain names and also the [data deposition formats that have been described in the SIS](https://clarin.ids-mannheim.de/standards/views/list-formats.xq).

Sometimes, the format that a centre recommends (or discourages, etc.) will not (yet) be described by the SIS. A list of such formats, not having their own information pages but nevertheless mentioned by recommendations, is to be found in our [Sanity Checker](https://clarin.ids-mannheim.de/standards/views/sanity-check.xq), at the top. You can copy IDs for those formats right there. If that still doesn't help, please make up a sensible ID and use that in your recommendations, and kindly notify us about that e.g. when submitting a pull request.

## 4. Overall structure of a recommendations document
The overall structure is as follows:

* Header
  * internal information (last update commit, ID) [sect. 5.1]
  * maintainer (curator) information (`<respStmt>`) [sect. 5.2]
  * centre information (`<centre>`) [sect. 5.3]
* Prose information about the given centre (`<info>`) [sect. 6]
* Recommendation list (`<format>+`)  [sect. 7]
  * Comments  [sect. 8]

Below, we look at each part in order.

## 5. Contents of the header
### 5.1. Internal info + ID
You may wonder about the fragment:
```xml
<lastUpdateCommitID>76e7d21871f644d0ea8b5b62811a493304d9cd18</lastUpdateCommitID>
```
-- this is something that is set by hand by the SIS maintainers after major changes in the given recommendation document (not after typo fixes or the like), to point at the last significant commit. In most cases, the curator does not need to worry about that.

The `<filter>` element is actually also an internal thing that nevertheless stands out and looks like the title of the entire document. Let it think that it is. There is a constraint defined on it that demands that the content of `<centreID>` is identical to the attribute `@id` of the `<centre>` element (see section 5.3).

### 5.2. Whoddunit (`<respStmt>`)
Each template contains now an element that has a serious effect on the centre information page: it switches off the warning that says, in red, "The recommendations have not been curated yet" and instead provides information on who may be contacted if something seems off. For now, let's just have a look at the documented fragment that is present in each template (before the template gets customised):
```xml
        <respStmt>
            <name><!--for multiple curators, use multiple respStmt elements, each with a resp--></name>
            <resp><!--optionally specify the range of responsibility; useful if multiple respStmt are used--></resp>
            <link><!--URI; GitHub page or any other way to id/contact the curator--></link>
            <reviewDate>0001-01-01</reviewDate>
        </respStmt>
```
It is also possible to name more than one person responsible for the recommendations. They may simply be co-maintainers of the whole package, or they may be responsible for different areas. Please use the `<resp>` element to make that clear. What follows is an example showing the `<respStmt>` elements in the recommendations by IDS Mannheim:

```xml
      <respStmt>
         <name>Harald Lüngen</name>
         <resp>Text formats</resp>
         <link>https://www.ids-mannheim.de/digspra/personal/luengen/</link>
         <reviewDate>2023-07-24</reviewDate>
      </respStmt>
      <respStmt>
         <name>Siegwalt Lindenfelser</name>
         <resp>Audio visual formats</resp>
         <link>https://www.ids-mannheim.de/prag/personal/lindenfelser/</link>
         <reviewDate>2024-05-08</reviewDate>
      </respStmt>
```
### 5.3. Centre information (`<centre>`)
The following example from IDS recommendations illustrate several points that we are going to look at in order. Luckily, it also illustrates two internal conventions that the person preparing the recommendations should be aware of.
```xml
      <centre id="IDS" deposition="1">
         <centreName>Leibniz-Institut für Deutsche Sprache</centreName>
         <registryLink registry="CLARIN" uri="https://centres.clarin.eu/centre/11"/>
         <registryLink registry="TextPlus" uri="https://registry.text-plus.org/entity/fbb09340-0dd4-473d-bd54-13a0518d1e47/"/>
         <nodeInfo>
            <ri status="C-centre">CLARIN</ri>
            <ri status="Collections Lexical_Resources Operations">TextPlus</ri>
         </nodeInfo>
      </centre>
```
Firstly, note that the content of the `@id` attribute at the top should be the same as the content of `<centreID>` (cf. section 5.1). Please allow us this little bit of redundancy. The `@deposition` attribute is quite relevant and tells the system whether the centre is a repository ("service provider" is another term used in this context). The attribute is set to "0" (or absent, which amounts to the same) mostly for centres which are not yet repositories or which for some reason temporarily stopped being repositories.
* `<centreName>` should be clear. For the time being, in version 2.9.0, the SIS only partially supports multiple centre names: the element can be iterated, and the optional attributes `@xml:lang` and `@ri` can be used to make the display of the name conditional, in the future. There is, for the time being, no fancy visualisation encoded for that.
* `<registryLink>` uses stable handles to registries of the research infrastructures mentioned in the labels. NOTE that for reasons that have to do with the formal constraints that XML has to obey, the SIS-internal name of Text+ is "TextPlus".
* `<nodeInfo>` has as many `<ri>` elements as is the number of research infrastructures that the given centre is part of.
* `<ri>` identifies the research infrastructure and further qualifies the centre in terms of its status in that particular infrastructure. NOTE: for ease of processing, each status is a whitespace-delimited string. If it is supposed to contain spaces, they are replaced by underscores (hence `Lexical_Resources` above).

NOTE: these values do not have to be remembered; they come from closed value lists that are suggested to you in the process of editing the document -- as long as you edit the recommendations in their place in the source tree and by means of an XML-aware editor.

## 6. Centre/repository information in prose (`<info>`)
Use the element `<info>` for that. Note that that element may bear the `@xml:lang` attribute to indicate the language of the content. It is expected that, for example, Text+ centres are going to present at least some of their information in German (`xml:lang="de"`). Where the attribute is not present, its value is defaulted to "en" = English.

The syntax of `<info>` is a mix of potential header elements with `<p>` (paragraph), `<ul>` (unordered list), and `<ol>` (ordered list). The latter two contain one or more `<li>` elements that are basically equivalent to paragraphs.

Inline elements that can be used inside `<p>` or `<li>` are:
- `<a>` for links (with the obligatory `@href` attribute)
- `<code>` for quoted code or labels, etc. (monotype font)
- `<formatRef>` for links (with the obligatory `@ref` attribute that takes format IDs as values)
- `<i>` for highlighted passages (cursive font)

The `<h3>` and `<h4>` elements are meant for headings, as in HTML; higher-level headings (for the title and basic sections) are hard-coded and apply above the level of the editable "Info" section.

## 6. Format recommendations
The last child element of `<recommendation>`, namely `<formats>`, contains a sequence of `<format>` elements.
These are exemplified in another document in this wiki: [[Inputhons#33-comments-on-the-individual-recommendations]] and also briefly in the following section.

NOTE: the values for recommendation levels and for domains are provided by the XML editor (if you edit the cloned repository).

## 7. Comments on the individual recommendations
The role of the comments is either to provide more information or to provide finer granularity. The latter role is illustrated below:
```xml
      <format id="fWave">
         <domain>Audiovisual Source Language Data</domain>
         <level>recommended</level>
         <comment>PCM-WAV, 48 kHz, 16 bit</comment>
      </format>
      <format id="fWave">
         <domain>Audiovisual Source Language Data</domain>
         <level>acceptable</level>
         <comment>PCM-WAV with non-recommended parameters (not 48 kHz, 16 bit)</comment>
      </format>
```
(Same format ID, same domain, but different recommendation levels depending on the subcategorisation provided in the comments.)

Comments can also be language-tagged:
```xml
      <format id="fTextPlain">
         <domain>Textual Source Language Data</domain>
         <level>recommended</level>
         <comment>without markup</comment>
         <comment xml:lang="de">ohne Mark-up</comment>
      </format>
```

They can also reference other formats:
```xml
      <format id="fCHAT-XML">
         <domain>Audiovisual Annotation</domain>
         <level>discouraged</level>
         <comment>Consider using <formatRef ref="fTEISpoken"/> instead.</comment>
      </format>
```

Inline elements that can be used inside `<comment>` are:
- `<a>` for links (with the obligatory `@href` attribute)
- `<code>` for quoted code or labels, etc. (monotype font)
- `<formatRef>` for links (with the obligatory `@ref` attribute that takes format IDs as values)
- `<i>` for highlighted passages (cursive font)

## 6. Language tags
It is possible to tag the `<info>` and `<comment>` elements with language tags, by means of the `xml:lang` attribute. So far, this has been used systematically when switching environments, in particular for Text+, which uses both German and English.
As of May 2025, we have not yet had the occasion to test the effectiveness of language tags in recommendations of the individual CLARIN centres (CLARIN's official language is English and that has so far sufficed). But we're open to testing this -- just let us know, please, if a centre wants to do that (and especially if that fails!).

