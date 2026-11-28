# Boxerbook ID ↔ Wikidata

`boxerbook-wikidata.csv` maps every Boxerbook person that is linked to a Wikidata item:

| column | meaning |
|---|---|
| `boxerbook_id` | the permanent Boxerbook person ID (never reused or renumbered) |
| `wikidata_qid` | the Wikidata item of that person |
| `boxerbook_url` | `https://boxerbook.com/boxers/<id>`, which always resolves (301 to the current page; a merged ID redirects to the surviving one) |

A person can carry two Q-ids when Wikidata itself holds two items for the same boxer (they are not merged there yet).

The file is published so that the mapping stays available to the Wikidata community independently of Boxerbook
(see the property proposal https://www.wikidata.org/wiki/Wikidata:Property_proposal/Boxerbook_boxer_ID). It is
regenerated from the catalogue and updated here; the date of the last update is in the commit history.
It may be used freely, including to add or to deprecate Wikidata statements.
