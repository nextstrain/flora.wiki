The database consists of a number of tables in a relational-type format, however this relational mapping must be verified and maintained by us. Each pathogen will get a separate set of tables - i.e. this page defines the schema for a single pathogen. 


Each table is essentially a JSON. Sacra output should be essentially the pathogens & sequences tables concatenated into a single JSON. Not entirely clear how we populate the Geo / Reference / Authors tables, although clearly sacra is involved. The separation of tables is broadly to (a) avoid duplication and (b) the fields in pathogen / sequences should all be provided on initial data upload.


All values are strings unless specified otherwise. Missing data should always be `none` (??)


A note on geographical definitions: This is always difficult. http://www.gadm.org/ provides admin levels and polygons to use. What are the other options?


Please edit this page as necessary.

## Info table
* `hash` - the current state of the DB. Changes every time the DB changes.
* `name` - the name of the pathogen / DB

## Pathogen table (formally "virus")

* `strain`
* `accessions` -> array of values, each appearing as a key in the Sequences table
* `host`
* `host_age` (numeric)
* `date` (XXXX-XX-XX) sample collection date
* `isolate_ids` -> array (what are these? should they be here or just in sequences?)
* `lineage`
* `num_segments` (numeric) (and/or array of segment names?)
* `region` (perhaps not in this table)
* `country` (admin0)
* `division` (admin1)
* `admin2` - city / area smaller than admin1
* `lat/long`: ? I expect isolates to come with a GPS tag soon
* `public` (bool)
* `owner` -> single value. Appears in `owners` table. SHOULD THIS BE HERE OR PART OF THE SEQUENCE?

## Sequences table
* `accession`
* `locus`
* `passage_category`
* `submitting_lab`
* `isolate_id`
* `sequence`
* `initial_upload_date` - date of initial upload to gisaid/vipr/github/etc. I.e the first time this sequence was available for analysis. 
* `URL`

## References table


## Publication table
* pubmed_id
* URL
* authors
* Journal
* title
* date
* strains // accessions


Q: should there also be a link from virus / sequence to here?

Q: What should be the key here?


## Owners table
* `owner` -> array of github oAuth logins


## Geo table
* `value` -> polygon (shape file) or GPS co-ords
Note that the value must be more complex than in the pathogens table. E.g. for region it can be "Africa", and maybe country as well. (Perhaps region doesn't really exist, but countries get a region value here...). For division however, there will be collisions, so something like "USA//Vancouver" is needed (maybe even this isn't enough - maybe it needs to be "USA//WA//Vancouver", i.e. "Country//Division//Place"). 


## Dropped_sequences table
Replaces the ad-hoc specification currently in augur