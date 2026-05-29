# FLCA：大規模言語モデル幻覚の診断とヘッジングのための四層認知アーキテクチャ

[English](README.md) | [中文](README.zh-CN.md) | **[日本語](README.ja.md)**

**Eskil Yufeng XU** · Expoundlabs · eskil@expoundlabs.io

---

> *すべてを説明するが何も処方しない統計的記述と、過剰に処方するが現状では十分に正当化できない因果的説明——その狭間に、規範的介入設計の空間がある。*

---

## これは何か

このリポジトリは、反復的な対抗的査読を通じて発展した LLM 幻覚に関する FLCA の一連の研究を収録している。

**最新論文 —— NeoPaper I（プレプリント v1.6）。** *LLM Hallucination Is Not Random: Diagnosing Structural Failure and Managing Its Consequences*（幻覚はランダムではない：構造的失敗の診断とその帰結の管理）は、「診断」の系統と「規範」の系統を一つの原稿に統合する：四層アーキテクチャ、人間起源仮説、三つの反証可能な予測、そしてコスト感応的なヘッジングスタック——さらに四つの独立した 2025–2026 評価研究（MIRROR、MEDLEY-BENCH、SaaS-Bench、MAST）に裏づけられ、各々が arXiv の記録に照合・検証されている。姉妹論文 **NeoPaper II**——*Intervening on Hallucination: Normative Design Rules and Empirical Grounding*——は準備中である。

| 論文 | 立場 | 中核的問い |
|------|------|----------|
| **NeoPaper I（v1.6）** ⭐ *最新* | 診断 + ヘッジング、統合版 | 幻覚はなぜそこで起こるのか——そしてどう管理するか？ |
| FLCA v3 | 因果的—診断的（系譜） | LLM は*なぜ*幻覚を起こすのか？ |
| FLCA Intervention v1 | 規範的—処方的（系譜） | 幻覚をどう系統的に管理すべきか？ |

NeoPaper I はフレームワークの現在の言明として v3 / Intervention v1 の二論文に取って代わる；二つの初期論文は公表された系譜として保存される（`CHANGELOG.md` 参照）。v3 は理論的深さと人間認知への双方向マッピングを提供し、介入版論文は認知的類比ではなく二つの数学的制約から導出されるより厳密な基盤を提供する。

**どう鍛え上げられたか。** v1.0 → v1.6 の全行程——査読ラウンドごとの指摘、三つのより深い構造的修正、そして 2026 年の各引用を arXiv の記録に逐一照合した検証——は査読ログに記録されている（`papers/FLCA_NeoPaper_I_review_log.md`）。「AI はもっともらしい引用を自信たっぷりに捏造する」と診断する論文にとって、自らの参考文献を検証することは公開の硬性前提であり、後付けではない。

---

## 中心的主張

LLM 幻覚は、校正された生成システムにおいて**構造的に消去不可能**である——エンジニアリング上の欠陥ではなく、数学的帰結（Kalai & Vempala, 2024）。校正済み言語モデルは必ずロングテールクエリで幻覚を起こす——これは定理である。

これは問いを*「どう幻覚を消去するか？」*から*「各領域の誤りコストに比例して、その結果をどう管理するか？」*へと変える。

FLCA は介入空間を四つの非冗長次元に整理する：

```
D4  動機的整合性             ← 認識論的ケアギャップ、HITL
D3  メタ認知カバレッジ        ← 信頼度校正、ガードレール
D2  スキーマ汎化範囲          ← 構造的転移、ファインチューニング
D1  物理的グラウンディング近接性 ← 世界状態アンカリング、RAG
```

各次元は他の次元が対処できないフェイルモードのクラスを扱う。いずれかの次元を欠いた介入は、必ずあるクラスの失敗を系統的に未処理のまま残す。

---

## リポジトリ構成

```
FLCA/
│
├── README.md           ← English
├── README.zh-CN.md     ← 中文
├── README.ja.md        ← 日本語（本ファイル）
│
├── papers/
│   ├── FLCA_NeoPaper_I_v16_EN.md      # ⭐ English — 最新統合版論文（v1.6）
│   ├── FLCA_NeoPaper_I_v16_EN.pdf     # 英語 PDF
│   ├── FLCA_NeoPaper_I_v16_CN.pdf     # 中国語 PDF
│   ├── FLCA_NeoPaper_I_review_log.md  # 査読・改訂ログ（v1.0→v1.6）+ 引用監査
│   ├── FLCA_NeoPaper_I_review_log.pdf # 査読ログ（PDF）
│   │
│   ├── FLCA_paper_v3_EN.md            # English — 因果診断フレームワーク（系譜）
│   ├── FLCA_paper_v3_CN.md            # 中文 — 因果诊断框架
│   ├── FLCA_paper_v3_JA.md            # 日本語 — 因果診断フレームワーク
│   ├── FLCA_intervention_v1_EN.md     # English — 規範的介入マップ（系譜）
│   ├── FLCA_intervention_v1_CN.md     # 中文 — 干预版论文
│   └── FLCA_intervention_v1_JA.md     # 日本語 — 介入版論文
│
└── CHANGELOG.md
```

