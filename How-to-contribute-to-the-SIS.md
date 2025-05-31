The best way to see more precise and better visualized information in the SIS is to contribute to it directly via GitHub.

The SIS repository is located at https://github.com/clarin-eric/standards

The best target for _code-related_ contributions is the "dev" branch at https://github.com/clarin-eric/standards/tree/dev/SIS/clarin

The best target for _content-related_ contributions is the "formats" branch under https://github.com/clarin-eric/standards/tree/formats/SIS/clarin/data . Places of interest on that page include the `formats` and `recommendations` directories.

* `formats` contains individual format descriptions, sometimes very rudimentary and begging to be extended; the content of this directory is listed in the [Data Deposition Formats](https://clarin.ids-mannheim.de/standards/views/list-formats.xq) menu item of the SIS
* `recommendations` contains individual recommendation lists, organised per centre; contributing there is the topic of the wiki page [[Updating format recommendations]]

In order to see what formats are used in recommendations but missing from the `formats` directory, please check the [Sanity Checker page](https://clarin.ids-mannheim.de/standards/views/sanity-check.xq) -- the missing formats are listed at the top, and one can either click on the reserved format ID in that list to start editing a GitHub issue to tell us what should go into the description, or one can add a new file under `formats`, with that ID used as an attribute at the top -- so, if `fMissingFormat` is listed there, one can create a file `data/formats/fMissingFormat.xml`, beginning with:
```xml
<format xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" id="fMissingFormat" xsi:noNamespaceSchemaLocation="../../schemas/format.xsd" display="show">
```
(note the `id="fMissingFormat"` in the line above).

If you don't feel like submitting a pull request with your suggested modifications, please consider using the [issues](https://github.com/clarin-eric/standards/issues) to signal bugs or suggest extensions. Please be aware that we are a tiny workforce and while actual pull requests are usually processed within days (or immediately), prose suggestions for, e.g., format descriptions, need to be as complete as you would like to see them in a useful system. We are not able to process lists of format recommendations submitted in prose or as bullets -- please kindly take some time to dress them up in XML, according to the documentation present in this wiki.