I converted the following random-ish records that had different features:
- lb-201405278
- lb-20140730110
- lb-2019101721
- lb-2022060122
- lb-2023110601
- lb-2024060401
- lb-2026030501

Then I compared them to the original records in Comedi. The results are shown here. For these records, there is a duplicate one under FIN-CLARIN-DEV with prefix "dev" in addition to these with "aj-test" prefix. The difference is that the former are uploaded in the bulk conversion, these hand crafted with love.

One general thing I noticed is that Comedi shows some weird stuff for the records: if we look at distribution info / license link (and a couple of other elements too, e.g. copyrightInfo) there's 
> Not found: Documentation { "type": "Documentation", "value": [ "A link to the actual license" ] }
which is weird, because it shows up even if everything under there seems to be in sync with the profile, and nothing license-related id shown under the "the metadata record is not valid" list.

## lb-201405278 (MULCOLD)
Link to the converted record: https://clarino.uib.no/comedi/editor/aj-test-lb-201405278

This is maybe not a great record for the conversion demo (as e.g. the citation info is actually in the unstructured documentation (as it was in the original one), which I suppose is not a best practice. But it demoes e.g. what happens if we have more than one metadata creator and no resourceCreationInfo at all.



## lb-2019101721 (eduskunta-v1.5-dl)

Link to the converted record: https://clarino.uib.no/comedi/editor/aj-test-lb-2019101721

This illustrates that sometimes we have more than one revision, and that they sometimes _might_ be parseable into structured entries: here we have the following revision:
> 2019/11/29 Updated the licenses from Creative Commons to CLARIN PUB. 2019/11/19 Removed the Non-Commercial condition from the license information in order to reflect the terms and conditions available on the website of the Parliament of Finland.

Is this a normal pattern that could maybe be automatically split into multiple revision log entries, or should we just live with the fact that sometimes there are single revision log entries that are actually multiple revisions in a trenchcoat?

## lb-2022060122 (puhelahjat-test)
Link to the converted record: https://clarino.uib.no/comedi/editor/aj-test-lb-2022060122

This is a case where the source record has more than one license, so the conversion creates a record with no licenses so that it will surely be not valid and thus flagged for human attention.

## lb-2023110601 (xmas-gospel-tts-src)
Link to the converted record: https://clarino.uib.no/comedi/editor/aj-test-lb-2023110601

## lb-2024060401 (klk-fi-v2-1874-vrt)
Link to the converted record: https://clarino.uib.no/comedi/editor/aj-test-lb-2024060401

## lb-2026030501 (apvp-news-src)
Link to the converted record: https://clarino.uib.no/comedi/editor/aj-test-lb-2026030501

## lb-20140730110
Link to the converted record: https://clarino.uib.no/comedi/editor/aj-test-lb-20140730110

This is one of the relatively few with an actual funding project in the source data!

This one also has an attribution text in the source data. Sometimes they are citation instructions (like "Kunnas, Niina; Ritola, Veikka; Vikman, Jenna (forthcoming) Corpus of spoken Meänkieli." in lb-2022112921) that could go into the references section of a paper, but this is more of an acknowledgements section stuff: is it a problem that it's put there?

There's also a changelog under documentationUnstructured: is that a common format that we could maybe parse into metadata revision log entries automatically?