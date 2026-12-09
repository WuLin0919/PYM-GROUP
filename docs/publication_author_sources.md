# Publication author data sources

- The 186 original records use the author order and full names in `source_data/publications/web_of_science_publications.xls`. Records without a DOI were matched by their exact title (case-insensitive).
- The two later additions, DOI `10.1016/j.tws.2026.115754` and `10.1016/j.apm.2026.117418`, use the publisher screenshots supplied with those additions, including the corresponding-author icons.
- DOI `10.1016/j.apm.2026.117456` was added from the publisher screenshot supplied on 2026-11-25: Haoyu Ma, Zhonglin Cui, and Yongmao Pei; Yongmao Pei is marked as corresponding author. The online date is 2026-11-20; volume 165 has an issue date of May 2027.
- DOI `10.1063/5.0359687` was added from the publisher screenshot supplied on 2026-12-09: Zhitao Zhou, Pengyu Zhao, Zewei Hou, and Yongmao Pei; Yongmao Pei is marked as corresponding author. The displayed publication date is 2026-11-30, with volume 129, issue 22, article 222702.
- Names are displayed as surname plus given-name initials. Hyphenated Chinese given names are treated as one name. Where the source supplies initials only, those initials are preserved.
- Corresponding authors are identified from the WoS Reprint Addresses field. The previously verified paper-level classification of Yongmao Pei is retained.
- In DOI `10.3390/ma19081613`, WoS abbreviates both Haitao Wang and Hongtao Wang as `Wang, HT`. The [publisher page](https://www.mdpi.com/1996-1944/19/8/1613) resolves this: Hongtao Wang (author 6) and Yongmao Pei are corresponding authors.
- Per the display preference confirmed on 2026-11-26, equal-contribution symbols and the top contribution legend are not displayed. Corresponding-author daggers and the existing authorship badges remain visible.

`scripts/prepare_publication_authors.py` records the original import logic. It is a read-only patch generator requiring `xlrd` and `PyYAML`; it refuses to append authors to already populated records.