---

## 二つの数学的基盤

介入版論文の構造は認知的類比ではなく、以下の二つの結果から導出される：

**1. Kalai-Vempala 定理（2024）**
校正された任意の言語モデルは、ロングテールクエリで必然的に幻覚を起こす。これは確率構造そのものに関する定理であり、経験的観察ではない。スケーリングではこれは解決されない——一般的なクエリからまれなクエリへ幻覚を再分配するだけで、カテゴリーそのものは消えない。

**2. コヒーレンス崩壊**
生成器と同じモデルクラスから引かれた検証器は、分布境界で同じフェイルモードを共有する。幻覚が最も起こりやすい所で、同クラスのニューラル検証器は誤った出力を承認する確率が最も高い。したがって有効な検証は*異質*でなければならない：検索ベース、ルールベース、または人間によるもの。

これら二つの結果は、解空間を構造的に異なる四つの介入クラスに制限し、FLCA の四次元はそこに直接対応する。

---

## ヘッジングスタック

| レベル | 介入の組合せ | 目標 ε | 適用シナリオ |
|--------|------------|--------|------------|
| H0 | 裸の LLM | 15–50% | 低リスクな創作生成 |
| H1 | RAG | 1–5% | エンタープライズ知識 Q&A |
| H2 | RAG + ガードレール | 0.5–2% | 一般公開向けのチャット |
| H3 | H2 + マルチエージェント検証 | 0.1–0.5% | 金融分析、研究統合 |
| H4 | H3 + HITL（人間の監視） | <0.1% | 医療、法律、自律型エージェント |

**数学的制約から導出される鍵となる構造的ルール：**
- 自律型エージェントは最低でも H3 を必要とする（誤差累積：$1-(1-\varepsilon)^n$）
- 分布境界では同クラスのニューラル検証は不十分（コヒーレンス崩壊）
- D4 動機的不整合は RLHF だけでは埋められない——RLHF こそがそのギャップを生む機構である
- 確率的システムは決定論的要件を満たせない；より厳しい分布ではなく、領域制限または HITL が必要

---

## 認識論的立場

FLCA が行うのは**規範的**主張であり、因果的主張ではない：

> これら四つの構造条件が LLM 内部で因果的に実在するかどうかに関わらず、それらが成り立つ*かのように*設計された介入は、それらを無視する介入を上回る。

この再定位は、**ナラティブ的閉合**——証拠の空隙を一貫した物語で埋めるリスク——に対する歯止めになる。Pearl の因果のはしごは、因果的真相がなくとも、介入設計に構造的フレームワークが論理的に必要である理由を示す：レベル 2（介入）の問いは、データセットがどれほど大きくても、レベル 1（観察）の統計だけからは導出できない。

フレームワークの有効性は、認知アーキテクチャに関する予測ではなく、*介入結果*に関する四つの反証可能予測に依拠する。それらが反証されれば、フレームワークは破棄されるべきである。

---

## 反証可能な予測

機構的解釈可能性に依存せずに検証可能な四つの予測：

1. **D1–D2 非冗長性：** RAG 単独では構造的に新規なクエリで失敗し、そこではファインチューニング（D2）が成功する。逆も同様。
2. **D3 コヒーレンス崩壊：** 同クラスのニューラル検証器は、分布内性能でマッチした異質検証器に比べて、OOD クエリでの劣化が不均衡に大きい。
3. **D4 報酬汚染：** 校正の崩れた報酬下で、HITL 強化システムは真理追跡を維持するが、RLHF のみのシステムは維持しない。
4. **次元省略のコスト：** $n \in \{2, 3, 4\}$ について、$n$ 次元構成は最良の $(n-1)$ 次元構成を有意に上回る。

---

## 査読への招待

本研究は arXiv 投稿に先立つ非公式査読のため流通させている。特に以下の分野の研究者からのフィードバックを歓迎する：

- **校正理論とロングテール失敗** — 特に Kalai-Vempala 定理を一階制約として用いることへの応答
- **エージェント向け認知アーキテクチャ** — 特に L1/D1 崩壊論証に対する CoALA 著者からの応答
- **因果表現学習** — 特に Pearl の因果のはしごを規範的フレームワークの正当化に用いることへの応答
- **経験的幻覚評価** — 特に四つの予測の操作化に関するもの

コメント・議論：**eskil@expoundlabs.io**

Issue・Pull Request も歓迎する。

---

## 姉妹論文

| | v3（因果的） | Intervention v1（規範的） |
|--|-------------|--------------------------|
| **最強の貢献** | 人間起源仮説；人間–AI 双方向マッピング | 二つの数学的制約；そこから導かれるヘッジングスタック |
| **最弱の連結** | 純粋な統計に対して予測が十分には特定されていない | 予測がまだ実証されていない |
| **想定発表先** | 認知科学 / AI 基礎 | ML システム / NLP 展開 |
| **認識論的立場** | 記述的仮説 | 規範的ツール |

