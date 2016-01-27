Welcome to the git-lit wiki!

We'll add more structure to this later, but for now it's just a single page to record various interesting/useful bits of information.

- [Developer Tips](#developer-tips)
- [Corpus Statistics](#corpus-statistics)
- [File Naming Conventions](#file-naming-conventions)

## Developer Tips ##

Quickstart
```
git clone git@github.com:Git-Lit/git-lit.git
cd git-lit
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
```

If use MacPorts and get a complaint about an old version of the `libxml2` dynamic library when importing `lxml`, using the following command may help:

`export DYLD_LIBRARY_PATH=/opt/local/lib`

This, however, can break other things (like `git`), so a better solution is to preface commands that need it with the definition, e.g.

`DYLD_LIBRARY_PATH=/opt/local/lib python stats.py -r data`

## Corpus Statistics ##
(move highlights to main readme)

- 49,455 editions, comprising 65,235 volumes
- 43,404 single volume editions
- 7,149 multi-volume editions with 21,831 volumes total
- 28 languages (but overwhelmingly English, of course)
- 25,572 personal authors
- 810 corporate authors
- 6,766 editions with no author listed
- 329 authors with 10 or more editions represented
- Most pages in single volume - 1,884 - _Úplný místopisný slovník Královstvi Českého, etc._ (II. Část historická.-Místopisný slovník historický Království Českého. Sepsal A. Sedláčck.)
- Most volumes - 66 - _Dictionary of National Biography_. Edited by Leslie Stephen. vol. 1-21. (By Leslie Stephen and Sidney Lee.) vol. 22-26. By Sidney Lee. vol. 27-63. [With Supplementary volumes.]
- Most pages - 32,072 - also DNB (see above)
- Fewest pages - 4 (two instances + one with 5 pages)
- Best represented authors - 154 books Byron, 106 Sir Walter Scott, 103 Mrs. Henry Wood, all other less than 100
- 19,260 authors with only a single book, 3,471 authors with two books, 1,178 with three books, 547 with four, 309 with five, 489 with 6-10, 245 with 10-20 books, 84 with 20-50 books, and 7 authors with 50 more more books.


**Top languages**
```
eng	19250
und	18877
fre	3833
ger	3161
spa	769
ita	642
rus	582
mul	576
dut	551
hun	256
swe	244
dan	231
pol	175
por	75
lat	74
cze	58
gre	45
fin	19
scc	12
gle	5
ice	3
lit	3
rum	3
scr	3
bul	2
nno	2
slo	2
slv	2
```

**Top Authors**
```
Byron, George Gordon Byron, Baron, 1788-1824	154
Scott, Walter, Sir, 1771-1832	106
Wood, Henry, Mrs., 1814-1887.	103
Oliphant, Mrs. (Margaret), 1828-1897.	74
Dickens, Charles, 1812-1870	66
Shakespeare, William, 1564-1616	61
Marryat, Florence, 1837-1899.	58
Goldsmith, Oliver, 1730?-1774	55
Dryden, John, 1631-1700.	48
Ainsworth, William Harrison, 1805-1882.	47
Burns, Robert, 1759-1796	45
Payn, James, 1830-1898.	42
FENN, George Manville.	41
Norie, J. W. (John William), 1772-1843.	41
CAREY, Rosa Nouchette.	40
Marshall, Emma, 1830-1899	40
Riddell, J. H., Mrs., 1832-1906.	40
```

## File naming conventions

The zip files, as delivered from the British Library, live in the `data` directory (samples only) and the structure looks like:

```
data/000000037/000000037_0_1-42pgs__944211_dat.zip
data/000000196/000000196_0_1-164pgs__1031646_dat.zip
data/000000206/000000206_0_1-256pgs__594984_dat.zip
data/000000216/000000216_1_1-318pgs__632698_dat.zip
```

The file name format is:

`{book id}_{volume}_{version?}-{page count}pgs__{?unknown?}_dat.zip`

- `book id` is the Aleph system number (sysnum) of the catalog record for the original.  This is different from the sysnum associated with catalog record for the electronic resource created by the scanning.
- `volume` is 0 for single volume editions or 1-N for N volume editions
- `version` is always 1.  My guess is that it's to allow for rescans, but this should be confirmed with BL.
- `page count` is per volume
- `unknown` is ... ??? doesn't appear to be length or date

The zip file contains a `{book id}_metadata.xml` file at the top level which contains limited metadata in MODS format.  The OCR text is in the `ALTO` subdirectory in using one of the following naming schemes:

    ALTO/000000216_01_000001.xml
    ALTO/000000216_01_000002.xml
    
    ALTO/000000206_000001.xml
    ALTO/000000206_000002.xml
    ALTO/000000206_000003.xml

The first example is volume 1 of a multi-volume scan and the second is a single volume scan.