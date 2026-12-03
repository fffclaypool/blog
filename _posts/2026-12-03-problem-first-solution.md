---
layout: post
title: "課題の大きさを測ってからソリューションを決める：KPI 改善と工数削減を例に"
description: "ソリューションを起点に取り組みを始めると、KPI をどれだけ動かせるのかを見積もらないまま開発が進み、十分な事業成果が出ないことがある。オンライン KPI の改善と業務工数の削減を例に、KPI を分解して課題を特定し、効果を見積もってからソリューションを選ぶ進め方を整理する。"
date: 2026-12-03 12:00:00
lang: ja
ref: problem-first-solution
permalink: /ja/problem-first-solution/
translation: /en/problem-first-solution/
translation_label: "English"
---

「LLM を使って何かできないか」「最先端の AI エージェントを導入したい」のように、ソリューションを起点に取り組みが始まることがある。改善対象の KPI が決まっていないこともあれば、KPI は決まっていても、そのソリューションで KPI をどれだけ動かせるのかを定量的に見積もらないまま、ソリューションの構築が始まることもある。どちらの場合も、解こうとしている課題が十分に大きいのか、そもそも存在するのかが分からないまま開発が進む。課題が小さければ、ソリューションが完成しても十分な事業成果は出ない。

この記事では、課題を起点にして、事業成果を得るための進め方を整理する。先に KPI を分解して課題を特定し、その課題を解くと KPI がどれだけ動くのかを定義してから、ソリューションを考える。オンライン KPI の改善と業務工数の削減の2つを例に、課題の大きさの測り方と、効果の見積もり方を示す。

## ソリューション起点では成果が出にくい

ソリューションを起点にした取り組みが成果につながりにくいことは、いくつかの調査で報告されている。

- RAND の調査（Ryseff et al., 2024）は、AI プロジェクトの経験者65人へのインタビューから失敗の原因を整理している。最も多かった原因として、解くべき課題が誤解されたまま、あるいは正しく伝わらないままプロジェクトが進むことを挙げている。利用者の課題を解くことよりも、最新の技術を使うことに関心が向くことも、原因の1つに挙げている。
- MIT の NANDA プロジェクトの報告（2025）によると、生成 AI の試験導入の95%は、損益に表れるほどの効果を出せていない。
- Microsoft は、対照実験で評価したアイデアのうち、狙った指標を改善できたものは3分の1に満たなかったと報告している。

3つ目の数字は、作る前の「効きそう」という感覚が当てにならないことを示している。ソリューション起点の進め方では、この感覚だけを頼りに着手することになる。

<figure>
<svg viewBox="0 0 720 200" role="img" aria-label="ソリューション起点と課題起点の進め方の違い" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="10" y="28" font-size="14" font-weight="600" fill="#1c1c1c">ソリューション起点</text><rect x="10" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="68" text-anchor="middle" font-size="13" fill="#1c1c1c">ソリューションを決める</text><line x1="173" y1="63" x2="182" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M181 59 L187 63 L181 67 Z" fill="#1c1c1c"/><rect x="190" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="68" text-anchor="middle" font-size="13" fill="#1c1c1c">使える場所を探す</text><line x1="353" y1="63" x2="362" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M361 59 L367 63 L361 67 Z" fill="#1c1c1c"/><rect x="370" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="68" text-anchor="middle" font-size="13" fill="#1c1c1c">開発する</text><line x1="533" y1="63" x2="542" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M541 59 L547 63 L541 67 Z" fill="#1c1c1c"/><rect x="550" y="40" width="160" height="46" fill="none" stroke="#636363" stroke-width="1" stroke-dasharray="4 3"/><text x="630" y="68" text-anchor="middle" font-size="13" fill="#636363">成果が出ない</text><text x="10" y="128" font-size="14" font-weight="600" fill="#1c1c1c">課題起点</text><rect x="10" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">課題を特定する</text><line x1="173" y1="163" x2="182" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M181 159 L187 163 L181 167 Z" fill="#1c1c1c"/><rect x="190" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">動かす KPI と幅を決める</text><line x1="353" y1="163" x2="362" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M361 159 L367 163 L361 167 Z" fill="#1c1c1c"/><rect x="370" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">ソリューションを選ぶ</text><line x1="533" y1="163" x2="542" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M541 159 L547 163 L541 167 Z" fill="#1c1c1c"/><rect x="550" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="630" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">開発し、実績と比べる</text></svg>
<figcaption>ソリューション起点と課題起点の進め方の違い。課題起点では、ソリューションを考える前に、解く課題と、それで動く KPI の幅が決まっている。</figcaption>
</figure>

