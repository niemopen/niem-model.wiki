This page outlines the tools and products that must be updated and the other activities that occur when a NIEM release is published.

Contents:

- [NIEM Minor Version](#niem-minor-version)
- [NIEM Major Version](#niem-major-version)
- [New domain published in a version](#new-domain-published-in-a-version)

## NIEM Minor Version

### Update Content

- Update domains and domain code tables _(domains + Lead Developer)_
- Build a Core Supplement (if needed) to address Core issues and to publish updated Core code tables without changing the primary Core namespace _(Lead Developer)_

### Update Tools

- Update the [Schema Subset Generation Tool (SSGT)](https://tools.niem.gov/niemtools/home.iepd) to add the new release _(Lead Developer)_
- Update [Movement](https://beta.movement.niem.gov/#/) to replace the release _(Lead Developer)_
- Update the [Migration Tool](https://tools.niem.gov/niemtools/home.iepd) to add new mappings between the previous NIEM release and the new release _(Lead Developer)_ 
- Contact the WMA Portal team to update the list of available NIEM releases _(Lead Developer)_

### Post Package

- Post package to <https://release.niem.gov/niem> _(Lead Developer)_
  - Add version-specific redirects to target namespace URLs resolve to schemas
- Post package to <https://github.com/NIEM/NIEM-Releases> _(Lead Developer)_

### Update Websites

Update [niem.github.io](https://niem.github.io) _(Lead Developer)_

- Add / update the announcement banner on the [home page](https://niem.github.io)
- Update the [NIEM Releases](https://niem.github.io/niem-releases) page
- Update the [Release timeline diagram](https://niem.github.io/reference/artifacts/releases/core-supplement/) under Reference / Artifacts / Releases / Core-Supplement
- Update niem.github.io/model

Update [niemopen.org](https://niemopen.org) _(NIEM Management Office)_

_links below to be updated_

- Update the [Home page](https://www.niem.gov/) current release card on niem.gov
- Update the [History](https://www.niem.gov/about-niem/history) page on niem.gov
- Update the [Release timeline diagram](https://www.niem.gov/about-niem/niem-model) on niem.gov (Model Management section)
- Update the [Tools Catalog](https://www.niem.gov/tools-catalog) with the latest supported release versions
- Update the [Tools Catalog Submission Critiera](https://www.niem.gov/tools-catalog/tool-submission) with the latest supported release version

Update [Wikipedia](https://en.wikipedia.org/wiki/National_Information_Exchange_Model) _(NIEM Management Office)_

- Update the Status section
- Update the Release history section

---

## NIEM Major Version

Update the items listed above for a minor version, plus:

### Update Content

- Merge content from Core Supplements back into their primary namespaces _(Lead Developer)_
- Review Core-related issues _(NBAC Harmonization Workgroup)_
- Perform Core and cross-domain harmonization _(NBAC Harmonization Workgroup)_
- Update content to reflect new NDR rules as applicable _(NBAC and Lead Developer)_

### Update Specifications

- Update the [Naming and Design Rules (NDR) Specification](https://reference.niem.gov/niem/specification/naming-and-design-rules/) with NIEM model architecture changes _(NTAC)_
- Update the [Model Package Description (MPD) Specification](https://reference.niem.gov/niem/specification/model-package-description/) with NIEM IEPD architecture changes _(NTAC)_
- Update the [Conformance Specification](https://reference.niem.gov/niem/specification/conformance/) to sync references to the new NIEM release and specification versions _(NTAC)_

### Update Tools

- Update [Conformance Testing Assistant (ConTesA)](https://tools.niem.gov/contesa/) to add the new NDR Schematron rules _(Lead Developer)_
- If applicable:
  - Update the [Schema Subset Generation Tool (SSGT)](https://tools.niem.gov/niemtools/home.iepd) to support architecture changes _(Lead Developer)_
  - Update [Movement](https://beta.movement.niem.gov/#/) to support architecture changes _(Lead Developer)_

### Update Websites

Update [niem.github.io](https://niem.github.io) _(Lead Developer)_

- Update IEPD examples in the Training section
- Update syntax information and examples in the Reference / Concepts section
- Update Oxygen snippets in the Reference / Tools section
- Update links and rules in the Reference / Specifications section

### Other

- Update the [Template IEPD](https://github.com/NIEM/Template-IEPD) repo to use the updated MPD specification and the new major release in the example schema and instance _(Lead Developer)_

---

## New domain published in a version

### Update Websites

Update [niem.gov](https://niem.gov) _(NIEM Management Office)_

- Update the [NIEM flower petal diagram](https://www.niem.gov/about-niem) (image of Core + domains)
- Create new domain word cloud diagram for the domain's community page on niem.gov _(Lead Developer)_
  - See an [example](https://www.niem.gov/communities/human-services) on the Human Services page under the "Explore HS model content" heading
- Add domain to [Communities](https://www.niem.gov/communities)
  - Add new card on the landing page 
  - Add new domain page

Contact the WMA Portal team to update the list of available NIEM domains _(Lead Developer)_
