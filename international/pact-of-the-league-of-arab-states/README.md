# ميثاق جامعة الدول العربية

Reference text: an international instrument named by the Constitution (فقرة (ب) من مقدمة الدستور: لبنان عربي الهوية
والانتماء وهو عضو مؤسس وعامل في جامعة الدول العربية وملتزم مواثيقها). It is not this state's own legislation; it is
held here because the Constitution relies on it.

- Instrument: Pact of the League of Arab States, signed at Cairo on 22 March 1945 (8 Rabi' al-Thani 1364). The text
  is the Pact as amended by the Algiers Summit resolution 290 (17) of 23 March 2005, which amended the second
  paragraph of Article 6 and Article 7 and added a new Article 19 (Arab Parliament); the former Articles 19 and 20
  are now Articles 20 and 21.
- Text: the Arabic text in the official booklet of the League of Arab States, "الميثاق والنظام الداخلي لمجلس الجامعة"
  (2026 edition), <http://www.leagueofarabstates.net/ar/aboutlas/Documents/%D8%A7%D9%84%D9%85%D9%8A%D8%AB%D8%A7%D9%82%20%D9%88%D8%A7%D9%84%D9%86%D8%B8%D8%A7%D9%85%20%D8%A7%D9%84%D8%AF%D8%A7%D8%AE%D9%84%D9%8A%20%D9%84%D9%85%D8%AC%D9%84%D8%B3%20%D8%A7%D9%84%D8%AC%D8%A7%D9%85%D8%B9%D8%A9%202026.pdf>, PDF pages 24-49 (booklet pages 26-51), retrieved 2026-12-10; sha256 of the PDF
  `7230731711db7faf5401f1512b1d0c2932189924b4abdba60baf93b2c6cb9c76`.
- Files: `preamble.md` (with the list of plenipotentiaries), `art-001.md` to `art-021.md` (one per article, one
  paragraph per line of the source), `closing.md`, and `annex-1.md` (Palestine), `annex-2.md` (co-operation with
  Arab countries not members of the Council) and `annex-3.md` (appointment of the Secretary-General).
- Method: the PDF's text layer and an OCR reading of the page images were compared word by word; 1,700 of 1,813
  words agree in both readings, the other 113 were read from the page images. Page headers and numbers and the
  booklet's footnotes (later accession dates, the earlier wording of the amended provisions, and Council
  resolutions noted under the Palestine annex) are not reproduced. Tatweel is removed; spelling is the booklet's.
- Reproduce: `python -X utf8 tools/constitution/arab_league_pact.py --repo .`