---

## 主要参考文献

NeoPaper I は一連の理論的アンカーの上に立ち、近年の実証研究に裏づけられている。完全な書誌は論文本体（`papers/FLCA_NeoPaper_I_v16_EN.md`）にあり、ここでは中核となる項目を挙げる。

**理論的アンカー**

- Kalai, A. T. & Vempala, S. S. (2024). *Calibrated language models must hallucinate.* ACM STOC, 160–170. —— 幻覚が消去不可能であることを証明し、「消去」から「管理」への転換を基礎づける。
- Pearl, J. (2000). *Causality.* Cambridge UP；Pearl, J. & Mackenzie, D. (2018). *The Book of Why.* Basic Books. —— L1/L2/L3 が機能的に還元不可能であることを示す因果のはしご。
- Friston, K. (2010). *The free-energy principle.* Nature Reviews Neuroscience, 11(2):127–138. —— shallow vs grounded L1 区別の理論的枠組み。
- Hume, D. (1739). *A Treatise of Human Nature.* —— L4 還元不可能性の是/当為の基礎（類比的に使用）。
- Bartlett, F. C. (1932). *Remembering.* Cambridge UP；Schacter, D. L. & Slotnick, S. D. (2004). *The cognitive neuroscience of memory distortion.* Neuron, 44(1):149–160. —— 浮遊スキーマの人間的対応としての記憶再構成（初期の McAdams 1993 の誤引用を置換）。
- Kahneman, D. (2011). *Thinking, Fast and Slow.* FSG；Kruglanski, A. W. (1990). *Lay epistemic theory.* —— RLHF が認識論的ケアギャップを埋められない理由。
- Schölkopf, B., et al. (2021). *Toward causal representation learning.* Proc. IEEE, 109(5):612–634. —— C2 ≫ C1 の証拠。
- Guo, C., et al. (2017). *On calibration of modern neural networks.* ICML. —— L3 診断指標としての ECE。

**近年の実証的裏づけ**（各項目は arXiv の記録に照合・検証済み——査読ログ参照）

- **MIRROR** (2026), *A Hierarchical Benchmark for Metacognitive Calibration in Large Language Models*, arXiv:2604.19809 —— 16 モデルにわたる普遍的な構成的メタ認知の失敗（L3 欠如）。
- **MEDLEY-BENCH** —— Abtahi, F., Karbalaie, A., Illueca-Fernandez, E. & Seoane, F. (2026), *Scale Buys Evaluation but Not Control in AI Metacognition*, arXiv:2604.16009 —— 評価はスケールで向上するが制御は向上しない（L3 欠陥は構造的）。
- **SaaS-Bench** —— Shi, K., Li, Z., Ma, T., et al. (2026), *Can Computer-Use Agents Leverage Real-World SaaS to Solve Professional Workflows?*, arXiv:2605.15777 —— 実運用での誤りのカスケード（Limit 3）。
- **MAST** —— Cemri, M., Pan, M. Z., Yang, S., et al. (2025), *Why do multi-agent LLM systems fail?*, arXiv:2503.13657 —— 7 フレームワーク・1,600+ トレースにわたる 14 の失敗モードを四つの構造的根本原因の下で読み直す。

> **引用の整合性についての注記。** web で行った監査により、いくつかの 2026 年の引用は arXiv ID とデータは本物だが、著者名／タイトルが系統的に誤っていたことが判明した——まさに本論文が診断する失敗モードの生きた標本（本物の出典 + 捏造された書誌の細部）である。v1.6 は各項目を訂正し、§11 で四つの実証研究すべてを arXiv の記録に照合・検証したと明記する——潜在的な恥を信頼性の論拠へと転換している。

---

## 引用

```bibtex
@article{xu2026flca_neopaper1,
  title   = {LLM Hallucination Is Not Random: Diagnosing Structural
             Failure and Managing Its Consequences},
  author  = {XU, Eskil Yufeng},
  year    = {2026},
  note    = {FLCA NeoPaper I. Preprint v1.6. Expoundlabs.}
}

@article{xu2026flca_v3,
  title   = {A Four-Layer Cognitive Architecture for Diagnosing and
             Hedging Structural Hallucination in Large Language Models},
  author  = {XU, Eskil Yufeng},
  year    = {2026},
  note    = {Preprint v3. Expoundlabs.}
}

@article{xu2026flca_intervention,
  title   = {Intervening on Hallucination: A Normative Design Framework
             for Large Language Model Deployment},
  author  = {XU, Eskil Yufeng},
  year    = {2026},
  note    = {Preprint v1. Expoundlabs.}
}
```

---

## ライセンス

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — 帰属表示の下で自由に共有・翻案できる。
