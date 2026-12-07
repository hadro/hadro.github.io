---
title: "Six Months of City Directory social media posts, on the Way to “Who Lived Here?”"
date: 2026-12-07T00:00:00Z
description: "From hand-transcribing a single 1876 Brooklyn directory entry to 15 million lines of NYC city directory data: the glimpses I posted on LinkedIn while building the NYC Directory Address and Resident Finder."
tags:
  - city directories
  - new york city
  - brooklyn
  - directory pipeline
  - ocr
  - datasette
  - public domain
socialImage: img/commutes-brooklyn-heights-1910-poster.jpg
socialImageAlt: "Lower Manhattan and Brooklyn Heights over warped Sanborn maps from around 1910, with dots for city directory home and work addresses and dashed lines for the Fulton Ferry, Wall Street Ferry, South Ferry, the IRT subway, and the Brooklyn and Manhattan bridges."
---

*[This post assembled from social media posts, June–December 2026.]*

Since June I've been posting bits and pieces on social media of the New York City directory project I've been working on at night and on weekends with Michael Weinberg and the [Engelberg Center on Innovation Law & Policy](https://www.nyuengelberg.org/). Now that the first public piece of it is out, the [NYC Directory Address and Resident Finder](https://huggingface.co/spaces/NYUEngelberg/nyc-directory-address-and-resident-finder) (more on that in [Who Lived Here?](/blog/who-lived-here/)), here are the snippets in one place, mostly just so I can find them easily in the future.

The [release post](/blog/who-lived-here/) has all the current stats: 149 volumes from 1786 to 1923, about 15 million printed lines; the broader project release with the full data, the fine-tuned model, the pre- and post-processing pipeline, and more should be coming in early 2027.

---

## June 1: Before New York, Tulsa

This weekend I've built a data explorer for the 1921 edition of the Tulsa city directory, which was published just a few weeks before the Tulsa Race Massacre: [hadro.github.io/tulsa-city-directories/1921](https://hadro.github.io/tulsa-city-directories/1921#about)

Since my days in NYPL Labs, I've wanted to build tools that could take any kind of city directory and parse the entries, and then make that data useable. I'm getting closer to that dream with the [Directory Pipeline](https://github.com/hadro/directory-pipeline) tool I've been building, and this example tool to highlight the lives and livelihoods lost in the Tulsa Race Massacre is — I hope — a useful demonstration of the kinds of things that can be done, giving people more ways to engage with important and even problematic artifacts of our shared culture.

(The backstory is in [this post](/blog/tulsa-city-directories/).)

Original posts: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7467056937004859392/) · [Bluesky](https://bsky.app/profile/hadro.bsky.social/post/3mncqbv2nlc2s)

## June 15: Looking for training data

Calling library and general GLAM data people: If you were looking for training data related to historical city directories, where would you look?

I'm considering fine-tuning a small GLAM model to parse 19th and early 20th century city directories, but I don't want to reinvent the wheel!

This is in the context of the work I've been doing recently on the [Directory Pipeline](https://github.com/hadro/directory-pipeline) project. And especially for city directory work, I'd love to add in more local model options. I think a small model, fine-tuned for parsing city directory entries, is very doable.

My interest is in Brooklyn city directories, but the same publishers did cities around the country, so any library or genealogy center could use the small model to turn OCRed city directories into browsable web pages, easier to navigate than JPGs online.

[Original post](https://bsky.app/profile/hadro.bsky.social/post/3mocbfknch22n)

## June 22: Rolling my own ground truth

![A custom-built transcription tool for Brooklyn city directories, showing the 1876 entry for Lucius K. Gibbs, inventor](img/transcription-tool-gibbs.jpg)

I cannot urge you strongly enough to spend a random evening every now and then hand-transcribing 150 year old city directories from where you live, because you will find out that an inventor from 1876 lived around the corner from you!

(This is in relation to my quest to find training data for city directories, and as I suspected, I need to roll my own ground truth, which is fine)

Original posts: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7474642127944130560/) · [Bluesky](https://bsky.app/profile/hadro.bsky.social/post/3motpq4jiv22i)

## June 24: Three examples from every state

Quoting [Daniel van Strien](https://bsky.app/profile/danielvanstrien.bsky.social/post/3mp2dclwuds22) on how libraries, archives and museums could build state-of-the-art open models if they pooled their labelled data:

Say, for example, if we had 3 examples of labeled city directory data from every state in the US, we could easily train a generic city directory parser!

(I'm actually working on this, and I'll have it done relatively soon, but Daniel's point holds in so many other cases!)

A week later, in the replies: my work-in-progress is all [here](https://github.com/hadro/city-directory-extraction), rough at the moment but I'm making progress. I decided to focus initially on NYC directories because I'm most familiar with them, and I have ground truth sources, but the general model may work decently on arbitrary volumes, and if it doesn't, slight retraining isn't hard.

[Original post](https://bsky.app/profile/hadro.bsky.social/post/3mp2er2zzfs2a)

## August 31: The magnetic physician

![The transcription tool showing the scanned line “Dusenbury Phebe F. magnetic physician, 264 W. 17th,” with “magnetic physician” circled in red, and the line split into name, occupation and address fields below](img/magnetic-physician.jpg)

I want you to think in your mind what a "magnetic physician" could possibly be, and be prepared for it to be so much sillier than whatever you're imagining

(From an 1884 NYC city directory I'm transcribing)

Original posts: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7500023272328032256/) · [Bluesky](https://bsky.app/profile/hadro.bsky.social/post/3mudvmlqey22v)

## September 12: All kinds of legitimate detective work

![An advertisement for Mahoney's National Detective Agency, 215 Montague St., Brooklyn: a large radiant eye between banners reading “All kinds of legitimate detective work undertaken” and “Corporations', bankers', lawyers' & merchants' work a specialty,” with C. J. Mahoney, general manager, “25 years experience as detective sergeant, police headquarters”](img/upington-1906-detective-ad.jpg)

Stop what you are doing and look at this amazing ad from the 1906 Upington Brooklyn City Directory — nothing screams "all kinds of legitimate detective work undertaken" more than a floating, radiant, disembodied eye.

I'm working on trying to fine-tune a model that parses city directory entries into structured data, and of course a big part of that task is getting from messy OCR to readable lines an open-weight model can actually work with.

So here's where we've gotten so far, getting pretty clean in terms of excluding ads (both vertical and horizontal), identifying surname start rows, and identifying indented rows that should adopt the surname of the line above. This is complex stuff, especially if you're trying to generalize!

![The whole page around the Mahoney's ad in the 1906 Upington Brooklyn City Directory: two columns of entries for Mahon, Mahoney and Mahony, framed by ads for the Franklin Trust Company, Turkish baths, a carpet cleaning works and Pittsburgh Plate Glass](img/upington-1906-ad-page.jpg)
![The same page, with highlighted lines from a segmentation pass marking full versus partial entries](img/upington-1906-page.jpg)
*The whole page, in case you want to see the glorious context and the other ads (left), and the same page after the segmentation pass (right).*

You can see that the OCR coming from the Internet Archive for this volume has missed a substantial number of semantically meaningful ditto marks ("), but fortunately this is recoverable with some clever parsing.

Original posts: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7504651803569934337/) · [Bluesky](https://bsky.app/profile/hadro.bsky.social/post/3mvdz44rjlc2n)

## September 22: The hard part isn't the OCR

![A page from the 1948 National Directory of Morticians: three columns, with an advertisement cutting across columns 2 and 3 part-way down the page](img/morticians-1948-page.jpg)

With recent advances in VLM OCR models ushering in an OCR renaissance of sorts, it's time to once again laugh/cry at the fact that many of the hardest challenges for OCR with historical cultural heritage materials are actually challenges of layout recognition and segmentation, which are often harder to solve than the OCR part of the task itself.

In 2013, you certainly could have OCRed this first example page (from the utterly fascinating 1948 National Directory of Morticians) just fine — but would the word order be usable? Even now, it's not simple! That one ad box midway through the page that cuts across the two right columns is a beast.

And once you get into tight multi-column pages of city directories, phone books, and more? With indents and ditto marks and ads that cut across columns, vertical ads, etc.? Yowza.

And add on top of that the substantial body of materials that stem from a seemingly sketchy 1950s microfilm process.

Still, it's a fun set of problems to work on!

![An essentially impossible to read microfilm image of the title page of a 1913 Trow business directory for Manhattan and the Bronx, underexposed to the point of being nearly illegible](img/trow-1913-microfilm.jpg)

If I had a time machine, after I finished all the moral imperative work etc. etc., I would go back to the 1930s–1950s and figure out how to be a fly on the wall for all the conversations about microfilming library collections, to try and grok how it all went down.

Original posts: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7508000552627216384/) · [Bluesky](https://bsky.app/profile/hadro.bsky.social/post/3mw2gy6vel226) · [the microfilm one](https://bsky.app/profile/hadro.bsky.social/post/3mw4c2n3ges2v)

## October 21: It's coming together

![A data validation tool built with Datasette, showing structured data extracted from NYC city directories](img/datasette-validation.jpg)

It's coming together! More info on this personal project coming soon, but here's a look at a quick data validation tool I've built using [Datasette](https://datasette.io/).

For the overall project, I've worked with a partner org to fine-tune a model to parse city directories ~1786–1925, and devised a set of scripts to handle most if not all of the complexity of line wraps, surnames inherited via indents and ditto marks, small font glyph indicators, and lots more.

Another fun fact is that I used the very new LightOnOCR-3 to re-OCR some of the most unusable microfilm OCR on the Internet Archive — it worked fabulously well!

[Original post](https://www.linkedin.com/feed/update/urn:li:activity:7518656591387287552/)

## October 30: Ferry masters, and the errant dot

![A yellow box over an indented line of an 18th-century city directory, showing a misprinted dot that causes parsing errors](img/printed-dot.jpg)

![The data validation tool showing a search for rows with the word “ferry” in the occupation column](img/ferry-masters.jpg)

There are just some printing errors that are going to mess up your data, and that's ok.

No OCR engine or python script is going to be able to figure out that the misprinted bullet in the second line in the first image is an errant dot, and as a result it's messing up my scripts that account for indented lines and pull them up to join their predecessors. (I guess running each line through a VLM or decision model could do this, but that's not feasible.) You can see the attempted data extraction in the first line of the next screenshot, but without the data from the preceding entry line it doesn't parse correctly.

Anyway, we can't fix everything!

Happy Friday, and enjoy this snapshot of a few of the >400 ferry masters and ferry pilots I've found among the 4.5 million rows of city directory data I've parsed.

[Original post](https://www.linkedin.com/feed/update/urn:li:activity:7521922987537788931/)

## November 2: An address tracer, and 1 Hanson Place

![A proof-of-concept address tracer listing the residents of 1 Hanson Place, Brooklyn, found in 5 million lines of city directory data](img/address-tracer-hanson-place.jpg)

For the city directory data personal project I'm working on, I've now got an address tracer tool that can take an NYC address and show you the various residents over time found among 5 million lines of parsed city directory entries, from 1786–1925.

The address here, 1 Hanson Place, was the tallest building in Brooklyn from 1929 to 2009! I chose it as a test case because all of the residents in my data lived or worked at that address before the now-famous Williamsburgh Savings Bank Tower was ever built.

![The Williamsburgh Savings Bank Tower at 1 Hanson Place, Brooklyn: a tall stone tower with a clock and a dome at the top, against a clear blue sky](img/williamsburgh-savings-bank-tower.jpg)
*The Williamsburgh Savings Bank Tower. Photo by Gryffindor, cropped by Beyond My Ken, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Williamsburgh_Savings_Bank_Tower_9128_crop.JPG).*

[Original post](https://www.linkedin.com/feed/update/urn:li:activity:7522859741468037120/)

## November 11: Maps next?

Resharing Jonathan Manton's Allmaps demonstration at Yale Library, which lays a century of georeferenced New Haven maps over today's streets: this is so, so cool, and I can't wait to play with it using the city directory data we'll be releasing in the coming weeks!

[Original post](https://www.linkedin.com/feed/update/urn:li:activity:7526300298319949825/)

## November 15: Search where you're standing

![462 Court St. in Brooklyn, now a Thai restaurant](img/462-court-st.jpg)

![The address finder prototype on a phone, with a big button that says “Search where I'm standing”](img/finder-mobile-search.jpg)
![The prototype showing an OpenStreetMap snippet of the location](img/finder-mobile-map.jpg)
![The prototype's listings of the people who lived and worked at 462 Court St. from 1875 through 1922, each with an image of its entry from the city directory](img/finder-mobile-listings.jpg)

I'm working on a prototype interface that lets you see who lived or worked at any given address in NYC, pulling on NYC city directory data 1786–1922.

The mobile interface lets you search for your location, uses open NYC geodata, and then searches our historical city directory address data for matches.

This example is for 462 Court St. in Brooklyn, which is currently a Thai restaurant on the ground floor. But from 1875 into the mid-twentieth century, it was a bakery, with families of bakers living above it.

The tool needs more work, in part because many streets were renamed or renumbered, and they don't match current geocoding. But in this instance, Court St. was renumbered just before the data we have, and the addresses are consistent post 1875.

[Original post](https://www.linkedin.com/feed/update/urn:li:activity:7527805048865734656/)

## December 2: Gothic Alley

![An animation of Sanborn maps from 1887 to 1950 showing where Gothic Alley stood in Brooklyn, near the Manhattan and Brooklyn Bridge entrances](img/gothic-alley-sanborn.gif)

![Snippets of the same Sanborn maps, 1887–1950, side by side](img/gothic-alley-contact-sheet.jpg)

![The forthcoming NYC Directory Address and Resident Finder, searching for people at 3 Gothic Alley in Brooklyn](img/gothic-alley-finder.jpg)
![The Finder tracing one resident, Henry Beckett, a locksmith who lived at 3 Gothic Alley and worked and lived at other addresses from 1847 to 1857](img/gothic-alley-beckett.jpg)

Gothic Alley no longer exists in Brooklyn — it was a 12-foot wide alley between Adams and Pearl streets. It sat right between what are now the entrances to the Brooklyn and Manhattan bridges. We can see from the Sanborn maps hosted at the Library of Congress that Gothic Alley persisted into the 20th century, though by 1950 the entire block where it stood had been razed, when the Adams Street approach to the Brooklyn Bridge was massively widened.

But our collective city memory is not lost — we have records of the folks who lived there! Using the 15 million lines of NYC city directory data I've extracted from 1786–1923, we find dozens of records of the many residents of 1, 2, and 3 Gothic Alley, including painters, book dealers, locksmiths, laborers, and many others.

Some screenshots here of a prototype tool coming out soon that lets people find the recorded residents at a given address, or trace a single resident across addresses throughout the city directory records.

Lots more work to be done to make this a production tool for librarians, archivists, genealogists, and many others, but I'm so excited about the possibility space!

Original posts: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533686626271821825/) · [Bluesky](https://bsky.app/profile/hadro.bsky.social/post/3n3oxm6yj3s2a)

## December 3: City directory fan fiction

<video src="img/commutes-brooklyn-heights-1910.mp4" poster="img/commutes-brooklyn-heights-1910-poster.jpg" muted playsinline controls aria-label="Dots moving between home and work addresses in Brooklyn Heights and Lower Manhattan, over warped Sanborn maps from around 1910, along the ferry lines, the bridges and the IRT subway"></video>

Historical city directories are fun because many entries have both a work address and a home address. Once you've extracted the entries into structured data, then with a little bit of map warping and digging into the details about the ferry line history, we can imagine what the daily commuting rhythm looked like in 1910, like in this example scoped to Brooklyn Heights.

To be totally clear, this particular viz is basically city directory fan fiction: the movement is just guessing at how people might have done commutes via ferry, bridge, IRT subway, etc purely based on distance.

But the starting point (home address) and ending point (work address) are 100% real, and are part of the city directory dataset I'll be releasing as part of a personal project in early 2027. Stay tuned!

Original posts: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7534259160859947008/) · [Bluesky](https://bsky.app/profile/hadro.bsky.social/post/3n3qhknnj7k24)

---

## What's next

The [Address and Resident Finder](https://huggingface.co/spaces/NYUEngelberg/nyc-directory-address-and-resident-finder) is out now, and [Who Lived Here?](/blog/who-lived-here/) explains how it works. The full dataset, the fine-tuned model, and the pipeline code come in early 2027.
