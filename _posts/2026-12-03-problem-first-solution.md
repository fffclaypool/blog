---
layout: post
title: "ソリューション駆動課題解決という罠：KPI の構造を把握せずに作り始めると何が起きるか"
description: "ソリューションを起点に取り組みを始めると、KPI をどれだけ動かせるのかを見積もらないまま開発が進み、十分な事業成果が出ないことがある。経理チームの請求書処理を例に、KPI を分解して課題を特定し、効果を見積もってからソリューションを選ぶ進め方を整理する。"
date: 2026-12-03 12:00:00
lang: ja
ref: problem-first-solution
permalink: /ja/problem-first-solution/
translation: /en/problem-first-solution/
translation_label: "English"
---

「LLM を使って何かできないか」「最先端の AI エージェントを導入したい」のように、ソリューションを起点に取り組みが始まることがある。KPI が決まっている場合でも、KPI が動かない原因を確かめないまま、手元にある打ち手から着手することがある。どちらの場合も、解こうとしている課題が十分に大きいのか、そもそも存在するのかが分からないまま開発が進む。こうした進め方を、ソリューション駆動の課題解決と呼ぶことにする。

この記事では、2つの例でその結果を示したあと、課題を起点にした進め方を整理する。先に KPI を分解して課題を特定し、その課題を解くと KPI がどれだけ動くのかを見積もってから、ソリューションを考える。例には、経理チームの請求書処理を使う。

## 例：請求書の読み取りで、修正率が下がらなかった

KPI も目標も決まっていたのに、原因を確かめないまま打ち手を決めた例から始める。

経理チームが、取引先から届く請求書を LLM で読み取り、会計システムに登録している。読み取った結果は担当者が確認し、誤りがあれば修正する。修正が入る割合（修正率）は30%で、目標は15%だった。数字は説明用の仮の値で、実際の事例のものではない。

チームは、修正が多いのは読み取りの精度が低いからだと考えた。モデルを替え、プロンプトを直し、評価セットの正解率を92%から96%に上げた。それでも、3か月後の修正率は28%だった。

担当者がなぜ修正したのかは、誰も数えていなかった。システムに残るのは修正の前後の値だけで、理由は記録されない。修正された200件を担当者と一緒に読んで分類すると、内訳は次のようになった。

| 修正の原因 | 例 | 修正に占める割合 | 修正率のうち |
| --- | --- | --- | --- |
| 取引先マスタとの不一致 | 請求書は「山田商事株式会社」、社内の登録は「（株）山田商事」 | 40% | 12pt |
| 請求書そのものの誤りや不備 | 合計金額が合わない、請求書番号がない | 20% | 6pt |
| モデルの読み取りミス | 「8」を「3」と読む | 15% | 4.5pt |
| 社内ルールの適用 | 勘定科目や税区分を担当者が入れ直す | 15% | 4.5pt |
| 判別できない | 記録からは理由が分からない | 10% | 3pt |

<figure>
<svg viewBox="0 0 720 196" role="img" aria-label="修正された200件の原因の内訳" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="250" y="31" text-anchor="end" font-size="13" fill="#1c1c1c">取引先マスタとの不一致</text><rect x="262" y="14" width="360" height="24" fill="#9a9a9a"/><text x="632" y="31" font-size="13" fill="#1c1c1c">40%</text><text x="250" y="67" text-anchor="end" font-size="13" fill="#1c1c1c">請求書そのものの誤りや不備</text><rect x="262" y="50" width="180" height="24" fill="#9a9a9a"/><text x="452" y="67" font-size="13" fill="#1c1c1c">20%</text><text x="250" y="103" text-anchor="end" font-size="13" fill="#1c1c1c">モデルの読み取りミス</text><rect x="262" y="86" width="135" height="24" fill="#1c1c1c"/><text x="407" y="103" font-size="13" fill="#1c1c1c">15%</text><text x="250" y="139" text-anchor="end" font-size="13" fill="#1c1c1c">社内ルールの適用</text><rect x="262" y="122" width="135" height="24" fill="#9a9a9a"/><text x="407" y="139" font-size="13" fill="#1c1c1c">15%</text><text x="250" y="175" text-anchor="end" font-size="13" fill="#1c1c1c">判別できない</text><rect x="262" y="158" width="90" height="24" fill="#9a9a9a"/><text x="362" y="175" font-size="13" fill="#1c1c1c">10%</text></svg>
<figcaption>修正された200件の原因の内訳。黒は、最初の取り組みが対象にしていた原因を示す。</figcaption>
</figure>

モデルの読み取りミスは修正の15%で、修正率に直すと4.5pt しかない。すべて解消しても、修正率は25.5%までしか下がらない。

最も多いのは、取引先マスタとの不一致だった。取引先マスタは、社内に登録してある取引先の一覧を指す。社名は正しく読み取れているのに、登録と書き方が違うために、担当者が選び直していた。読み取りミス以外の原因は、読み取りの精度を上げても減らない。

内訳が分からなかったのは、分類に手間がかかるからでもある。原因が重なる件や、読む人によって分類が割れる件があり、1割は判別できなかった。分類が後回しになる間に、原因を確かめないまま打ち手だけが増えていった。

