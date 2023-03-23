Format recommendations were introduced into the Standards Information System in 2021. They address, on the one hand, users' need to see which data formats are recommended by centres that offer data deposition services, and, on the other hand, a formal requirement on CLARIN B-centres to publish this information as a precondition for getting (re)certified. Information used to populate the early version of SIS-based format recommendations came most often from pages that several centres had already published (see https://www.clarin.eu/content/standards-and-formats). This information has not been transferred untouched into SIS, because (1) not every centre uses the three-way distinction in levels of recommendation (the SIS has: {recommended, acceptable, and deprecated}), and (2) no centre yet explicitly uses the [set of functional domains which the SIS recognizes](https://clarin.ids-mannheim.de/standards/views/list-domains.xq).
These guidelines are divided depending on whether the update is suggested/performed by a centre representative or by a "concerned user".

## Centre representatives
By 'centre representative', we don't mean any kind of special status within a CLARIN centre -- all that we ask for is that you consult your suggestions with whoever is in charge of the deposition services or the centre itself, etc. In short: please make sure that the changes you suggest reflect your centre's profile.

In order to check what the recommendations are, go to https://standards.clarin.eu/sis/views/recommended-formats-with-search.xq , find your centre in the "Select centre" box, and hit "search". Another handy option is to start at https://clarin.ids-mannheim.de/standards/views/list-centres.xq and select your centre from there.

Either way you get there, you can now inspect the recommendations and see if they are correct and up-to-date. You can also export them as XML.

"What happens if I want to make a correction to my centre's recommendation list?", you ask. There are several possibilities:
* You may use the exported file to edit it and submit the edited file back to us, either by mail or as a pull request against the `formats` branch. This way, the credits / edit history will not always reference you (sure, we will do our best to put your name in the comment if we end up committing your work, but things happen and people forget stuff in a hurry, so why not consider using the option below).
* (much better; minimal GitHub skills needed): fork this repository, create your own local working copy, go to the directory that matches https://github.com/clarin-eric/standards/tree/formats/SIS/clarin/data/recommendations , and find the file for your centre. Edit it and then create a pull request against the `formats` branch. (The master branch is reserved for export into the live instance.)
* the slowest way that doesn't require any GitHub skills: post a new issue at [https://github.com/clarin-eric/standards/issues](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=centre+data%2C+templatic&template=incorrect-missing-centre-recommendations.md&title=) -- but that way it may naturally take longer before the recommendations are updated. On the other hand, for single changes, this might be a less error-prone way, so as long as you are willing to share, we'll be happy. Again, we'll do our best to reference you somehow in the commit, or at least put your name into the header of the recommendations file (if you submit the whole bundle on behalf of your centre, rather than e.g. fix a typo).

While preparing and submitting your suggestions, please keep the following in mind:
* You may want to keep the [list of formats](https://clarin.ids-mannheim.de/standards/views/list-formats.xq) and the [list of domains](https://clarin.ids-mannheim.de/standards/views/list-domains.xq) open in your browser, for quick consultation; note the 'copy' symbol after their names --- it will copy the domain name and the format ID, which you can then use to add to, or modify, the recommendations;
* however, if you are using an XML schema-aware editor, there will be no need to copy and paste values -- the schema offers them in the editor as drop-down lists with glosses. (This assumes that you have copied the schema separately or that you have forked the repository; do feel welcome to contact us if this is not clear).
* Whichever way you edit the file, pleeease consider submitting it as a Pull Request; please note that we reserve the right not to work with severely malformed files -- it is nowadays easy to verify if the XML is well-formed, and, well, let's be nice to one another :-)

It is also possible to edit general information concerning a centre. For that purpose, turn to the file https://github.com/clarin-eric/standards/blob/formats/SIS/clarin/data/centres.xml , locate the information for your centre and edit the `<info>` element (use e.g. [DANS](https://clarin.ids-mannheim.de/standards/views/view-centre.xq?id=DANS) as an example of what the information may look like). Note that the validity of this information is conditioned by ticket https://github.com/clarin-eric/standards/issues/196

You will soon (as of March 2023) notice some fields in the recommendations header that beg to contain your name, if you are a representative of your centre. This shows that the recommendations have the centre's "blessing" (and thus, among others, fulfil the B-centre certification requirements).

## Concerned users
In order to let us and the relevant centre know of your suggested corrections, please open an issue at [https://github.com/clarin-eric/standards/issues](https://github.com/clarin-eric/standards/issues/new?assignees=&labels=centre+data%2C+templatic&template=incorrect-missing-centre-recommendations.md). Note also that at many places in the SIS (such as format IDs or format descriptions), you can click to open a new GitHub issue -- depending on the context, some information may be pre-filled for you, to simplify your task.

**See also**: 
* [[How to contribute to the SIS]]
* [[The merge hook]]
* [[Inputhons]]