ソリューション起点の進め方には、次の4つの問題がある。

### 解く課題を後から探すことになる

ソリューションが先に決まっていると、検討は「これをどこに使えるか」から始まる。選ばれるのはそのソリューションが得意な場所で、KPI への影響が大きい場所とは限らない。

AI エージェントは複数の手順を自動でこなせるので、社内の申請手続きを自動化する案が候補に挙がりやすい。ところが、その申請が月に何件あり、どれだけの時間を使っているのかは、AI エージェントの得意不得意とは関係がない。

### 課題の大きさより先に、実現できるかを検証する

ソリューション起点の検証は、「作れるか」「精度が出るか」から始まる。PoC で精度90%が出ると、取り組みはうまく進んでいるように見える。

PoC で確かめているのはソリューションが動くかどうかで、その課題が KPI 全体のどれだけを占めるのかは確かめていない。実現できると分かった時点で開発の予算が付き、課題の大きさは最後まで測られないことがある。

### 成果をソリューションの性能で測ることになる

KPI がどれだけ動くのかを定義していないと、評価に使える数字はソリューションの性能しか残らない。精度、応答の速さ、利用回数といった数字で成果を報告することになる。

これらの数字は、ソリューションが動いていることは示すが、事業成果が出たことは示さない。改善する KPI が決まっている取り組みでも、ソリューションの性能と KPI のつながりを確かめていなければ、同じことが起きる。

### 効果が出なくても、止める判断ができない

着手前に効果を見積もっていないと、実績が出たときに比べる基準がない。KPI が動かなくても、見込みが外れたのか、まだ改善が足りないのかを区別できない。

その結果、「精度を上げれば効くはず」という判断で改善が続く。あとの章で示すように、課題が小さければ、ソリューションの性能をいくら上げても KPI は動かない。

## 効果の上限は課題の大きさで決まる

課題は、KPI を分解して数字で特定する。「クリック率が低い」では大きさが分からない。「検索の46%が、結果は出ているのに1件もクリックされずに終わっている」まで書くと、その課題が KPI 全体のどれだけを占めるのかが決まる。

この割合が課題の大きさにあたる。ソリューションが KPI をどれだけ改善するかは、次の掛け算で見積もれる。

$$
\text{KPI の改善} = p \times s
$$

$$p$$ は課題が KPI 全体に占める割合、$$s$$ はその課題のうちソリューションで解消できる割合を表す。$$s$$ は最大でも1なので、KPI の改善は $$p$$ を超えない。全体の5%しか占めない課題を完全に解消しても、KPI は5%しか改善しない。

この式は、並列計算のアムダールの法則と同じ形をしている。処理の一部をどれだけ速くしても、全体の高速化はその部分が占める割合で頭打ちになる。

ソリューションの性能をいくら上げても、$$s$$ しか変わらない。$$p$$ は対象にする課題を選んだ時点で決まるので、選ぶ前に測っておく必要がある。

$$p$$ を測るには、解く課題と、動かす KPI の両方が決まっている必要がある。ソリューション起点では、このどちらかが決まらないまま開発に入りやすい。

## オンライン KPI の改善

EC の検索で、改善する KPI を検索あたりの CVR とし、3.0%から3.3%に上げる目標があるとする。以下では、説明のために架空の数字を使う。