## 例：解こうとした課題が存在しなかった

課題が小さいのではなく、存在しないこともある。同じ経理チームが、請求書の二重払いを防ぐツールを作った。この例の数字も仮の値である。

取引先から、同じ請求書が2回届くことがある。メールと郵送の両方で届く場合や、再送される場合がこれにあたる。両方を処理すると、同じ代金を2回支払ってしまう。数年前には実際に二重払いが起きていて、チームの誰もが覚えていた。請求書の読み取りに続く LLM の使い道を探していたとき、この二重払いの防止が候補に挙がった。そこで、支払いの前に登録済みの請求書どうしを比べ、同じものがあれば警告するツールを LLM で作った。PoC では、過去のデータにわざと混ぜた重複の95%を見つけられた。

ところが、導入後は警告が月に1件も出なかった。

調べると、会計システムは、その後の更新で重複を防ぐようになっていた。同じ取引先の同じ請求書番号は、登録しようとしても受け付けられない。重複はそもそも登録されないので、ツールが比べる請求書の中に、同じものは含まれていなかった。受け付けられなかった請求書は記録に残らないので、防がれた二重払いの件数は誰にも見えていなかった。

こうした見落としは、不注意でなくても起きる。会計システムの更新は情報システム部門が担当していて、重複を防ぐ機能のことは経理の側に伝わっていなかった。検討の場では、どう検知するか、精度は足りるかという手段の議論に時間が使われた。二重払いが今も起きているのかは全員が前提にしていて、確かめる担当は決まっていなかった。

過去1年に二重払いが実際に何件起きたかを数えていれば、0件だと分かった。PoC が確かめたのは、ツールが重複を見つけられるかどうかで、本番で重複が見逃されているかどうかではなかった。

## ソリューション起点の進め方に共通する問題

2つの例は、打ち手を先に決め、課題の大きさをあとから知った点で共通している。こうした取り組みは、成果につながりにくい。RAND の調査（Ryseff et al., 2024）は、AI プロジェクトの経験者65人へのインタビューから失敗の原因を整理している。最も多かった原因として、解くべき課題が誤解されたまま、あるいは正しく伝わらないままプロジェクトが進むことを挙げている。利用者の課題を解くことよりも、最新の技術を使うことに関心が向くことも、原因の1つに挙げている。

<figure>
<svg viewBox="0 0 720 200" role="img" aria-label="ソリューション起点と課題起点の進め方の違い" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="10" y="28" font-size="14" font-weight="600" fill="#1c1c1c">ソリューション起点</text><rect x="10" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="68" text-anchor="middle" font-size="13" fill="#1c1c1c">ソリューションを決める</text><line x1="173" y1="63" x2="182" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M181 59 L187 63 L181 67 Z" fill="#1c1c1c"/><rect x="190" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="68" text-anchor="middle" font-size="13" fill="#1c1c1c">使える場所を探す</text><line x1="353" y1="63" x2="362" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M361 59 L367 63 L361 67 Z" fill="#1c1c1c"/><rect x="370" y="40" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="68" text-anchor="middle" font-size="13" fill="#1c1c1c">開発する</text><line x1="533" y1="63" x2="542" y2="63" stroke="#1c1c1c" stroke-width="1"/><path d="M541 59 L547 63 L541 67 Z" fill="#1c1c1c"/><rect x="550" y="40" width="160" height="46" fill="none" stroke="#636363" stroke-width="1" stroke-dasharray="4 3"/><text x="630" y="68" text-anchor="middle" font-size="13" fill="#636363">成果が出ない</text><text x="10" y="128" font-size="14" font-weight="600" fill="#1c1c1c">課題起点</text><rect x="10" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="90" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">課題を特定する</text><line x1="173" y1="163" x2="182" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M181 159 L187 163 L181 167 Z" fill="#1c1c1c"/><rect x="190" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="270" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">動かす KPI と幅を決める</text><line x1="353" y1="163" x2="362" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M361 159 L367 163 L361 167 Z" fill="#1c1c1c"/><rect x="370" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="450" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">ソリューションを選ぶ</text><line x1="533" y1="163" x2="542" y2="163" stroke="#1c1c1c" stroke-width="1"/><path d="M541 159 L547 163 L541 167 Z" fill="#1c1c1c"/><rect x="550" y="140" width="160" height="46" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="630" y="168" text-anchor="middle" font-size="13" fill="#1c1c1c">開発し、実績と比べる</text></svg>
<figcaption>ソリューション起点と課題起点の進め方の違い。課題起点では、ソリューションを考える前に、解く課題と、それで動く KPI の幅が決まっている。</figcaption>
</figure>

ソリューション起点の進め方には、次の3つの問題がある。

### 解く課題を後から探すことになる

ソリューションが先に決まっていると、検討は「これをどこに使えるか」から始まる。選ばれるのはそのソリューションが得意な場所で、KPI への影響が大きい場所とは限らない。

2つ目の例では、重複の検知なら LLM でできるという見込みから対象が決まった。二重払いが実際に何件起きているのかは、導入したあとに初めて調べられた。

