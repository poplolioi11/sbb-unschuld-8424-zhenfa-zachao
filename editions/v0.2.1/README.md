# 診法雜抄（柏林國家圖書館 Slg. Unschuld 8424） / Zhenfa zachao [Miscellaneous Notes on Diagnostic Methods]: Transcription Dataset

**v0.2.1** · [GitHub 版本](https://github.com/poplolioi11/sbb-unschuld-8424-zhenfa-zachao/releases/tag/v0.2.1) · [前版 v0.2.0](https://doi.org/10.5281/zenodo.24440278) · [系列 DOI](https://doi.org/10.5281/zenodo.24440032) · [定點校記](ERRATA.md)

曲宸宇（Chu, Chen-Yu，GitHub 帳號 poplolioi11）整理。本版由 AI 在已知前讀與候選字的情況下，依原圖覆核 3 處，訂正 3 字。沿用前版轉錄範圍。未經真人校訂、專家審定或同儕審查，未量測準確率。

The AI reviewer examined 3 positions in the source images with prior readings and candidates visible, revising 3 characters. The transcription scope is unchanged. No human verification, expert review, peer review or accuracy measurement has been conducted. See [the errata](ERRATA.md) for image links, decisions and any open questions. The file `corrections.json` preserves the earlier review as published in v0.2.0.

《診法雜抄》是柏林國家圖書館 Slg. Unschuld 8424 所藏漢文手抄摺帖的館方擬題。正文從脈象分類、對欄分表與〈脈歌〉到傷寒辨論，保存條列、欄旁小字及篇題。可用於研究脈診術語與醫學知識在便攜抄冊中的編排。

This Literary Chinese pocket-size manuscript, catalogued as Slg. Unschuld 8424 at Staatsbibliothek zu Berlin, organizes observations of the pulse and discussion of historical medical categories in tables, lists and mnemonic verses.

館方79幅全件盤點，正文第2至35幅共34幅逐區轉錄，另定位空葉、書套、色卡與淡痕。共627項版面單元。

All 79 scans are inventoried. The image-based transcription covers scans 2–35, with 627 layout units; blank areas, casing and capture reference are recorded.

[館方書目 / Catalogue](https://resolver.staatsbibliothek-berlin.de/SBB0002B2A400000000) · [館方影像 / Source images](https://content.staatsbibliothek-berlin.de/dc/PPN1688511644/manifest)

## 前版 v0.2.0 的文字與覆核 / Text and review in v0.2.0

逐幅回圖，比對獨立讀稿及原初錄，採用 59 項回圖訂正。疑讀、藏印或細小批注按實際可辨範圍保留。未做人類全文雙校、專家審定、同儕審查或準確率量測。按原圖由右至左分欄，分表按左右區與子欄。保留側註、字形異體與字讀候選。館方 ALTO 僅供同底本查重及比較，公開文字取自原圖。

Source-image review compared independent observations with the initial transcription and records 59 image-supported changes. Uncertain readings remain marked. Human full-text double proofreading, expert review, peer review and accuracy measurement were not performed. Reading order follows the physical right-to-left text and table subdivisions. Uncertain characters and small annotations are marked. Existing library ALTO is noted for comparison.

TXT 依幅、面與欄提供閱讀定位。JSON 和 TEI 採同一固定取文。「□」標難辨字，缺幅或不確定缺字處由頁面說明及疑義資料標示。完整提示、私有覆核過程與專用程式未隨附。前版 AI 模型路由與用量未知。

## 定位與讀法 / Locating a reading

依 transcription.json 的 pages → surfaces → units 查欄號 id、角色 role 及文字 text。頁面 locator 指向底本，provenance.json 保存原圖清冊。字形與表格分區沿用原稿。未決字形見各單元 unresolved_glyphs 與原有行內記號。三處月旁右作永，據圖記「脉」，其餘同音字及異體未作全書統一。

transcription.txt 的圖面標頭及「校錄說明」供定位，各列以 Tab 字元分隔欄號和原文。transcription.tei.xml 以 ab 的 n 對應同一欄號。完整疑讀及附記請合讀 JSON。前版 corrections.json 仍按當時的稿本記錄，本版異動及未決讀法見 [errata.json](errata.json)。主檔的 date 是版本製備日期。本版使用 AI 定點回圖與程式比對，未公開完整工作流程。

Match a unit's JSON id to the first field of its TXT row or the n attribute of the corresponding TEI ab. Use the JSON files for uncertainty and provenance. The TEI file represents the transcribed text. The validation report covers file structure and consistency only.

## 引用與訂正 / Citation and corrections

曲宸宇（Chu, Chen-Yu）整理。引用請參考 [CITATION.cff](CITATION.cff)。訂正請附原圖及欄位，使用 [Issues](https://github.com/poplolioi11/sbb-unschuld-8424-zhenfa-zachao/issues)。權利見 [LICENSE.md](LICENSE.md)。
