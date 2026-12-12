# Split files manifest, lipskis-case-archive

Six files exceeded the 100 MB per file limit and were split into 20 MB parts before upload. Rejoin by concatenating the parts in numeric order (cat part-* > original name).

1. round-12-back-rooms/lane-cl-metadata-document-back-rooms/evidence/cdx-wcia.com.txt (parts in cdx-wcia.com.txt.parts/)
2. round-12-back-rooms/lane-cl-metadata-document-back-rooms/evidence/cdx-legacy.com.txt (parts in cdx-legacy.com.txt.parts/)
3. round-12-back-rooms/lane-cl-metadata-document-back-rooms/evidence/cdx-anchor.fm.txt (parts in cdx-anchor.fm.txt.parts/)
4. round-12-back-rooms/lane-cl-metadata-document-back-rooms/evidence/cdx-sj-r.com.txt (parts in cdx-sj-r.com.txt.parts/)
5. round-12-back-rooms/lane-cl-metadata-document-back-rooms/evidence/cdx-open.spotify.com.txt (parts in cdx-open.spotify.com.txt.parts/)
6. audio-sweep/media/best-damn-podcast-casey-rae-interview-2025-04-26.m4a (parts in the .m4a.parts/ folder beside it)

Excluded from this archive as machine tooling, not evidence: OCR python environments (ocrvenv), node_modules, and python caches in the local working folder. The sealed tipster material is not in this repository; it lives only in tipsters-confidential.

Second split pass (Dec 10, 2026): every remaining file over 15 MB was also split into 15 MB parts in a .parts folder beside its original location, same rejoin rule (cat part-* > original name). This covers the large podcast audio and video captures in audio-sweep/media, the capture-pass bulk folders, lane-a podcast audio, round-6 podcast audio, the CLA audit zip in capture-pass bulk-b, and the cdx-data.illinois.gov.txt index dump.


Round 14 addition (December 10, 2026): the round-14-new-evidence folder was added to this archive. 322 files of the Lane B index retry stream were held back as an open stream, and six working files were held back under the standing scrub rule; both sets remain in the local case file only. Six Round 14 files exceeded 15 MB and were split into 15 MB parts in .parts folders beside their original locations, each with its own SPLIT-MANIFEST.md, same rejoin rule (cat part-* > original name):
- round-14-new-evidence/lane-i-audit-groups1-3/g2-01-episode-55-audio.m4a (4 parts)
- round-14-new-evidence/lane-i-audit-groups1-3/g3-130-cla-audit-production.zip (4 parts)
- round-14-new-evidence/lane-j-audit-groups4-7/g5-68-noaa-ghcn-daily-usw00093822.csv (2 parts)
- round-14-new-evidence/lane-j-audit-groups4-7/g4-01-episode-55-audio.m4a (4 parts)
- round-14-new-evidence/lane-j-audit-groups4-7/g5-70-episode-102-audio.m4a (2 parts)
- round-14-new-evidence/lane-j-audit-groups4-7/g6-35-cdx-giglio-bradylist.com.txt (2 parts)


Full transfer addition (December 10, 2026): on Terry's direct order, the entire remaining local case file was transferred into this archive and verified, and the local copies were then removed. This pass added the Round 14 Lane B index retry stream (held back in the earlier pass as an open stream), the Round 15 device pass complete (including the NamUs screenshot proof set and the browser captures ingested on December 10, 2026), the December 10, 2026 Sheriff FOIA answers, the State Journal Register article as received from the paper, the approach emails and their send log, the PAC review packet, the quarantine folder, and the case-database project files. Two more files were split into 15 MB parts in .parts folders beside their original locations, each with its own SPLIT-MANIFEST.md, same rejoin rule (cat part-* > original name):
- case-database/data/public-export.db (2 parts)
- case-database/state-layer/map/SHR76_25a.csv (24 parts)

Six Round 14 working files that carry a protected name were added as redacted copies (the name replaced with the word tipster); their originals live only in the private tipsters-confidential repository. The working database file itself (case-database/data/case.db) is not in this archive: it is the TRACE system database and is held in the atlasgatepublishing/trace repository as a split snapshot under data/case.db.parts. Machine tooling (the OCR python environment, node_modules, python caches) remains excluded from this archive as before, as documented above.

Correction (December 10, 2026): the Illinois State Archives request in the approach batch belongs to the Christian County 708 Board matter, not to this case. That draft and its contact capture were moved out of lipskis-case/ into the christian-county-708-board/ folder of this repository the same day, under the one folder per investigation rule. The other five approach emails and the batch send log remain in lipskis-case/approach-emails-2026-12-10/.
