# 《醫事古言》（吉益東洞，文化二年江戶刊，千葉大學附屬圖書館亥鼻分館，國書 300055011） / Iji kogen — Medicine in the Chinese Classics, Edo Edition of 1805

《醫事古言》彙集中國古書中關於醫者職掌、疾病與養生的記述。千葉大學亥鼻分館藏本刊於文化二年（1805），卷首有源信綱所撰的引，正文從《周禮》天官的醫師職掌談起。館目著錄吉益東洞，源信綱在引中則討論署名與成書的疑問。所引原文、雙行小註與「為則曰」的評語，可用於研究江戶醫學、經典引用與漢文訓讀。

全冊 53 幅均有圖源定位，提供含小字的逐欄本和移除行間訓點的漢文閱讀本，含 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。未經人工全文校訂。

Iji kogen brings together passages on physicians, illness and the cultivation of health from Chinese classics. This 1805 Edo edition at Chiba University opens with a preface by 源信綱 and an extract on the duties of physicians from the Rites of Zhou. The catalogue names Yoshimasu Tōdō, whose authorship the preface discusses as an open question. Quotations, smaller notes and remarks introduced by 為則曰 offer evidence for the study of medical vocabulary and the reading of Chinese texts in Japan.

The dataset maps all 53 frames to the scans, with a marked transcription and a separate reading edition in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25421599) · [系列 DOI](https://doi.org/10.5281/zenodo.25420904) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055011) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055011/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055011-iji-kogen)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 第 2 幅書衣題籤單列。第 3 幅的 003R01 為橫題，自右向左。右面題頁，左面起〈刻醫事古言引〉。第 5 幅右面引末署年享和三年，左面起正文。卷首引的作年與刊年的意義各異。
- 核對第二十八丁，可從第 32 幅左面「季冬行」沿〈玉藻〉末段讀到第 33 幅右面〈喪服小記〉。第三十八丁從第 42 幅左面接至第 43 幅右面，「也無疾則」下接「勿藥可也」。本版保留實物次序，未推定其他刻本的異同。版心有摺入或裁失，檢索及比版請用幅號。
- 第 51、52 幅同一刊記重攝，左面紙角顯露程度不同。逐欄本逐幅著錄，閱讀本及 PDF 只收第一次。第 53 幅為後封面。
- [眉註索引](marginalia.tsv) 收第 25、29、35、36、38、47 幅的框上小註。frame_note 保存整幅說明。位置由 AI 估計，左上為原點，x、y、w、h 是以 view_width × view_height 為基準的像素，依原圖尺寸等比換算。校語與其所指的文字並列保存。例如第 25 幅「信綱曰皆非也可削」與第 29 幅「遂字移亾字上」均為眉批，正文依原刻保留。
- 書中徵引的古書另有傳本，本資料照錄這一冊的引文。未依通行本更動引文、補缺字或重排書葉。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。逐欄本保留旁訓，閱讀本略訓點，雙行小註合讀，漢字小註保留於圓括號，原有疑讀照留。未加現代句讀。 共 859 個轉錄單位，含書衣題籤、扉頁橫題及重攝刊記。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。閱讀本去除訓讀符號，原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

To collate leaves 28 and 38, see frames 032 L to 033 R and 042 L to 043 R. The printed order is retained, including where a marginal note proposes moving or removing characters. The title page and preface start at 003. The main text starts at 005 L. The two images of the colophon at 051 and 052 are both transcribed. The reading edition includes it once. The marginalia index includes the frame notes, six estimated boxes above the ruling and links to the scans. Scale x and w by image width divided by view_width and y and h by image height divided by view_height. R and L mark faces. Columns are numbered from right to left. For the complete marked text, consult columns.txt or book.json. The reading text and PDF omit bracketed glosses. Marks 〖 〗 indicate uncertain readings and □ marks illegible text. The edition uses Unicode kanbun marks. Small text is enclosed in 〔 〕 with ｜ between parallel parts.

- [small-text.tsv](small-text.tsv) 列 5258 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 75 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 73 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## 校讀例 · Two readings to check

- 第 017 幅右七欄末，初錄的「齒痛」經核為單字「齲」。第 023 幅左八欄的「皮汁」占兩個字位，兩份讀稿各漏一字。請以原圖及校訂表核實。
- On 017 R07, the components of 齲 occupy a single character space. On 023 L08 the two readings each missed one character of 皮汁. These observations are local to these columns.
- 小字中的稀有字亦保留疑標，例如第 012 幅右六欄的「𪖵」。閱讀 PDF 部分字形使用花園明朝 B。Rare characters in the PDF may use HanaMinB from the GlyphWiki Project.

## Methods

<p>兩份隔離的 AI 讀稿分別留存，依原圖逐幅檢查行款、異讀、雙行小註與訓點，記錄訂正、保留及待核處。逐欄本保留可辨的訓點。連讀本略去訓點，並排小註依右、左順序合讀。丁次依影像，未重排。</p><p>Two separate AI readings were checked against each image. The decisions cover layout, textual differences, notes and reading marks. Parallel small columns are read from right to left. The continuous text omits glosses and follows the sequence of the scans.</p>

## Notes

<p>「医事古言」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏號 74674。第 51、52 幅重攝同一刊記，閱讀本只收一次。第 52 幅另見紙角筆跡。細字、版心殘字與人名宜核原圖。本資料僅供文史研究。</p><p>Source DOI 10.20730/300055011, shelfmark 74674. The reading edition includes the colophon once. Frames 051 and 052 show two views of it. Check small type, cropped leaf numbers and names against the scans. No source images are distributed. Historical material only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《醫事古言》（吉益東洞，文化二年江戶刊，千葉大學附屬圖書館亥鼻分館，國書 300055011） / Iji kogen — Medicine in the Chinese Classics, Edo Edition of 1805*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25421599

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055011-iji-kogen/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
