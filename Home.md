Welcome to the samara wiki!

##Mapping from samara grin scrape to [GAF2](http://geneontology.org/page/go-annotation-file-format-20)

Samara grin scrape first three lines (from https://github.com/jhpoelen/samara/releases/download/v0.1.2/grin-16k.tsv.gz):
```
taxon id	taxon name	descriptor id	descriptor name	descriptor definition	method id	method name	observed value	accession id	accession number	accession name
300359	Medicago sativa L. subsp. sativa	68104	Core subset (CORE)	In-vitro dry matter disappearance (ivdmd) expressed as a percent of the cultivar venal.  Higher than 100% suggests low digestibility & higher by-pass protein.	391002	ALFALFA.PROTBYPASS.93.VOLENEC	140	1140225	PI 162787	'PAMPA'
300359	Medicago sativa L. subsp. sativa	68102	Core subset (CORE)	Crude protein in the leaf.	490600	ALFALFA.1989.BARNES	29.4	1140225	PI 162787	'PAMPA'
```

Line three of the samara grin scrape would map to something like:

Column	| Content	| Required? | Cardinality	 | Example 
--- | --- | --- | --- | ---
1 | DB | required | 1 | GRIN (static)
2 | DB Object ID | required | 1 | 1140225
3 | DB Object Symbol | required | 1 | PAMPA
4 | Qualifier | optional | 0 or greater | ?? 
5 | GO ID | required | 1 | TO:0000598
6 | DB:Reference (```|```DB:Reference)	| required | 1 or greater | ```doi:10.1007/s001220051603|10.2135/cropsci1995.0011183x003500040042x``` from ```D.Z. Skinner. 1999. Non random chloroplast DNA hypervariability in Medicago sativa. Theor Appl Genet Theoretical and applied genetics; international journal of b.|D.H. Basigalup, D.K. Barnes, and R.E. Stucker. 1995. Development of a Core Collection for Perennial Medicago Plant Introductions. Crop Sci 35:1163-1168.``` using crossref
7 | Evidence Code | required | 1 | EXP (static)
8 | With (or) From | optional | 0 or greater | from_country(Argentina)
9 | Aspect | required | 1 | T (static)
10 | DB Object Name | optional | 0 or 1	 | PAMPA
11 | DB Object Synonym (```|```Synonym) | optional | 0 or greater | ```PI 162787```
12 | DB Object Type | required | 1 | germplasm
13 | Taxon(```|```taxon) | required | 1 or 2 | NCBITaxon:3879
14 | Date | required | 1 | 20160706 (date of accession? or date of record generation?)
15 | Assigned By | required | 1 | austinmeyer (assigned in accession or record creation?)
16 | Annotation Extension | optional | 0 or greater | has_phenotype_score(29.4)
17 | Gene Product Form ID | optional | 0 or 1 | ??
