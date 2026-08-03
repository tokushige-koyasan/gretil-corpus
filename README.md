# gretil-corpus

GRETIL（Göttingen Register of Electronic Texts in Indian Languages）のTEI版コーパス（corpustei層）全784件から本文を抽出したプレーンテキスト・コーパスである。

## 底本

- 取得元: [INDOLOGY/GRETIL-mirror](https://github.com/INDOLOGY/GRETIL-mirror)（GRETILの公式スナップショット・ミラー、DOI: 10.5281/zenodo.6486741）
- コミット: `0baf718d8e450821eb0403c03aacc9a4a82316d7`（2026-08-04取得）
- 対象: `gretil/corpustei/*.xml` 全784件（Sanskrit 781・Tibetan転写 2・Tamil-Sanskrit 1）
- 原機関: SUB Göttingen。GRETILは2025年7月にTextGridリポジトリへ移行し、内容面ではクローズドプロジェクトである（新規追加・校訂なし）

## 構成

ジャンル二層（旧GRETILディレクトリ体系に準拠）＋ `catalog.csv`。

```
1_veda/       ヴェーダ（1_sam 本集 / 2_bra ブラーフマナ / 3_ara アーラニヤカ / 4_upa ウパニシャッド / 5_vedang ヴェーダーンガ）
2_epic/       叙事詩（mbh / ramayana）
3_purana/     プラーナ
4_rellit/     宗教文献（buddh 仏教 / jaina ジャイナ教 / saiva シヴァ派 / vaisn ヴィシュヌ派）
4_drav/       ドラヴィダ語圏（manipravalam）
5_poetry/     詩文学（詩論・韻律学・演劇論・カーヴィヤ・戯曲・説話・名句集・歴史記述）
5_tib/        チベット語転写
6_sastra/     シャーストラ（文法学・辞書学・哲学・ダルマ文献・実利論・カーマ論・アーユルヴェーダ等・天文数学）
7_later/      近現代の作品
```

745件は各TEIヘッダー記載の旧GRETILパスに基づく機械的分類、39件（旧パス参照を持たない直接TEI寄稿分）は2026-08-04にタイトル・内容確認により分類した（catalog.csvのgenre_classification列で `legacy` / `claude(2026-08-04)` を区別）。

## 整形方針

- TEI本文（`<body>`）からのタグ除去による本文のみの抽出。校注（`<note>`）は捨象した（XML底本は上記コミットから再取得可能）
- `<choice>` は `<reg>`（IAST正規化形）を採用。`<choice>` 外の孤立 `<orig>`（ヴェーダのアクセント記号等）は除去（GRETIL自身のplain変換方針に一致）
- 詩行 `<l>` は1行1詩行とし、`@n` 属性があれば行末に `[n]` として付加。詩節 `<lg>` は子の `<l>` に番号がない場合に限り `xml:id` を `[id]` として末行に付加（本文中に既存のインライン詩節番号との重複を避ける決定的規則）
- 無加工方針: 上記以外の正規化・修正は一切行っていない

## catalog.csv

path / xml_source / title / author / genre_l1 / genre_l2 / license / genre_classification / legacy_path / source_bibl / mirror_commit / chars

書誌（title・author・source_bibl）はTEIヘッダーからの機械抽出であり、未検証である（status管理は今後の版で導入予定）。

## ライセンス

CC BY-NC-SA 4.0（783件）。例外として `6_sastra/4_dharma/sa_vijJAnezvara-mitAkSarA.txt` のみCC BY-SA 4.0である（catalog.csvのlicense列参照）。各原ファイルにはtakedown条項（権利主張があった場合の削除）が付されており、本リポジトリもこれに従う。詳細はNOTICE_GRETIL.mdを参照。

## 姉妹リポジトリ

- [pali-corpus](https://github.com/tokushige-koyasan/pali-corpus) — パーリ語（VRI Chaṭṭha Saṅgāyana、217件）
- [kanseki-corpus](https://github.com/tokushige-koyasan/kanseki-corpus) — 漢訳仏典密教部類（CBETA、681件）
- [kr5-corpus](https://github.com/tokushige-koyasan/kr5-corpus) — 道教文献（Kanripo KR5、1,650件）
