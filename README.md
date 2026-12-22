# SISSY Authors Atlas

**Open the atlas: https://atlas-science.github.io/SISSY_atlas/**

A map of the people of **SISSY, the International Workshop on Self-Improving System Integration**: a workshop on systems that join together, and learn to work together better, by themselves.

- Every circle is a person who wrote a paper or gave a talk at SISSY.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's SISSY papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

SISSY has its own organizers and programme committee, but it met together with bigger conferences
(its *hosts*). It began in 2014 with SASO in London, met with ICAC in 2015 and 2016 and with SASO in 2017; since 2018 it has met with ICAC and its successor ACSOS every year.

| Host | Conference | Years |
|---|---|---|
| SASO | IEEE International Conference on Self-Adaptive and Self-Organizing Systems | 2014, 2017 |
| ACSOS (ICAC) | IEEE International Conference on Autonomic Computing and Self-Organizing Systems (International Conference on Autonomic Computing until 2019) | 2015-2016, 2018-2026 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the SISSY galaxy
lies partly inside the galaxy of ACSOS (ICAC), as much as its share of the editions held there.

## What is inside

The papers and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own: the workshop's own proceedings, or its
  part of a book shared with other workshops (found by the pages of the book's table of contents).
- **Talks** (keynotes, tutorials, panels) and some papers come from the programme pages of
  the workshop and of its host. They are shown with a label and counted apart from the papers.
- **Not complete yet**: some keynotes and panels, and the sessions and session chairs of most years.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
