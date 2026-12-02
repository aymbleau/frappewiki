# MODIFICATIONS

This repository is an unaltered-history import of Frappe Wiki (frappe/wiki) (MIT) carrying a small number of changes
made for a private Frappe Cloud bench ("Wellness Studio OS"). This file is the visible notice
of modification required by the MIT licence (notice kept; modification noted for traceability). The licence of the whole work is unchanged (see `LICENSE`).

Branch: `version-3-frappe-cloud`. Base: upstream commit `333e42f5` (3.6.0).
Our changes are listed below with their dates; `git diff 333e42f5..version-3-frappe-cloud` shows them exactly.
No synchronisation with the upstream repository has been made since the base commit.

| Date | Commit | File | Change |
|---|---|---|---|
| 2026-12-02 | aa0f95bc | wiki/frappe_wiki/doctype/wiki_document/wiki_sqlite_search.py | Detects the Frappe major through `get_frappe_version()` because Dodock reports 5.x in `frappe.__version__` |

The version deployed for Wellness Studio OS is identified by the Git tag `wso-ref-2026-12-02`.
