
The following are the sources for the code tables that are maintained by the NIEM Business Architecture Committee (NBAC).  There are additional code tables that are managed and/or maintained by domains and are not included below.

## Important notices for Excel

If you use Excel as part of updating codes, please review the following:

### Importing CSVs

To correctly import international characters from a UTF-8 CSV file into Excel with the correct character encodings:

- Go to the "Data" tab and click "From Text/CSV"
- Select the file
- Change the "File Origin" field in the top left corner from "1252: Western European (Windows)" to "65001: Unicode (UTF-8)"

### Code column format

Change the code column format from "**General**" to "**Text**" for numeric codes.

Excel will strip leading zeroes, drop decimal values, and other adjust values if the field type is left as "General"

## Bureau of Labor Statistics (BLS) 

**Occupation codes**

NIEM contains separate code sets corresponding to the SOC's major, minor, broad, and detailed occupation groups.  These can be found in a spreadsheet.  Major updates are made approximately every 10 years.  Minor updates may be made periodically.

- Go to the "Standard Occupational Classification" page at https://www.bls.gov/soc/
- Go to the latest Standard Occupational Classification System ("2018 SOC System")
- Go to "2018 SOC Downloadable Materials"
- Download [2018 SOC Definitions (XSLX)](https://www.bls.gov/soc/2018/soc_2018_definitions.xlsx)
- Check the update information at the top
  - Latest update checked for NIEM 6.0: `November 2017 (for reference year January 2018 - Updated April 15, 2020)`

**Education level codes**

NIEM uses the descriptive text at https://www.bls.gov/emp/documentation/definitions.htm#education for education level codes.  

This text is split into NIEM code and definition fields, using the first period and space as the delimiter.

Example:

- BLS text: Doctoral or professional degree. Completion of a doctoral degree (Ph.D.) or professional degree usually requires at least 3 years of full-time academic work beyond a bachelor's degree.
- NIEM code: Doctoral or professional degree
- NIEM definition: Completion of a doctoral degree (Ph.D.) or professional degree usually requires at least 3 years of full-time academic work beyond a bachelor's degree.

## Canada Post

Canada Post Addressing Guidelines

English and French versions of the code sets are now listed on separate language-specific pages:

- https://www.canadapost-postescanada.ca/cpc/en/support/articles/addressing-guidelines/symbols-and-abbreviations.page?
- https://www.canadapost-postescanada.ca/scp/fr/soutien/sujet/directives-adressage/symboles-et-abreviations.page?

See the section "Symbols and Abbreviations Recognized by Canada Post" on each page for the code sets

## Commodity codes

Standard Classification of Transported Goods (SCTG) Commodity Code List

https://bhs.econ.census.gov/bhsphpext/brdsearch/scs_code.html

- Search Google for "sctg commodity codes"
- See if the Bureau for Transportation Statistics has something more recent than the [2017 CFS - Commodity Code (SCTG) Manual](https://www.bts.gov/surveys/commodity-flow-survey/2017-cfs-commodity-code-sctg-manual)

Note: Check the PDF manual for the version.  The HTML file will be much easier to parse.

## DEA Controlled Substances

US Department of Justice (DOJ) Drug Enforcement Agency (DEA) Diversion Control Division

https://www.deadiversion.usdoj.gov/schedules/

**Class Schedule Codes**

- Click on [Definition of Controlled Substance Schedules](https://www.deadiversion.usdoj.gov/schedules/#define) 

**Drug Category Codes**

- *Could not find the list on the DEA site*

**Drug Codes**

- Click on "Controlled Substance Code Number" under the "Controlled Substances" column
- Copy/paste from PDF to Excel.
- Note: Multi-line PDF definitions will paste into separate rows and will need to be adjusted

## FIPS US state and county codes

US Census Bureau Federal Information Processing Series (FIPS)

https://www.census.gov/programs-surveys/geography/geographies/reference-files.html

- Go to the [US Census Bureau home page](https://www.census.gov/)
- Go to [Surveys and Programs](https://www.census.gov/programs-surveys.html)
- Go to [Geography Program](https://www.census.gov/programs-surveys/geography.html) - page 2 of program list
- Go to [Reference Files - view more](https://www.census.gov/geographies/reference-files.html)
- Starting with the current year, work backwards looking for the most recent update of "YYYY ... FIPS Codes"
- Download both spreadsheets to get the state and the county codes

*NIEM 6.0 last updated to the 2022 Population Estimates FIPS Codes, Internet Release Date August 2023*

**State codes**

- From the [2022 Census Bureau Region and Division Codes and State FIPS Codes](https://www2.census.gov/programs-surveys/popest/geographies/2022/state-geocodes-v2022.xlsx) download file (state-geocodes-v2022.xlsx)
- Filter out "00" values from the "State (FIPS)" column
- Use the "State (FIPS)" column as the code and the "Name" column as the Definition

**County codes**

- From the [2022 State, County, Minor Civil Division, and Incorporated Place FIPS Codes](https://www2.census.gov/programs-surveys/popest/geographies/2022/all-geocodes-v2022.xlsx) download file (all-geocodes-v2022.xlsx)
- Filter on Summary Level "050" for county codes
- Concatenate the 2-digit State FIPS Code with the 3-digit County FIPS Code to get the unique 5-digit county code for NIEM 

## GENC codes

Geopolitical Entities, Names, and Codes

- Find the latest sets at [GENC Standard Content Baselines](https://nsgreg.nga.mil/genc/contentBaseline.jsp?authority=GENC)
- Find the latest published set (e.g., 3-12) under the correct section

**Notes:**

- 3-12 errors: The XML for the last published set (3-12) and the <current> codes have missing fields (char3Code, char2Code, numericCode, name, shortName, fullName) and incorrect character encodings, making this format temporarily unusable for updated the NIEM code sets.  The 3-11 version did not have these errors.
  - Work-around: Copy table data from https://nsgreg.nga.mil/registries/browse/results.jsp?registryType=genc.  Set the As-of Date to the date the standard was published. 
- Do not include codes that are marked as "Exclusion" in the GENC sets.

**Country codes**

- From the geo-political section, get the data for the 3-character, 2-character, and numeric codes

**Country division codes, e.g., international states**

- From the geo-division section, get the data for the 6-character codes

## Hazmat codes

US Department of Transportation
Pipeline and Hazardous Materials Safety Administration

PHMSA's Online CFR (oCFR)<br/>
https://www.phmsa.dot.gov/standards-rulemaking/hazmat/phmsas-online-cfr-ocfr

- Go to oCFR Tool (under "Related Links" from left sidebar)
- Go to tab "Table of Hazardous Materials and Appendices" at top of page
- Click "Download Hazmat Table" at bottom of search form

## HL7 religion codes

- Code table at https://build.fhir.org/ig/HL7/UTG/CodeSystem-v3-ReligiousAffiliation.html, or search for "hl7 religion codes"

## ISO 3166-1 country codes

https://www.iso.org/iso-3166-country-codes.html

Country codes are free to use but the csv, xml, and xls formats are only available via a paid subscription.

- Click on the "Online Browsing Platform"
- Change "Results per page" in the top right corner to 300
- Copy the table

Note: From the ISO 3166 landing page, click on "archive of changes to the standard" to get to pdfs or other files describing published updates to ISO 3166:1 and ISO 3166:2.  These likely won't be very suitable for actual code updates, but may be helpful to review.

## ISO 4217 currency codes

https://www.iso.org/iso-4217-currency-codes.html

- Click on "Access ISO 4217:
- Download the spreadsheet or XML file
- Remove blank rows ("No universal currency")
- Remove duplicates

Note: The publish date in the spreadsheet may be more recent than the release date on the website.

## ISO 639-3 language codes

https://iso639-3.sil.org/

- From the top menu bar, hover over "Code Tables" drop-down
- Click on "Download Tables" in the footer
- Go to the "Complete Set of Tables" section
- Download the UTF-8 version

Notes: The release date is in the download filename.

## ISO 639-5 language family codes

The Library of Congress
Network Development and MARC Standards Office

https://www.loc.gov/standards/iso639-5/index.html

- Click on the "ISO 639-5 Code List" link on the right
- Note: From the ISO 639-5 home page, click on the "ISO 639-5 Change Notice" link on the right to see if changes have been made since the last update.

## NCES CIP codes

National Center for Education Statistics (NCES) Classification of Instructional Programs (CIP)

NIEM uses the 2-digit high-level CIP codes.

- Go to https://nces.ed.gov/ipeds/cipcode/resources.aspx?y=56
- Under Resources, go to the Download section
- Download the `CIPCode 2020` spreadsheet

## OCCS facility codes

Founded in 1948, CSI is a national association of almost 7,000 experts in building construction and the materials used therein.

https://www.csiresources.org/standards/omniclass

- Download "Table 11 - Construction Entities by Function"

## Standard Occupational Classification (SOC) System codes

https://www.bls.gov/soc/

- Go to the most recent "SOC System" link
- Go to "YYYY SOC Downloadable Materials"
- Click on "YYYY SOC Structure (XLSX)"
- Filter to remove blanks on each code column to get the appropriate group of codes

## UNECE Recommendation 20

Codes for Units of Measure used in International Trade

https://www.unece.org/cefact/codesfortrade/codes_index.html

- Download zip file under "Codes for Trade" / "Codes for Units of Measurement used in International Trade"

*The zip file will contain all versions of the unit of measure codes; links from other pages tend to point to revision 7e (2010).*

## USPS codes

Publication 28, Postal Addressing Standards

https://pe.usps.com/text/pub28/28apb.htm

- See Appendix B for state codes and directionals
- See Appendix C for street suffixes

## xCard

xCard: vCard XML Representation

Internet Engineering Task Force (IETF) RFC 6351

https://tools.ietf.org/html/rfc6351

- Go to Appendix A: Relax NG Schema
- Go to Section 6: Properties, # 6.4.1: property-tel values for codes
