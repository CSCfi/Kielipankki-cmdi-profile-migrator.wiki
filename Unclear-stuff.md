There are some things that turned out to be unclear when implementing, listed below organized under headings depicting the tab-level elements. A common thing is that many restrictions on the number of elements have gotten stricter, meaning that we would need to either add metadata or drop something that was there earlier. When automatic conversion to a valid record is not possible without discarding or making up data, an element with TODO is added (these all should fail the validation, as there's e.g. just a surname for a person but the other fields are missing).

## identificationInfo

### resourceShortName

The definition says that there must be 0-1 shortnames, but the documentation string says that it could be repeated. The old profile allowed language attribute, this doesn't.
```
            <xs:element name="resourceShortName" cmd:ConceptLink="http://hdl.handle.net/11459/CCR_C-2544_3626545e-a21d-058c-ebfd-241c0464e7e5" minOccurs="0" maxOccurs="1" type="xs:string" cue:DisplayPriority="1">
              <xs:annotation>
                <xs:documentation>The short form (abbreviation, acronym etc.) used to identify the resource; the element can be repeated for the different language versions using the "lang" attribute to specify the language.</xs:documentation>
              </xs:annotation>
            </xs:element>
```
03.09: There should bem only one resourceShortName, ignore language codes in old data. Update:
<xs:documentation>The short form (abbreviation, acronym etc.) used to identify the resource.</xs:documentation>

### citationInfo
At least based on my sample of records for manual verification, it seems that it's rare to have actual citation instructions in attributionText, and instead they are often placed in unstructured documentation. It's somewhat challenging to reliably capture them from there, but do we want to e.g. generate portal citaiton instructions links?

Decision: Anni to identify records with existing citation instructions, either the automatic "...viittaus" or  free text in unstructuredDocumentation/attributionText. Records with citation instructions should get the generic links of the form https://www.kielipankki.fi/viittaus/?key=urn:nbn:fi:lb-2023062101&lang=en/fi Anni will discuss unclear cases with UH.

## distributionInfo

### distributionAccessMedium

There's a lot of "accessibleThroughInterface" records, including e.g. datasets available via Korp. It sounds like it would be Web Interface and API in the new scheme, but does this stand for all records? Currently I'm just making then "Web Interface".

There's also one record (https://clarino.uib.no/comedi/editor/lb-2019082801) that is "webExecutable" but can be downloaded from Zenodo: I made that into downloadable.

We have some records whose medium is hardDisk (e.g. https://clarino.uib.no/comedi/editor/lb-2016031703), CD-ROM or DVD-R (https://clarino.uib.no/comedi/editor/lb-20140730179). Those just go into the "other" bin now.

3.9.:
- Data on Roihu to be tagged as "Computing Environment" (was "Commandline") and with https://urn.fi/urn:nbn:fi:lb-202... (accessible via URN ) as Landing Page.
- If a dataset has many locations, we add that information to the description. There is no need for a separate attribute.

### availability
available-unrestrictedUse -> Available
available-restrictedUse -> Available
notAvailableThroughMetaShare -> ??? (Archived? Removed?)
underNegotiation -> Preliminary

(MM: notAvailable: use "Removed", except for existing corpora then use "Available")

Records that are "notAvailableThroughMetaShare" (not all corpora):
 - https://clarino.uib.no/comedi/editor/lb-20140730103
 - https://clarino.uib.no/comedi/editor/lb-20140730105
 - https://clarino.uib.no/comedi/editor/lb-20140730113
 - https://clarino.uib.no/comedi/editor/lb-20140730116
 - https://clarino.uib.no/comedi/editor/lb-20140730117
 - https://clarino.uib.no/comedi/editor/lb-20140730121
 - https://clarino.uib.no/comedi/editor/lb-20140730128
 - https://clarino.uib.no/comedi/editor/lb-2014073055
 - https://clarino.uib.no/comedi/editor/lb-2014073088
 - https://clarino.uib.no/comedi/editor/lb-2014073095
 - https://clarino.uib.no/comedi/editor/lb-2016110801

### licenseInfo
Help says "Information on licences for the resource; can be repeated to allow for different modes of access and restrictions of use (e.g. free for academic use, on-a-fee basis for commercial use, download of a sample for free use etc.)" but it can't really be repeated any more.

CC-licenses now have automatically inserted URLs to 4.0 licenses (except zero, which only has 1.0), is that ok? CLARIN licenses just get a TODO note.

The old profile allowed more than one license, while the new one requires exactly one. When the original data had multiple, just a TODO note is inserted.

3.9.: 
- All licenses links must be followed from ResourceDocumentationInfo (structured, unstructured) mostly URNs preceded by "Lisenssi" and/or "License". The laundry tags can be extracted from the title, also the language (mostly?) The links should always lead to our (kielipankki.fi) license pages. If not present, the whole LicenseInfo attribute is left blank.
- licenseInfo: allow for more than one element.


Execution location is not present in the new profile: do we just drop the data there?

3.9.: review list and either drop without replacement or replace with resourceProxy and/or distributionAccessMedium. 

Records with execution location (all records, not only corpora):
 - https://clarino.uib.no/comedi/editor/lb-201405274
 - https://clarino.uib.no/comedi/editor/lb-201405278
 - https://clarino.uib.no/comedi/editor/lb-2014073012
 - https://clarino.uib.no/comedi/editor/lb-2014073013
 - https://clarino.uib.no/comedi/editor/lb-2014073014
 - https://clarino.uib.no/comedi/editor/lb-20140730142
 - https://clarino.uib.no/comedi/editor/lb-20140730149
 - https://clarino.uib.no/comedi/editor/lb-2014073015
 - https://clarino.uib.no/comedi/editor/lb-20140730155
 - https://clarino.uib.no/comedi/editor/lb-2014073016
 - https://clarino.uib.no/comedi/editor/lb-20140730160
 - https://clarino.uib.no/comedi/editor/lb-2014073017
 - https://clarino.uib.no/comedi/editor/lb-20140730176
 - https://clarino.uib.no/comedi/editor/lb-20140730178
 - https://clarino.uib.no/comedi/editor/lb-2014073020
 - https://clarino.uib.no/comedi/editor/lb-2014073022
 - https://clarino.uib.no/comedi/editor/lb-2014073023
 - https://clarino.uib.no/comedi/editor/lb-2014073024
 - https://clarino.uib.no/comedi/editor/lb-2014073025
 - https://clarino.uib.no/comedi/editor/lb-2014073027
 - https://clarino.uib.no/comedi/editor/lb-2014073028
 - https://clarino.uib.no/comedi/editor/lb-2014073037
 - https://clarino.uib.no/comedi/editor/lb-201407304
 - https://clarino.uib.no/comedi/editor/lb-2014073040
 - https://clarino.uib.no/comedi/editor/lb-2014073042
 - https://clarino.uib.no/comedi/editor/lb-2014073053
 - https://clarino.uib.no/comedi/editor/lb-2014073056
 - https://clarino.uib.no/comedi/editor/lb-2014073057
 - https://clarino.uib.no/comedi/editor/lb-2014073058
 - https://clarino.uib.no/comedi/editor/lb-2014073059
 - https://clarino.uib.no/comedi/editor/lb-201407306
 - https://clarino.uib.no/comedi/editor/lb-2014073060
 - https://clarino.uib.no/comedi/editor/lb-2014073061
 - https://clarino.uib.no/comedi/editor/lb-2014073062
 - https://clarino.uib.no/comedi/editor/lb-2014073063
 - https://clarino.uib.no/comedi/editor/lb-2014073066
 - https://clarino.uib.no/comedi/editor/lb-2014073067
 - https://clarino.uib.no/comedi/editor/lb-2014073069
 - https://clarino.uib.no/comedi/editor/lb-2014073070
 - https://clarino.uib.no/comedi/editor/lb-2014073072
 - https://clarino.uib.no/comedi/editor/lb-2014073084
 - https://clarino.uib.no/comedi/editor/lb-2014090802
 - https://clarino.uib.no/comedi/editor/lb-2014100302
 - https://clarino.uib.no/comedi/editor/lb-201411261
 - https://clarino.uib.no/comedi/editor/lb-201411262
 - https://clarino.uib.no/comedi/editor/lb-201411263
 - https://clarino.uib.no/comedi/editor/lb-2015021301
 - https://clarino.uib.no/comedi/editor/lb-201508301
 - https://clarino.uib.no/comedi/editor/lb-2016011101
 - https://clarino.uib.no/comedi/editor/lb-2016042406
 - https://clarino.uib.no/comedi/editor/lb-2016042501
 - https://clarino.uib.no/comedi/editor/lb-2016042504
 - https://clarino.uib.no/comedi/editor/lb-2016042602
 - https://clarino.uib.no/comedi/editor/lb-2016042603
 - https://clarino.uib.no/comedi/editor/lb-2016042604
 - https://clarino.uib.no/comedi/editor/lb-2016042608
 - https://clarino.uib.no/comedi/editor/lb-2016042610
 - https://clarino.uib.no/comedi/editor/lb-2016042611
 - https://clarino.uib.no/comedi/editor/lb-2016042613
 - https://clarino.uib.no/comedi/editor/lb-2016042614
 - https://clarino.uib.no/comedi/editor/lb-2016042701
 - https://clarino.uib.no/comedi/editor/lb-2016042702
 - https://clarino.uib.no/comedi/editor/lb-2016042704
 - https://clarino.uib.no/comedi/editor/lb-2016050207
 - https://clarino.uib.no/comedi/editor/lb-2016050213
 - https://clarino.uib.no/comedi/editor/lb-2016050301
 - https://clarino.uib.no/comedi/editor/lb-2016050302
 - https://clarino.uib.no/comedi/editor/lb-2016050901
 - https://clarino.uib.no/comedi/editor/lb-2016090601
 - https://clarino.uib.no/comedi/editor/lb-2016102401
 - https://clarino.uib.no/comedi/editor/lb-2017030801
 - https://clarino.uib.no/comedi/editor/lb-2022020101

### rightholder role
RightholderOrganization requires "rightHolder" as the role, whereas rightholderPerson requires "rightholder": I suppose both of them should have the same capitalization?

3.9.: yes, use "rightHolder" and "rightHolderOrganization" and "rightHolderPerson" (if other elements are found: use "camelCase")

### copyrightInfo
We don't have data for the mandatory copyrightStatus in the source records, so those are just filled in with unknown status and "Copyright status not specified in original record." in the description text. Do we want to do something else to them?

3.9.: Default: "In Copyright" (check spelling)

## metadataInfo
Nearly half of our records (e.g. lb-2024102501) have more than one metadataCreator, whereas the new profile only allows a single metadata creator. Those need to be resolved manually (or the profile adjusted?). The old data does not have metadataCurators, so neither does the new data: I guess we want to specify some blanket set of curators and add them to all our records?

Interestingly, all other person/organizationInfo come with a role, but these don't: is that intentional?

3.9.: 
- MetadataCreator : remove Element. MetadataCurator: Make Person optional, add optional Affiliation, also add Organization
- During conversion: Replace all Creator/Curator fields with Organization: Mietta to give details. ("FIN-CLARIN"...)
- no role needed.

## validationInfo
This is not present in _any_ of our records, so I ignored it in the XSLT.

3.9.: +5

## resourceCreationInfo
Previously 0-1 creator person/organization are now 1-1, so many records require some loving. The new profile requires fundingProject, which we only have for a couple of our old records. Together these render most of our records not valid with the current conversion.

3.9.: creator person/organization needs to be 0...n (one is needed, but we don't know which one) fundingProject should be 0..n

## relationInfo
I played the relationInfo mapping somewhat by the ear. These cover most of the cases:
```
      <xsl:choose>
        <xsl:when test=". = 'IsVariantFormOf' or . = 'isVariantFormOf' or . = 'IsVariantOf'">IsVariantFormOf</xsl:when>
        <xsl:when test=". = 'IsOriginalFormOf'">IsOriginalFormOf</xsl:when>
        <xsl:when test=". = 'IsDerivedFrom' or . = 'isDerivedFrom'">IsDerivedFrom</xsl:when>
        <xsl:when test=". = 'IsSourceOf' or . = 'isSourceOf'">IsSourceOf</xsl:when>
        <xsl:when test=". = 'IsPreviousVersionOf' or . = 'isPreviousVersionOf'">IsPreviousVersionOf</xsl:when>
        <xsl:when test=". = 'IsNewVersionOf' or . = 'isNewVersionOf' or . = 'Is NewVersionOf'">IsNewVersionOf</xsl:when>
        <xsl:when test=". = 'IsPartOf' or . = 'isPartOf' or . = 'sub-corpus of' or . = 'subcorpus-of' or . = 'sub-corpora of'">IsPartOf</xsl:when>
        <xsl:when test=". = 'HasPart' or . = 'contains'">HasPart</xsl:when>
        <xsl:when test=". = 'IsContinuedBy'">IsContinuedBy</xsl:when>
        <xsl:when test=". = 'Continues'">Continues</xsl:when>
        <xsl:when test=". = 'IsCompiledBy'">IsCompiledBy</xsl:when>
        <xsl:when test=". = 'Compiles'">Compiles</xsl:when>
        <xsl:otherwise>Other</xsl:otherwise>
      </xsl:choose>
```
but there are some that go into the "other" category:
- HasMetadata
- IsMetadataFor

3.9.: mapping accepted. Martin to check "HasMetadata" and friend.

## misc
Two records have MdSelfLink starting with https(s)://, whereas all others are just urn:nbn:.... These are lb-2024121301 and lb-2025022201, do we want to un-http them?

3.9.: yes,please.