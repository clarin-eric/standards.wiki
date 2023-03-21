Format recommendations are a new feature of the Standards Information System, introduced in 2021. It is now possible to see which data formats are recommended by centres that offer data deposition services. The information used to populate the early version of SIS-based format recommendations comes most often from pages that several centres have already published (see https://www.clarin.eu/content/standards-and-formats). This information has not been transferred untouched into SIS, because (1) not every centre uses the three-way distinction in levels of recommendation (the SIS has: {recommended, acceptable, and deprecated}), and (2) no centre yet explicitly uses the [set of functional domains which the SIS recognizes](https://clarin.ids-mannheim.de/standards/views/list-domains.xq). These guidelines are divided depending on whether the update is suggested/performed by a centre representative or by a "concerned user".

## Centre representatives
By 'centre representative', we don't mean any kind of special status within a CLARIN centre -- all that we ask for is that you consult your suggestions with whoever is in charge of the deposition services or the centre itself, etc. In short: please make sure that the changes you suggest reflect your centre's profile.

In order to check what the recommendations are, either go to https://standards.clarin.eu/sis/views/recommended-formats-with-search.xq , find your centre in the "Select centre" box, and hit "search". The alternative is to go straightforwardly to the same results by using a parameter in the URL -- perhaps your centre already publishes such a URL; we're going to use the IDS as an example:

https://standards.clarin.eu/sis/views/recommended-formats-with-search.xq?centre=IDS

Yet another handy option is to start at https://clarin.ids-mannheim.de/standards/views/list-centres.xq and select your centre from there.

Either way you get there, you can now inspect the recommendations and see if they are correct and up-to-date. You can also export them as XML.

"What happens if I want to make a correction to my centre's recommendation list?", you ask. We'll answer in bullets first, and then, with time, will expand on that.
* You may either use the exported file, or (better) go to https://github.com/clarin-eric/standards/tree/formats/SIS/clarin/data/recommendations and find the file for your centre. NOTE: please do not work against the "master" branch, which is reserved for export into the live instance. Use the "formats" branch (by following the link above) to add your modifications.
* You may want to keep the [list of formats](https://clarin.ids-mannheim.de/standards/views/list-formats.xq) and the [list of domains](https://clarin.ids-mannheim.de/standards/views/list-domains.xq) open in your browser, for quick consultation; note the 'copy' symbol after their names -- it will copy the domain name and the format ID, which you can then use to add to, or modify, the recommendations;
* however, if you are using an XML schema-aware editor, there will be no need to copy and paste values -- the schema offers them in the editor as drop-down lists with glosses.
* Whichever way you edit the file, please submit it as a Pull Request; please note that we reserve the right not to work with severely malformed files -- it is nowadays easy to verify if the XML is well-formed, and, well, let's be nice to one another :-)
* the alternative is to post a new issue at [https://github.com/clarin-eric/standards/issues](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=centre+data%2C+templatic&template=incorrect-missing-centre-recommendations.md&title=) -- but that way it may naturally take longer before the recommendations are updated. On the other hand, for single changes, this might be a less error-prone way, so as long as you are willing to share, we'll be happy.

It is also possible to edit general information concerning a centre. For that purpose, turn to the file https://github.com/clarin-eric/standards/blob/formats/SIS/clarin/data/centres.xml , locate the information for your centre and edit the `<info>` element (use e.g. [DANS](https://clarin.ids-mannheim.de/standards/views/view-centre.xq?id=DANS) as an example of what the information may look like).

## Concerned citizens
In order to let us and the relevant centre know of your suggested corrections, please open an issue at [https://github.com/clarin-eric/standards/issues](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=centre+data%2C+templatic&template=incorrect-missing-centre-recommendations.md). Note also that at many places in the SIS (such as format IDs or format descriptions), you can click to open a new GitHub issue.

**See also**: 
* [[How to contribute to the SIS]]
* [[The merge hook]]