### 課題の大きさより先に、実現できるかを検証する

ソリューション起点の検証は、「作れるか」「精度が出るか」から始まる。PoC で高い精度が出ると、取り組みはうまく進んでいるように見える。1つ目の例の正解率96%も、2つ目の例の検知率95%も、ソリューションが動くことを示す数字だった。

PoC で確かめているのはソリューションが動くかどうかで、その課題が KPI 全体のどれだけを占めるのかは確かめていない。PoC がうまくいくと、そのまま開発が始まる。課題の大きさを測る機会がないまま、導入まで進んでしまう。

### 効果が出なくても、止める判断ができない

着手前に効果を見積もっていないと、実績が出たときに比べる基準がない。KPI が動かなくても、見込みが外れたのか、まだ改善が足りないのかを区別できない。

その結果、「精度を上げれば効くはず」という判断で改善が続く。1つ目の例では、修正率が動かないまま、正解率を上げる改善が3か月続いた。次の章で示すように、課題が小さければ、ソリューションの性能をいくら上げても KPI は動かない。

## 効果の上限は課題の大きさで決まる

課題は、KPI を分解して数字で特定する。「読み取りの精度が低い」では大きさが分からない。「修正の15%が、モデルの読み取りミスによるものだ」まで書くと、その課題が KPI 全体のどれだけを占めるのかが決まる。この割合が課題の大きさにあたる。修正率30%のうちの15%なので、修正率に直すと4.5pt になる。

ソリューションが KPI をどれだけ改善するかは、次の掛け算で見積もれる。

$$
\text{KPI の改善} = p \times s
$$

$$p$$ は課題が KPI 全体に占める割合、$$s$$ はその課題のうちソリューションで解消できる割合を表す。$$s$$ は最大でも1なので、KPI の改善は $$p$$ を超えない。全体の5%しか占めない課題を完全に解消しても、KPI は5%しか改善しない。課題が存在しなければ $$p$$ は0で、$$s$$ がどれだけ高くても改善は0になる。

この式は、並列計算のアムダールの法則と同じ形をしている。処理の一部をどれだけ速くしても、全体の高速化はその部分が占める割合で頭打ちになる。

ソリューションの性能をいくら上げても、$$s$$ しか変わらない。$$p$$ は対象にする課題を選んだ時点で決まるので、選ぶ前に測っておく必要がある。

$$p$$ を測るには、解く課題と、動かす KPI の両方が決まっている必要がある。ソリューション起点では、このどちらかが決まらないまま開発に入りやすい。

## 請求書の読み取りの例を、原因の内訳から見直す

同じ例を、課題を起点にしてやり直す。修正率30%を15%に下げるには、15pt を減らす必要がある。原因ごとに、修正率に占める大きさと、解消できる割合を掛けて効果を見積もる。

| 原因 | 修正率のうち | 手段 | 解消できる割合の仮定 | 見積もった削減 |
| --- | --- | --- | --- | --- |
| 取引先マスタとの不一致 | 12pt | 社名の表記の違いを吸収して照合する | 8割 | 9.6pt |
| 請求書そのものの誤りや不備 | 6pt | 誤りの多い取引先に、記載の様式を伝える | 3割 | 1.8pt |
| 社内ルールの適用 | 4.5pt | 取引先ごとに、前回の勘定科目と税区分を初期値にする | 6割 | 2.7pt |
| モデルの読み取りミス | 4.5pt | モデルとプロンプトを改善する（実施済み） | 5割 | 2.3pt |

4つを合わせると約16pt で、修正率は30%から約14%になり、目標に届く。削減の半分以上はマスタとの照合によるもので、すでに実施したモデルの改善は2pt あまりにとどまる。

請求書そのものの誤りは、読み取りの側では減らせない。取引先への働きかけで減る分だけを見込み、残りは必要な確認作業として、目標とは分けて扱う。

見積もりは仮定に左右される。解消できる割合が仮定の半分なら、修正率は22%にとどまる。開発の前に、修正された200件に照合の処理を当ててみるなど、小さな試行で割合を確かめておく。

この見積もりのもとになる原因の内訳は、次の手順で測る。

- 修正された結果から、200件ほどを無作為に抜き出す。200件あれば、各原因の割合は±7pt ほどの誤差で分かる。
- 担当者と一緒に1件ずつ読む。分類は先に決めず、50件ほど読んでから作る。
- 原因が重なる件は、処理の流れで最初に起きた原因に分類する。
- 2人が別々に分類し、食い違った件は分類の定義を見直す。
- 修正の画面に理由の選択肢を足し、以後は記録が残るようにする。

担当者の印象だけで内訳を決めるのは避ける。印象に残りやすい修正は、実際より多く感じやすい。

## 課題からソリューションを決める手順

進め方をまとめる。先に KPI を分解して課題を数字で特定し、その課題を解くと KPI がどれだけ動くのかを定義する。ソリューションを考えるのはそのあとで、候補ごとに効果を見積もり、目標に届くものを選ぶ。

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
- Amdahl, G. M. (1967). Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities. *AFIPS Spring Joint Computer Conference*.
