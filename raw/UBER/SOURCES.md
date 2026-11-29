# UBER sources and gaps (migration to v7, 2026-11-29)

Fetch notes: sec.gov and IR pages 403 to scripts. Used data.sec.gov XBRL (xbrl/UBER_annual.json), WebFetch summaries of the Q3 10-Q and press-release copies, the IR-hosted Q3 prepared remarks PDF and the FactSet Q3 call transcript PDF (curl + PDFKit, stored as .txt in transcripts/).

Stored this session
- transcripts/2026-Q3-prepared-remarks.txt (verbatim, IR PDF, Nov 4 2026)
- transcripts/2026-Q3-call-transcript.txt (verbatim, FactSet corrected transcript, Nov 4 2026): https://s23.q4cdn.com/407969754/files/doc_events/2026/Nov/04/Uber-Q3-Earnings-Call-Transcript.pdf
- press-releases/2026-11-04_Q3-2026-results_EXTRACT.txt (labelled secondary extract)
- xbrl/UBER_annual.json

Gaps
- Q3 2026 press release and 10-Q: full text not retrieved (WebFetch truncated the 10-Q after Note 2). Notes on Delivery Hero financing, AV commitments, legal reserves and remaining authorization (CFO said ~$15B) not read directly.
- Delivery Hero final offer result (87.13% by Nov 24) taken from Yahoo/TradingView/TipRanks syndications of the Uber release; the split between shares tendered and previously held is not stated in what I read. The 8-K itself was not read.
- Waymo "operate independently in key US markets such as Austin and Atlanta from January 2028": Simply Wall St (Jul 25, 2026) reporting; not located in an Uber filing.
- Form 4s: read from the SecForm4 aggregator (first page only), not the XML (www.sec.gov blocked to scripts). The Nov 4 CNBC interview was read via a Stocktwits write-up, not the video.
- Cause of the Nov 19-20 drop to $63.48 not identified in any source.
- Invested capital not rebuilt for Q3 2026 (FY2025 figure carried). Q1 2026 segment split of bookings is an author estimate (Q1 release in raw/ gives total only).
- Appearances: no conference transcript found for Sep 7 - Nov 29 beyond the Q3 call and the Nov 4 CNBC interview.
