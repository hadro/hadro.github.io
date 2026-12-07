---
title: "Who Lived Here? How to Explore 14 Million Historical New York City Names and Addresses"
date: 2026-12-07T00:10:00Z
description: "A prototype tool for looking up who lived or worked at a New York City address in 148 city directories from 1786 to 1923. Each listing is connected to its line on the scanned page, all of which are hosted on the Internet Archive."
tags:
  - city directories
  - new york city
  - hugging face
  - public domain
  - iiif
  - directory pipeline
  - internet archive
  - Engelberg Center on Innovation Law & Policy
socialImage: img/social-card.jpg
socialImageAlt: "“Who lived here?” 14 million listings from 148 New York City directories, 1786–1923. Below, four scanned listings at 104 E. 26th St., Manhattan: Rudolph Kreter, pianos, 1854; Robert Meyer, pianomaker, 1857; Francis Brady, fish, 1863; and, outlined, Herman Melville, weigher at the Custom House, 1876."
---

![NYC Directory Address and Resident Finder. Who lived here? 14 million listings from 148 New York City directories, 1786–1923. Beside the text, faded scanned listings for 104 E. 26th St., Manhattan, 1854 to 1876: piano makers Rudolph Kreter and Robert Meyer, Francis Brady (fish), policeman John H. Cowan, the widow Margaret Cowen, and, last and darkest, Herman Melville, weigher at the Custom House.](./img/who-lived-here-header.png)

## TL;DR