最初に CVR を分解する。検索を状態ごとに分けて、それぞれが全体に占める割合を測る。

| 検索の状態 | 検索に占める割合 | その中での CVR |
| --- | --- | --- |
| 結果が0件 | 4% | 0% |
| 結果はあるがクリックなし | 46% | 0% |
| クリックあり | 50% | 6.0% |

全体の CVR は50% × 6.0% = 3.0%になる。

ソリューションの候補が2つあるとする。

- A：表記ゆれを補正して、結果が0件の検索を減らす。
- B：ランキングを改善して、クリックされない検索を減らす。

<figure>
<svg viewBox="0 0 720 160" role="img" aria-label="検索の状態ごとの割合と、2つのソリューションが対象にする範囲" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="10" y="44" width="28" height="40" fill="#1c1c1c"/><rect x="38" y="44" width="322" height="40" fill="#d4d4d4"/><rect x="360" y="44" width="350" height="40" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><rect x="10" y="44" width="700" height="40" fill="none" stroke="#1c1c1c" stroke-width="1"/><text x="10" y="32" font-size="13" fill="#1c1c1c">結果が0件　4%</text><text x="199" y="69" text-anchor="middle" font-size="13" fill="#1c1c1c">結果はあるがクリックなし　46%</text><text x="535" y="69" text-anchor="middle" font-size="13" fill="#1c1c1c">クリックあり　50%</text><line x1="38" y1="100" x2="360" y2="100" stroke="#1c1c1c" stroke-width="2"/><text x="199" y="121" text-anchor="middle" font-size="13" fill="#1c1c1c">B：ランキングの改善　見積もり +0.28pt</text><line x1="10" y1="100" x2="34" y2="100" stroke="#1c1c1c" stroke-width="2"/><line x1="22" y1="100" x2="22" y2="136" stroke="#1c1c1c" stroke-width="1"/><text x="30" y="148" font-size="13" fill="#1c1c1c">A：表記ゆれの補正　見積もり +0.06pt</text></svg>
<figcaption>検索の状態ごとの割合と、2つのソリューションが対象にする範囲。</figcaption>
</figure>

CVR の改善は、対象の割合、そのうち解消できる割合、解消した検索が購入に至る割合の掛け算で見積もる。

A の対象は検索の4%しかない。0件の検索の半分で結果が出るようになり、その検索が全体の平均と同じ3.0%の割合で購入に至ると仮定すると、改善は4% × 0.5 × 3.0% = 0.06pt になる。0件の検索をすべて解消しても0.12pt で、目標の0.3pt には届かない。

B の対象は検索の46%を占める。そのうち1割がクリックされるようになり、クリックありの検索と同じ6.0%の割合で購入に至ると仮定すると、改善は46% × 0.1 × 6.0% = 0.28pt になる。

表記ゆれの補正は実装しやすく、直した結果も目で確認しやすい。それでも、目標に届く可能性があるのは B のほうで、A は対象にする課題が小さすぎる。この判断は、状態ごとの割合を測っていなければできない。KPI と目標が決まっていても、ソリューションから選ぶと A に着手しやすい。

見積もりを先に作っておくと、A/B テストの結果も解釈しやすい。B の実績が0.05pt なら、1割がクリックされるという仮定か、クリック後に6.0%が購入するという仮定のどちらかが外れている。オンライン KPI の分解は[前の記事](/blog/ja/offline-metrics-business-kpi/)で詳しく扱った。

## 業務工数の削減

業務工数の削減も同じ考え方で進める。経費精算を担当する経理チームで、改善する KPI を月間の工数とし、800時間から20%減らす目標があるとする。ここでも架空の数字を使う。

ソリューション起点だと、「AI エージェントで申請の受付を自動化する」といった案から始まりやすい。チャットで申請を受け付けて内容を確かめる作業は AI エージェントに向いていて、デモも作りやすい。ところが、タスクごとの工数を測ると次のようになっていた。

