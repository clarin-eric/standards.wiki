Format recommendations are a new feature of the SIS, introduced in 2021. It is now possible to see which data formats are recommended by centres that offer data deposition services. The information used to populate the early version of SIS-based format recommendations comes most often from pages that several centres have already published (see https://www.clarin.eu/content/standards-and-formats). This information has not been transferred untouched into SIS, because of (1) not every centre uses the three-way distinction in levels of recommendation (the SIS has: {recommended, acceptable, and deprecated}), and (2) no centre yet explicitly uses the [set of functional domains which the SIS recognizes](https://clarin.ids-mannheim.de/standards/views/list-domains.xq). These guidelines are divided depending on whether the update is suggested by a centre representative or by a "concerned user".

## Centre representatives
By a centre representative, we don't mean any kind of special status within a CLARIN centre -- all that we ask for is that you consult your suggestions with whoever is in charge of the deposition services or the centre itself, etc. In short: please make sure that the changes you suggest reflect your centre's profile.

In order to check what the recommendations are, either go to https://standards.clarin.eu/sis/views/recommended-formats-with-search.xq , find your centre in the "Select centre" box, and hit "search". The alternative is to go straightforwardly to the same results by using a parameter in the URL -- perhaps your centre already publishes such a URL; we're going to use the IDS as an example:

https://standards.clarin.eu/sis/views/recommended-formats-with-search.xq?centre=IDS

(Note: soon (Dec'21/Jan'22), it will be possible to identify the centre in a separate list of centres, and to proceed from there. )

Either way you get there, you can now inspect the recommendations and see if they are correct and up-to-date. You can also export them as XML.

"What happens if I want to make a correction to my centre's recommendation list?", you ask. We'll answer in bullets first, and then, with time, will expand on that.
* you may either use the exported file, or (better) go to https://github.com/clarin-eric/standards/tree/formats/SIS/clarin/data/recommendations and find the file for your centre. NOTE: please do not work against the "master" branch, which is reserved for export into the live instance. Use the "formats" branch (by following the link above) to add your modifications.
* you may want to keep the [list of formats](https://clarin.ids-mannheim.de/standards/views/list-formats.xq) and the [list of domains](https://clarin.ids-mannheim.de/standards/views/list-domains.xq) open in your browser, for quick consultation; note the 'copy' symbol after their names -- it will copy the domain name and the format ID, which you can then use to add to, or modify, the recommendations.
* assuming that you are editing the file with your centre's recommendations, please turn it into a Pull Request upon saving, and we will take it from there
* the alternative is to post a new issue at [https://github.com/clarin-eric/standards/issues](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=centre+data%2C+templatic&template=incorrect-missing-centre-recommendations.md&title=) -- but that way may naturally take longer

It is also possible to edit general information concerning a centre (that is a new feature being implemented in December 2021). For that purpose, turn to the file https://github.com/clarin-eric/standards/blob/formats/SIS/clarin/data/centres.xml , locate the information for your centre and edit the `<info>` element (use e.g. DANS as an example of what the information may look like).

## Concerned citizens
In order to let us and the relevant centre know of your suggested corrections, please open an issue at [https://github.com/clarin-eric/standards/issues](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=centre+data%2C+templatic&template=incorrect-missing-centre-recommendations.md&title=). Note also that at many places in the SIS (such as format IDs or format descriptions) where you can click to open a new GitHub issue.

**See also**: [[How to contribute to the SIS]]