Try out the fun new tool we’re releasing: [The NYC Directory Address and Resident Finder](https://huggingface.co/spaces/NYUEngelberg/nyc-directory-address-and-resident-finder)

I've worked with the [Engelberg Center on Innovation Law & Policy](https://www.nyuengelberg.org/) on a project to to gather 14 million lines of structured data from 149 New York City directories[^1] spanning 1786–1923, and we're releasing publicly an initial prototype interface, the [NYC Directory Address and Resident Finder](https://huggingface.co/spaces/NYUEngelberg/nyc-directory-address-and-resident-finder), as one window into the data. In early 2027 we'll be releasing the full dataset plus the fine-tuned model and data pipelines we've built that can take OCR lines from directories and turn them into the structured data featured in the Address and Resident Finder. This model was tuned for NYC-specific directories, but we think that it will be useful on directories for other cities across the US (and maybe internationally?). 

The interface works well in our testing for data validation, but remains purposely a bit unpolished. It is  meant as a gesture toward all the amazing things that can be done with this data view into NYC history – we hope you will explore the tool, and begin thinking about all the various things you might do with access to the underlying data.  You might even consider building your own version of a tool like this for another city using the open pipeline and fine-tuned model we'll be releasing in early 2027\.

---

## The idea

If I sent you a dataset with 14 million lines describing past residents of New York City, what would you do with it? How would you put an interface on it?

At night and on weekends, I've been working with Michael Weinberg, Executive Director of the Engelberg Center on Innovation Law & Policy, on the NYC city directory project extracting data from 149 New York City directories from 1786 to 1923\. These are basically the questions we found ourselves with just a few weeks ago.

It's been amazing to see the dataset come together. At first, we were doing small-scale tests, and then testing single volumes, and I was skimming JSON lines in a text editor to get a sense of how well it was working. But once we'd accumulated a few million lines of data, I started really thinking about better ways to validate the pipelines we were building, and what sorts of things might be done down the road. This post describes the first-blush prototype we've built as a lens onto the data.  

This really is a first step. We hope this blog post, and our data and code release more broadly coming in early 2027, will inspire folks to:

- build additional neat things with the NYC dataset, illuminating some aspect of historical NYC that people would like to see attention drawn to, and  
- think about how they might do similar data extraction work using the open weight model and pipeline code that we'll be releasing in early 2027, which we believe should be mostly reusable for extracting entries from other cities.

## What's in the Finder

So far, together we have worked through **149 volumes** of New York City directories, from David Franks' 1786 directory (technically, from an 1851 reprint) to Trow's 1922–23 edition. The Address and Resident Finder described below searches 148[^2] of them: **about 15 million printed lines, 13.9 million of which are usable directory entries**.

| Borough | Volumes | Years |
| :---- | :---- | :---- |
| Brooklyn (including what was originally the separate city of Williamsburgh) | 83 | 1822–1912 |
| Manhattan | 62 | 1786–1922/23 |
| Queens (Flushing) | 3 | 1885–1891 |
| The Bronx | 1 | 1871 |
| **Total** | **149** | **1786–1923** |

By period: 3 volumes come from the 1780s–90s, 43 from 1800–1849, 50 from 1850–1899 and 53 from 1900 onward.

The biggest series are Trow (43 volumes), Lain (25), Upington (12), Longworth (11), Hearne (11) and Spooner (9). There are smaller runs from Doggett, Nichols, Reynolds and others.

### Where the scans come from

Every volume is a public-domain scan hosted by the [Internet Archive](https://archive.org). The libraries that contributed the scans are:

- **Brooklyn Public Library**: 69 volumes, most of them Brooklyn directories digitized from microfilm  
- **Allen County Public Library** (Fort Wayne, Indiana): 55 volumes  
- **Columbia University Libraries**: 23 volumes, including the earliest Manhattan directories  
- **New York Public Library**: 1 volume  
- **Harvard University**: 1 volume

Every volume on the Internet Archive has OCR automatically applied to it, but we didn't end up using text from the Internet Archive OCR, because the quality was too variable, and frankly, generally poor for dense volumes like these city directories. We kept only the bounding boxes for where the words sit on each page, then re-read every page with a newer OCR model (LightOnOCR-3), splitting each entry into its parts using a custom model we fine-tuned: name, occupation, address.[^3]

## The Address and Resident Finder

Beyond just the basic search capabilities to trawl through the data, I was interested from the outset in proving the concept that had been a dream since the days of [NYPL Labs](https://www.nypl.org/collections/labs) over a decade ago: using addresses as an access point to hook into connections to the past.

City directories have been mined for decades by the large genealogy companies, helping people on their platforms find where their ancestors lived, and often helping them find other relatives listed in proximity to them in the directories. But what if we used location rather than familial relationship as the primary means of access?

I suspect nearly everyone who has rented an apartment in New York City with a radiator blasting so hot that you keep the windows open in winter or with 100 years of landlord special paint jobs has wondered: who lived here before me? What was their life like? Who saw what this apartment looks like underneath literal decades of accumulated paint layers (some of which are almost certainly lead-based)?

The [Address and Resident Finder tool](https://huggingface.co/spaces/NYUEngelberg/nyc-directory-address-and-resident-finder) is just a prototype on the way toward that dream, but it's closer than anything I've ever seen on this scale before.

Here's how it works:

You enter any address of a place in New York City that likely existed with residents and/or businesses prior to 1923.

![The Finder's results for 142 Henry in Brooklyn. Under “Listed as 142 Henry, 1875 and later”, 49 listings at this address, the first four with their scanned lines: the Rev. David Inglis in 1876 and 1878, Thomas A. Perkins in 1879 and 1880. Then Thomas A. Perkins's own listings in other years, starting at 52 Joralemon in 1869 and 1871 and 123 Joralemon in 1875. Last, a map of 142 Henry Street today with links to a larger map and to Street View.](./img/p0-address-finder2.png)
*The Address and Resident Finder for “142 Henry” in Brooklyn, with “Trace residents: Also show other years for the people found” ticked. It finds 151 listings from 1829 to 1922/23, plus 2,381 possible misreadings one digit off and 158 on similar streets. Henry Street was renumbered between the 1871 and 1875 directories, so the listings come in two groups on the full listings page: 49 at 142 Henry from 1875 on, and 102 at the old 118–122 Henry before that. First come the Rev. David Inglis in 1876 and 1878 and Thomas A. Perkins from 1879; further down, Perkins in every other year he appears; at the bottom, 142 Henry Street on today's map, with links to a larger map and to Street View.*

The Address and Resident Finder then:

- Determines whether there are addresses in the dataset that match the entered address, particularly in Manhattan or Brooklyn[^4]  
- Returns everyone listed at that address (using a bit of fuzzy matching to cover a few kinds of likely OCR and transcription errors)  
  - If you select the “Trace residents: Also show other years for the people found" box, the tool will also search for that exact name at all the various addresses they've appeared at[^5]  
- For the roughly 150 Brooklyn streets renumbered between the 1871 and 1875 directories, also searches the old house number that corresponds to the one you entered, marking each match as a "likely match" or a "rough estimate" (for now, Brooklyn's 1871–75 renumbering is the only one the Finder knows about)

![The Finder for 294 Court st in Brooklyn: the search box; beside it, a note that Court Street today has no number 294, with a link to 292; the summary “126 listings for 294 Court st, 1856–1912”; a note that Court Street was renumbered between the 1871 and 1875 directories; the Chumar family's drug store at 294 Court in 1875; and the group “Listed as 216 Court st, 1871 and earlier”, marked likely match, with 1856 lines for William H. Hazard and C. C. Ryder.](./img/p0-renumbered.png)
*The Finder for “294 Court st” in Brooklyn. Court Street was renumbered between the 1871 and 1875 directories, so the page splits its 126 listings (1856–1912) in two: 88 listed as 294 Court from 1875 on, starting with the Chumar family's drug store, and 38 listed as 216 Court in 1871 and earlier, marked “likely match” because five residents who stayed put through the change place the old 216 here. The first old-number lines are from 1856: William H. Hazard, carpenter and builder, and C. C. Ryder, policeman.*

![Six scanned lines the Finder gives for 16 Court, Brooklyn, one per kind of match, each with what the OCR read and why the line is included: the address as typed, Court misread as Coart, 16 misread as 1G in an advertisement, the number and street split over two lines, and two lines one digit off marked “same person here other years”.](./img/p0-what-it-finds.png)
*Six of the lines the Finder gives for 16 Court, Brooklyn, under the headings the page uses, each with its image and what the OCR read. At this address: “Sage Chas N realestate 16 Court” (1905). Street name misread: the page prints Court, the OCR read “16 Coart” (1887). House number misread: an advertisement's “16” read as “1G” (1869). Split over two lines: “Reynolds & Kinnear lawyers 16” with “Court” on the next line (1906). Maybe: one digit off, and marked “same person here other years”: the Phenix Insurance building's printed “16 Court” read as “10 Court” (1905). Also marked, but printed 18: Jacob M. Hopper, undertaker, at 16 Court in 1863 and at 18 Court in 1864\.*

![Thomas A. Perkins in every directory from 1868 to 1889, one row each with the scanned line and his home: 52 Joralemon, 123 Joralemon, B'klyn with no street, 142 Henry, and 39 Garden pl.](./img/p0-resident-moves.png)
*Thomas A. Perkins, cotton broker on Pearl Street in Manhattan, in every volume the Finder traces him to from 142 Henry, each line with its image: 52 Joralemon (1868–1871), 123 Joralemon (1875–1878), “B'klyn” with no street in Trow's 1876 Manhattan directory, 142 Henry (1879–1884), and 39 Garden Place (1887–1889). The Finder folds the 1868 line away as 11 years from the address. Brooklyn renumbered Joralemon Street between the 1871 and 1875 directories, but the move from 52 to 123 is real: the Finder places 123 Joralemon at the old 80–86.*

In addition, the tool also:

- Queries the NYC Department of City Planning's free open data GeoSearch tool to validate the address and geolocate it (i.e., translate the address into latitude and longitude) on today's map of NYC, and will tell you if the address still exists currently  
- Generates a small OpenStreetMap embed showing the modern-day location (as we note repeatedly, streets were renamed and renumbered, sometimes more than once, so these matches are not always exact, but are typically roughly correct)  
- Adds a Google Street View link under[^6] the map, which allows users to see the current view of the address, plus Google Street View images going back a decade or more in many cases

An important piece for us: Every result in the Finder connects back to the printed line on the original page scan[^7], so you can always check it yourself.

## A note on ditto marks

You'll notice in the snippets of the page images – especially those from the 1890s on – that many of the images feature either `"` or `—` marks in the place of surnames. This was a widely used convention printers and publishers used, to indicate the same surname or word as on the line above without having to repeat it over and over again.[^8]

You'll also notice that in the cases where you see those ditto marks, our data nearly always resolves the ditto marks into the appropriate surname or business name – we'll have much more detail on this part of the data parsing in early 2027, but in the meantime, you can always double-check the veracity of the ditto mark resolution by clicking the "see on page" link for any given entry, which opens the relevant digitized page and will highlight the relevant entry. The inherited surname or business name will typically be a few rows above the ditto mark, sometimes all the way at the top of the column.

## Next steps

This is just the beginning: these data interfaces were created at the very end of a longer process of extracting and refining the data from 149 city directories. There are so many rich stories to be told and amazing ways to present this data, these prototypes are not yet even scratching the surface – they're meant as temptations in a sense, to pique the interest of people more talented than me, and see what sparks light in their minds, and what ways they want to see the world interact with data like this.

So please build\! Or at least tell us what you'd like to see built. We hope to expand this work in the coming months, and real live input from real live users will be invaluable in terms of helping us chart the next steps on our path.  

![A bar chart of the lines giving a house number on Gothic Alley, Brooklyn, by year from 1850 to 1905; eight of the scanned lines; and the Finder's answer for 1 Gothic alley: no such address in Brooklyn today.](./img/p0-gothic-alley.png)
*Gothic Alley no longer exists: the New York City College of Technology is now built where the alley was. The short Brooklyn street between Adams and Pearl Streets appears with a house number on 163 lines in 34 directory volumes from 1850 to 1905\. Its residents ran from John Taylor, book dealer, in 1850 to a painter named Gottlob at No. 1 in 1905\. Searching “1 Gothic alley” in the Finder lists 47 exact matches, then says of today: “No such address in Brooklyn today: the street may have been renamed or renumbered, or be gone.”*

## Coda

I started writing this the day after the building collapse in Flatbush, Brooklyn, on November 11, 2026\. That's just a few miles south of where I live with my family, close to where my brother and his family live, 3 miles west of where our grandfather was born in 1921 to immigrants from Eastern Europe. It's a terrible tragedy, and the images are hard to get out of my mind. The addresses of the buildings – 1321 Flatbush Av in Flatbush, Brooklyn is the building that collapsed, as a result of construction at the site of 2625 Bedford Av – are not in our dataset. The city directories we found for this run of the project don't record the dozens of people who lived in those buildings, nor the work they did to support loved ones. As I write this, I wish peace to the families of those who were injured and those who lost their lives, and to the families displaced by the collapse. And I hope that at least some of the people who use these datasets and tools do so with empathy in mind – trying to imagine themselves in the time and place of the people recorded in our data, seeking to understand how they lived, how they made ends meet, and how they formed community with those who lived in adjacent buildings, across the street, and in all corners of this city that welcomed many different branches of my family in the late 19th and early 20th centuries.

## Appendix: how the tools are built

![A diagram of the Finder: three data files (records.parquet, its word index, crosswalk.csv) in a Hugging Face dataset; DuckDB inside one Gradio app on a Hugging Face Space, with the Address finder's six steps; and the services asked while a page is open: the Internet Archive's IIIF image server, NYC GeoSearch, OpenStreetMap and Google Street View.](./img/p0-how-its-built.png)
*How the Finder is built. The data: two Parquet files built once from the extracted records – records.parquet (569 MB, 15 million lines) and its word index (146 MB) – plus crosswalk.csv (479 KB), the old and new house numbers on 148 Brooklyn streets renumbered in 1871–75. They live in a Hugging Face dataset and are copied into the Space at start-up. The Space: one Gradio app with DuckDB, which holds the records in memory (about 2.6 GB) and reads the word index from disk. The Address finder's six steps (street spellings and look-alike numbers from the word index; the lines holding both; a pattern test in DuckDB; a grade in Python; the same search under a renumbered street's old numbers; the optional resident trace) take 0.5–2.5 s for most addresses and up to about 11 s for the busiest. Asked while a page is open: the Internet Archive's image server for every line image, NYC GeoSearch, OpenStreetMap, and Google Street View's metadata check.*

---

AI disclosure note: We wrote this blog post ourselves, the old-fashioned way, though Claude Code generated the visuals and the figure captions based on data gathered during the project.

[^1]: If you're not familiar with them, think of city directories as phone books without any phone numbers in them – they're mostly people listed by surname, then first name, and then usually a home address, work address, or both, and often an indication of the person's profession, among other data some directories included. (I realize there are working professionals young enough to have no memory of phone books, but hopefully those folks still get the gist).

[^2]: We have kept the 149th volume, Lain & Healy's 1897 Brooklyn directory, out of the Finder on purpose, because that volume figured heavily in our evaluation panel for the model we fine-tuned and its entries are the answer key we use to check how accurately the entries were read.

[^3]: We'll be releasing lots more information about the process and the various tools and models in early 2027\.

[^4]: As noted above, the 149 volumes in our dataset mostly cover Manhattan and Brooklyn, though we hope to expand coverage in the coming months as we are able to source more directories for Queens, the Bronx, and Staten Island.

[^5]: Using this tool, you quickly find that people would often move within a relatively small radius, though this is sometimes confounded by cases in which the streets were renumbered in between city directory volumes, which makes it look like the person had moved just down the street when in reality it was just the house numbers that moved. One way we can tell these situations apart is if several people appear to have moved addresses all on the same street, and all while retaining the same relative address distance – that's strong evidence for the street having been renumbered between city directory volumes.

[^6]: The Terms of Service for Google Street View don't allow us to display embedded versions of the Google Street View adjacent to a non-Google Maps image (in our case, OpenStreetMap), otherwise we would have put this view directly next to the location snippet, but so it goes.

[^7]: Via [IIIF](https://iiif.io/), naturally.

[^8]: Though surname dittos are by far the most common (about 8 million of our 15 million lines open with one), there are also address dittos, used mostly in the 18th-century directories, often denoted as `do.` – they appear within a line rather than across lines, to indicate that the home address has the same street or same entire address as the business address; these less common address ditto marks are also resolved as part of the data post-processing of our pipeline.
