# CPHPCA Authors Atlas

**Open the atlas: https://atlas-science.github.io/CPHPCA_atlas/**

A map of the people of **CPHPCA, the Workshop on Complex Problems over High Performance Computing Architectures**: a workshop on hard scientific tasks and on the fast machines, such as graphics processors, that solve them.

- Every circle is a person who took part in CPHPCA.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at CPHPCA.
Type a name or a word of a title in the search box.

## Where it meets

CPHPCA has its own organizers. Its first edition met with ARCS 2015, the second with CSE 2016 in Paris.

| Host | Conference | Years in this atlas |
|---|---|---|
| ARCS | International Conference on Architecture of Computing Systems | 2015 |
| CSE | IEEE International Conference on Computational Science and Engineering | 2016 |

## Where the data come from

- The papers come from the lists of the publisher (VDE Verlag) and the pages of the workshop. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the papers of 2016, and any later edition.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
