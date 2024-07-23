More [detailed explanations below](https://github.com/OpenGreekAndLatin/First1KGreek/wiki/Suggested-Header-Template#additional-information).

## Mandatory information:

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="http://www.stoa.org/epidoc/schema/latest/tei-epidoc.rng" schematypens="http://relaxng.org/ns/structure/1.0"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">

<teiHeader xml:lang="eng">
<fileDesc>
<titleStmt> 

                <title></title> <!--xml:lang attribute as needed; use print page title-->
                <author></author> <!--xml:lang attribute as needed; canonical-->
                <editor></editor> <!--use role attribute for translator; expand initials-->
              
                <sponsor></sponsor> <!--preferred but not required; use when funding is informal-->
                <funder></funder> <!--not required-->

                <respStmt> <!--(example for OGL work: may be modified as needed)-->
                    <resp>Published original versions of the electronic texts</resp>
                    <orgName ref="https://www.opengreekandlatin.org">Open Greek and Latin</orgName>
                    <persName role="principal">Gregory Crane</persName>
                    <persName role="principal">Leonard Muellner</persName>
                    <persName role="principal">Bruce Robertson</persName>
                    </respStmt>
                    <respStmt> repeat as necessary
                        <persName></persName>
                        <orgName></orgName>
                        <resp></resp> <!--limited vocabulary-->
                    </respStmt>
                    ....
               </titleStmt>

            <publicationStmt>
                <authority></authority>
                <idno type="filename"></idno> <!--use xml file name-->
                <pubPlace></pubPlace>
                <availability>
                <licence target="https://creativecommons.org/licenses/by-sa/4.0/">Available under a Creative Commons Attribution-ShareAlike 4.0 International License</licence>
                </availability>
            </publicationStmt>

            <sourceDesc>
                <biblStruct>
                    <monogr>
                        <title></title> <!--print edition title (if applicable); xml:lang attribute as needed-->
                        <author></author> <!--xml:lang attribute as needed; canonical-->
                        <editor></editor> <!--role="translator" attribute as needed; expand initials-->
                        <imprint>
                        <publisher></publisher>
                        <pubPlace></pubPlace>
                        <date></date> <!--use type="printing" attribute post-1922-->
                        </imprint>
                        <biblScope unit="volume"></biblScope> <!--as needed-->
                    </monogr>
                          <series> <!--as needed-->
                              <title></title>
                          </series>
                 <ref target="https://..."></ref> <!--Internet Archive preferred-->
                </biblStruct>
            </sourceDesc>
        </fileDesc>
        
<encodingDesc>

<editorialDecl> <!--note: the editorial declaration should be used whenever possible to describe markup practices; these are some sample elements and yours may vary; free text in a <p> tag also allowed-->
<quotation marks="none"/> 
<normalization> 
  <p></p> <!--(example: Notes are not included. Language modernized.)-->
</normalization>
<correction>
<p></p>  <!--(example: <correction method="silent" status="medium"><p>Perseus OCR in house AbbyyFR; single pass proofreading</p></correction>)-->
</correction> 
</editorialDecl>

 <p>The following text is encoded in accordance with EpiDoc standards and with the CTS/CITE Architecture</p>
            
<refsDecl n="CTS">
   <cRefPattern matchPattern="(\w+)" n="chapter" replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div/tei:div[@n='$1'])">
     <p>This pointer pattern extracts chapter.</p>
   </cRefPattern>
</refsDecl>
</encodingDesc>

        <profileDesc>
            <langUsage> <!--modify as needed; primary language first; only one required-->
                <language ident="eng">English</language>
                <language ident="grc">Greek</language>
            </langUsage>
        </profileDesc>

        <revisionDesc>
            <change when="" who=""></change> <!--date in format YYYY-MM-DD; who is name or handle in desired format; change should be descriptive but succinct-->
        </revisionDesc>
    </teiHeader>
````

## Additional information
### Canonical names 
     
These can be found by consulting the [Perseus Catalog](https://catalog.perseus.org). If not found via search, please [open an issue](https://github.com/PerseusDL/catalog_data/issues).

### Credit and `<resp>` roles

In the `<respStmt>`, the `<resp>` should employ [regularized language](https://github.com/OpenGreekAndLatin/First1KGreek/wiki/Responsibility-roles-and-credit) when possible.

### Reference target

This should be page level whenever possible. 
Such as `<ref target="https://archive.org/details/in.ernet.dli.2015.515629/page/117/mode/2up">Internet Archive</ref>`

### References Declaration

This will be particular to each file. It is suggested that a work with a similar structure form the basis for others.

Here is a sample three level refsDecl:
````
<refsDecl n="CTS">
<cRefPattern n="section" matchPattern="(\w+).(\w+).(\w+)" replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div/tei:div[@n='']/tei:div[@n='']/tei:div[@n=''])">
<p>This pointer pattern extracts book and chapter and section.</p>
</cRefPattern>
<cRefPattern n="chapter" matchPattern="(\w+).(\w+)" replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div/tei:div[@n='']/tei:div[@n=''])">
<p>This pointer pattern extracts book and chapter.</p>
</cRefPattern>
<cRefPattern n="book" matchPattern="(\w+)" replacementPattern="#xpath(/tei:TEI/tei:text/tei:body/tei:div/tei:div[@n=''])">
<p>This pointer pattern extracts book.</p>
</cRefPattern>
</refsDecl>
````
The n attribute is mandatory and should employ lower case. refsDecls are ordered from smallest container to largest. section | chapter | book in this example.

More details:
See also suggested [template](https://docs.google.com/document/d/16fZThJUuTwJJKFiJgi1cLW0ONKeVnE3MdqMHVdCcmDM/edit?usp=sharing) for new OGL headers.