<figure>
<svg viewBox="0 0 720 196" role="img" aria-label="タスクごとの月間工数" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="200" y="31" text-anchor="end" font-size="13" fill="#1c1c1c">受付と形式の確認</text><rect x="214" y="14" width="44" height="24" fill="#1c1c1c"/><text x="268" y="31" font-size="13" fill="#1c1c1c">40時間（5%）</text><text x="200" y="67" text-anchor="end" font-size="13" fill="#1c1c1c">領収書と明細の突き合わせ</text><rect x="214" y="50" width="352" height="24" fill="#9a9a9a"/><text x="576" y="67" font-size="13" fill="#1c1c1c">320時間（40%）</text><text x="200" y="103" text-anchor="end" font-size="13" fill="#1c1c1c">差し戻しへの対応</text><rect x="214" y="86" width="264" height="24" fill="#9a9a9a"/><text x="488" y="103" font-size="13" fill="#1c1c1c">240時間（30%）</text><text x="200" y="139" text-anchor="end" font-size="13" fill="#1c1c1c">支払処理</text><rect x="214" y="122" width="132" height="24" fill="#9a9a9a"/><text x="356" y="139" font-size="13" fill="#1c1c1c">120時間（15%）</text><text x="200" y="175" text-anchor="end" font-size="13" fill="#1c1c1c">月次の集計と報告</text><rect x="214" y="158" width="88" height="24" fill="#9a9a9a"/><text x="312" y="175" font-size="13" fill="#1c1c1c">80時間（10%）</text><line x1="214" y1="8" x2="214" y2="190" stroke="#1c1c1c" stroke-width="1"/></svg>
<figcaption>タスクごとの月間工数。黒は、ソリューション起点で対象に選んだタスクを示す。</figcaption>
</figure>

| タスク | 月間工数 | 割合 |
| --- | --- | --- |
| 受付と形式の確認 | 40時間 | 5% |
| 領収書と明細の突き合わせ | 320時間 | 40% |
| 差し戻しへの対応 | 240時間 | 30% |
| 支払処理 | 120時間 | 15% |
| 月次の集計と報告 | 80時間 | 10% |

受付と形式の確認は全体の5%しかない。AI エージェントでこの工数を9割減らしても、削減できるのは36時間で、全体の4.5%にとどまる。目標の20%には、受付を完全に自動化しても届かない。

工数の大半は、領収書と明細の突き合わせと、差し戻しへの対応が占めている。カードの利用明細と自動で照合して突き合わせを4割減らせれば128時間、申請フォームに入力チェックを入れて差し戻しを3割減らせれば72時間で、合わせて200時間、全体の25%を削減できる。どちらも、AI エージェントを使わずに実現できる。

工数を測らずにソリューションを決めると、「受付に時間がかかっているはず」という思い込みのまま、存在しない課題のために開発することになる。

工数は、次のような方法で測る。

- 1〜2週間、担当者にタスクごとの作業時間を記録してもらう。
- 経費精算システムのログから、申請の状態ごとの滞留時間を集計する。

数人への聞き取りだけで済ませるのは避ける。印象に残りやすい作業は、工数を実際より大きく答えやすい。

## 課題からソリューションを決める手順

CVR の例でも工数の例でも、進め方は変わらない。先に KPI を分解して課題を数字で特定し、その課題を解くと KPI がどれだけ動くのかを定義する。ソリューションを考えるのはそのあとで、候補ごとに効果を見積もり、目標に届くものを選ぶ。

見積もりは実施後にも使う。実績と比べると、どの仮定が外れたのかが分かり、次の見積もりの精度が上がる。

