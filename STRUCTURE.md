# بنية المستودع · Repository structure

أسماء المجلدات بالعربية، وهي اللغة التي يُبحث بها عن القانون اللبناني. تصبح المسافات والشَّرطات المائلة في الأسماء شَرطة واحدة (`-`).

Folder names are in Arabic, the language people search Lebanese law in. Spaces and slashes in names become one hyphen (`-`).

| المسار · Path | المحتوى | Contents |
| --- | --- | --- |
| `الدستور/` | الدستور: ملف لكل مادة (`art-NNN.md`)، و`النص-الكامل.md` بكل نسخه | the Constitution: one file per article, and `النص-الكامل.md` (the whole text) with its versions |
| `القوانين-الأساسية/<اسم القانون>/النص-الكامل.md` | القوانين الأساسية (26 قانونًا، مثل `قانون-العقوبات`، `قانون-أصول-المحاكمات-المدنية`، `قانون-العمل`)، النص الكامل بكل نسخه | the 26 main codes (Penal Code, Code of Civil Procedure, Labour Code, ...), whole text with its versions |
| `القوانين-الأساسية/قانون-الموجبات-والعقود/القسم-الأول/`، `القسم-الثاني/` | ملف لكل مادة وعنوان، مقسَّمة بحسب أقسام القانون نفسه | one file per article and heading, split by the code's own parts |
| `القوانين-الأساسية/قانون-العقوبات/الكتاب-الأول/`، `الكتاب-الثاني/` | كذلك، بحسب كتابَي القانون | likewise, by the code's two books |
| `القوانين-الأساسية/قانون-التجارة-البرية/` | ملف لكل مادة وعنوان | one file per article and heading |
| `القوانين/<السنة>/<الرقم>.md` | القوانين (ومنها القوانين المنفذة بمرسوم والنافذة حكمًا) | laws (including laws put into effect by decree) |
| `المراسيم-الاشتراعية/<السنة>/<الرقم>.md` | المراسيم الاشتراعية | legislative decrees |
| `المراسيم/<السنة>/<الشهر>/<الرقم>.md` | المراسيم | decrees |
| `القرارات/<السنة>/<الشهر>/<الرقم>.md` | القرارات (الوزارية، الأساسية والوسيطة لمصرف لبنان، المبدئية، النافذة حكمًا ...) | decisions (ministerial, Banque du Liban basic and intermediate decisions, ...) |
| `قرارات-المفوض-السامي/<السنة>/<الرقم>.md` | قرارات المفوض السامي (عهد الانتداب) | High Commissioner's decisions (Mandate era) |
| `التعاميم-والأنظمة/<السنة>/<الرقم>.md` | التعاميم والتعليمات والمذكرات والأنظمة والإعلامات والأوامر | circulars, instructions, memoranda, regulations, notices, orders |
| `الآراء/<السنة>/<الرقم>.md` | الآراء | opinions |
| `الاتفاقيات/<السنة>/<الرقم>.md` | الاتفاقيات والعقود ودفاتر الشروط | agreements, contracts, terms of reference |
| `نصوص-أخرى/<السنة>/<الرقم>.md` | نصوص لم يحدِّد المصدر نوعها | texts whose kind the source does not give |
| `الأحكام/<المحكمة>/<السنة>/<الرقم>.md` | أحكام المحاكم بحسب سنة صدورها: `مجلس-شورى-الدولة`، `محكمة-التمييز-المدنية`، `محكمة-التمييز-الجزائية`، `محاكم-الاستئناف-المدنية`، `محاكم-الجنايات`، `مجالس-العمل-التحكيمية`، `المجلس-الدستوري`، `المجلس-العدلي` ... | court rulings by court and year of decision |
| `data/`، `tools/`، `visualisations/`، `vulnerabilities/` | البيانات والأدوات والرسوم (أسماء مشتركة بين كل مستودعات Lexifina) | data, tools and charts (names shared by every Lexifina repository) |

## القواعد · Rules

- **الرقم · Number.** The file is the text's number as the source prints it (`قانون رقم 239/1993` → `القوانين/1993/239.md`). When one folder would hold two texts with the same number (decisions of different ministries, rulings of different chambers), each file is `<الرقم>-<id>.md`, `<id>` being the source's own id. A text without a number is `بلا-رقم-<id>.md`.
- **السنة · Year.** The year the text was issued (for a ruling, decided); for a text with no issue date, the year of its Official Gazette.
- **النص · Text.** One file per text: front matter (title, kind, number, issue day, Official Gazette number, date and pages, source page), the title, the preamble, one `## مادة N` section per article, then the closing (place, date, signatures). The Arabic text as the source publishes it; the French text is not kept.
- **No folder holds more than 1,000 entries**; a folder that would is split by month (`<السنة>/<الشهر>/`).

## التواريخ · Dates

Every commit is dated 12:00 Asia/Beirut on the day its text took effect, and carries `In-force:` and `In-force-basis:` trailers. That day is the one the text's own in-force clause gives ("يعمل بهذا القانون فور نشره في الجريدة الرسمية": the Gazette day; "فور صدوره": the issue day; a delay or a date it names); a text with no such clause is dated by its publication in the Official Gazette. A later version is dated by the in-force day of the amending text, and that text is its author. Where the source does not give an article's wording before an amendment, that version shows `[نص المادة في هذه النسخة غير متوفر في المصدر]`. A ruling is dated by its decision day. Texts with no day the source can support, and rulings in personal-status, family, juvenile or sexual-offence cases, are not included.

## المصدر · Source

The texts are those of the Centre for Research and Studies in Legal Informatics of the Lebanese University (legallaw.ul.edu.lb), copied from its structured copy on Hugging Face (`taktekhq/lebanese-legislation`); every commit's `Source-copy:` trailer names the dataset revision. The `Source:` trailer is the text's page on legallaw.ul.edu.lb, the host the dataset was copied from (its pages were fetched in September-October 2026). **Correction (2026-11-26):** that host now answers 404; the same pages, with the same ids, are at **legiliban.ul.edu.lb**: replace `https://legallaw.ul.edu.lb/` with `https://legiliban.ul.edu.lb/` (`Law.aspx?lawId=<id>` for a text's record, `LawView.aspx?opt=view&LawID=<id>` for its text, `ViewRulePage.aspx?ID=<id>` for a ruling). The trailers are left as written.

## التاريخ · History

The 2026-11-26 layout commit moved the earlier English folders here in one rename-only commit (`data/paths.json` maps old paths to new). `git log --follow <file>` follows a file across the move.