<figure>
<svg viewBox="0 0 720 168" role="img" aria-label="課題からソリューションを決める流れ" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="69" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">1</text><rect x="10" y="40" width="118" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="69" y="63" text-anchor="middle" font-size="12.5" fill="#1c1c1c">KPI を分解し</text><text x="69" y="82" text-anchor="middle" font-size="12.5" fill="#1c1c1c">課題を特定する</text><line x1="128" y1="68" x2="142" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M141 64 L148 68 L141 72 Z" fill="#1c1c1c"/><text x="207" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">2</text><rect x="148" y="40" width="118" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="207" y="63" text-anchor="middle" font-size="12.5" fill="#1c1c1c">KPI が動く幅を</text><text x="207" y="82" text-anchor="middle" font-size="12.5" fill="#1c1c1c">定義する</text><line x1="266" y1="68" x2="280" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M279 64 L286 68 L279 72 Z" fill="#1c1c1c"/><text x="345" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">3・4</text><rect x="286" y="40" width="118" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="345" y="63" text-anchor="middle" font-size="12.5" fill="#1c1c1c">候補を出し</text><text x="345" y="82" text-anchor="middle" font-size="12.5" fill="#1c1c1c">効果を見積もる</text><line x1="404" y1="68" x2="414" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M413 64 L420 68 L413 72 Z" fill="#1c1c1c"/><text x="472" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">5</text><polygon points="420,68 472,28 524,68 472,108" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="472" y="64" text-anchor="middle" font-size="12.5" fill="#1c1c1c">目標に</text><text x="472" y="81" text-anchor="middle" font-size="12.5" fill="#1c1c1c">届くか</text><line x1="524" y1="68" x2="554" y2="68" stroke="#1c1c1c" stroke-width="1"/><path d="M553 64 L560 68 L553 72 Z" fill="#1c1c1c"/><text x="541" y="60" text-anchor="middle" font-size="12" fill="#636363">はい</text><text x="635" y="18" text-anchor="middle" font-size="13" font-weight="600" fill="#1c1c1c">6</text><rect x="560" y="40" width="150" height="56" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="635" y="63" text-anchor="middle" font-size="12.5" fill="#1c1c1c">開発し、見積もりと</text><text x="635" y="82" text-anchor="middle" font-size="12.5" fill="#1c1c1c">実績を比べる</text><path d="M472 108 L472 140 L69 140 L69 103" fill="none" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="4 3"/><path d="M65 104 L69 96 L73 104 Z" fill="#1c1c1c"/><text x="486" y="128" font-size="12" fill="#636363">いいえ</text><text x="270" y="158" text-anchor="middle" font-size="12.5" fill="#636363">開発に入らず、課題を選び直す</text></svg>
<figcaption>課題からソリューションを決める流れ。数字は下の手順の番号を示す。見積もりが目標に届かなければ、開発に入らず課題を選び直す。</figcaption>
</figure>

1. KPI を分解して、課題を数字で特定する。掛け算か足し算で要素に分け、それぞれを実際のデータで測る。
2. その課題を解くと、どの KPI がどれだけ動くのかを定義する。課題が全体に占める割合が、動かせる幅の上限になる。
3. 定義した課題に対して、ソリューションの候補を出す。
4. 候補ごとに、課題のうち解消できる割合を掛けて効果を見積もる。解消できる割合は1つの値に決めず、上限と下限の幅で見積もる。
5. 見積もりが目標と開発コストに見合う候補を選ぶ。見合う候補がなければ開発に入らず、課題を選び直す。
6. 実施後に見積もりと実績を比べ、外れた仮定を次の見積もりに反映する。

## 参考

- Ryseff, J., De Bruhl, B. F., & Newberry, S. J. (2024). The Root Causes of Failure for Artificial Intelligence Projects and How They Can Succeed. *RAND Corporation*, RR-A2680-1.
- MIT NANDA (2025). The GenAI Divide: State of AI in Business 2025.
- Kohavi, R., et al. (2009). Online Experimentation at Microsoft.
- Kohavi, R., et al. (2013). Online Controlled Experiments at Large Scale. *KDD 2013*.
- Shopify Engineering. Shopify's Data Guide to Opportunity Sizing.
- Amdahl, G. M. (1967). Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities. *AFIPS Spring Joint Computer Conference*.
