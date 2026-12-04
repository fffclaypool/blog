---
layout: post
title: "A/B テスト設計：最小検出効果、ランダム化の単位、停止条件、主要指標と監視指標"
description: "A/B テストの結果を信頼できるかどうかは、始める前の設計で決まる。EC の検索を例に、検出できる差と必要なサンプル数、ランダム化の単位、期間と停止条件、主要指標と監視指標の決め方を整理する。"
date: 2026-12-04 01:00:00
lang: ja
ref: experiment-design
permalink: /ja/experiment-design/
translation: /en/experiment-design/
translation_label: "English"
---

施策が KPI を動かしたかどうかは、A/B テストで確かめられる。ただし、その結果を信頼できるかどうかは、実験を始める前に決めた内容に左右される。サンプルが足りなければ、効果のある施策でも「有意な差なし」という結果が出る。途中で結果を見て止めれば、効果のない施策でも「有意な差あり」という結果が出やすい。

この記事では、EC の検索を例に、A/B テストが必要な理由と、テストを始める前に決めることを整理する。

## A/B テストが必要な理由

施策の効果は、公開の前後で KPI を比べるだけでは分からない。同じ時期に、季節の変化、セール、ほかの施策の公開が重なると、KPI の変化のうちどれだけがその施策によるものかを切り分けられない。

A/B テストでは、利用者をランダムに2つの群に分け、片方にだけ施策を適用する。季節やセールの影響は両方の群に同じようにかかるので、群の間の差は施策によるものと判断できる。

事前の予想やオフラインの評価は、A/B テストの代わりにならない。

- Microsoft は、対照実験で評価したアイデアのうち、指標を改善できたものは3分の1に満たなかったと報告している。作る前に効くと考えていた施策の多くは、実際には効いていない。
- Booking.com は、機械学習モデルのオフラインの評価指標の改善と、オンラインの成果の改善との間に、相関が見られなかったと報告している。オフラインで良くなったモデルが、利用者の行動を変えるとは限らない。

## 検出できる差を先に計算する

A/B テストで検出できる差には下限がある。この下限を最小検出効果（MDE）と呼ぶ。真の効果が MDE より小さい施策は、効果があっても「有意な差なし」という結果になりやすい。

MDE は、サンプル数と指標のばらつきから、実験の前に計算できる。有意水準を5%（両側）、検出力を80%とすると、1群あたりに必要なサンプル数 $$n$$ は次の式で近似できる。この式は、Kohavi らの書籍で経験則として紹介されている。$$\delta$$ は検出したい差、$$\sigma^2$$ は指標の分散を表す。

$$
n \approx \frac{16\,\sigma^2}{\delta^2}
$$

CVR のような割合の指標では、割合を $$p$$ として $$\sigma^2 = p(1-p)$$ で計算する。検出力80%は、真の差が $$\delta$$ のときに、5回のうち4回は有意な差として検出できることを意味する。

CVR が3.0%の検索で、3.0%と3.1%の差にあたる0.1pt を検出したい場合を計算する。割合を小数に直して、$$p = 0.03$$、$$\delta = 0.001$$ を式に入れる。

$$
\sigma^2 = 0.03 \times 0.97 = 0.0291
$$

$$
n \approx \frac{16 \times 0.0291}{0.001^2} = 465{,}600
$$

1群あたり約47万件、2つの群の合計で約93万件の検索が必要になる。

必要なサンプル数は $$\delta$$ の2乗に反比例する。検出したい差が半分になると、必要なサンプル数は4倍に増える。同じ CVR で0.05pt の差を検出するには、1群あたり約186万件が必要になる。

式を $$\delta$$ について解くと、集められるサンプル数から MDE を計算できる。

$$
\delta \approx \sqrt{\frac{16\,\sigma^2}{n}}
$$

1群あたり42万件を集められる場合は、次の計算で MDE が約0.1pt と分かる。

$$
\delta \approx \sqrt{\frac{16 \times 0.0291}{420{,}000}} \approx 0.00105
$$

### 見積もった効果と MDE を比べる

EC の検索を例に、施策ごとに見積もった効果を MDE と比べる。検索あたりの CVR は3.0%で、施策の候補が2つあるとする。以下の数字は説明用の仮の値で、実際の事例のものではない。

- A は、表記ゆれを補正して、結果が0件になる検索を減らす。0件の検索は検索全体の4%を占める。その半分で結果が出るようになり、結果が出た検索の3.0%が購入に至ると仮定すると、CVR の改善は4% × 0.5 × 3.0% = 0.06pt と見積もれる。
- B は、ランキングを改善して、結果は出ているのに1件もクリックされない検索を減らす。この検索は検索全体の46%を占める。その1割がクリックされるようになり、クリックされた検索の6.0%が購入に至ると仮定すると、CVR の改善は46% × 0.1 × 6.0% = 0.28pt と見積もれる。

この見積もりを $$\delta$$ に入れると、必要なサンプル数が決まる。

| 施策 | 見積もった改善幅 | 1群あたりに必要な検索数 |
| --- | --- | --- |
| B：ランキングの改善 | 0.28pt | 約5.9万件 |
| 比較用 | 0.10pt | 約47万件 |
| A：表記ゆれの補正 | 0.06pt | 約129万件 |

1日の検索が6万件あり、2群に半分ずつ割り当てるとする。2週間で1群あたり42万件が集まるので、この期間の MDE は上で計算した約0.1pt になる。B の見積もりは MDE を上回っていて、2週間の実験で検出できる。A の見積もりは MDE を下回っていて、検出には約6週間かかる。

<figure>
<svg viewBox="0 0 720 300" role="img" aria-label="実験の期間と最小検出効果の関係" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="70" y1="197.5" x2="690" y2="197.5" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="201.5" font-size="12" fill="#636363" text-anchor="end">0.1</text><line x1="70" y1="145.0" x2="690" y2="145.0" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="149.0" font-size="12" fill="#636363" text-anchor="end">0.2</text><line x1="70" y1="92.5" x2="690" y2="92.5" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="96.50000000000003" font-size="12" fill="#636363" text-anchor="end">0.3</text><line x1="70" y1="40.0" x2="690" y2="40.0" stroke="#d4d4d4" stroke-width="1"/><text x="62" y="44.0" font-size="12" fill="#636363" text-anchor="end">0.4</text><text x="62" y="254" font-size="12" fill="#636363" text-anchor="end">0</text><line x1="158.6" y1="250" x2="158.6" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="158.6" y="270" font-size="12" fill="#636363" text-anchor="middle">7</text><line x1="247.1" y1="250" x2="247.1" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="247.1" y="270" font-size="12" fill="#636363" text-anchor="middle">14</text><line x1="335.7" y1="250" x2="335.7" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="335.7" y="270" font-size="12" fill="#636363" text-anchor="middle">21</text><line x1="424.3" y1="250" x2="424.3" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="424.3" y="270" font-size="12" fill="#636363" text-anchor="middle">28</text><line x1="512.9" y1="250" x2="512.9" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="512.9" y="270" font-size="12" fill="#636363" text-anchor="middle">35</text><line x1="601.4" y1="250" x2="601.4" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="601.4" y="270" font-size="12" fill="#636363" text-anchor="middle">42</text><line x1="690.0" y1="250" x2="690.0" y2="255" stroke="#1c1c1c" stroke-width="1"/><text x="690.0" y="270" font-size="12" fill="#636363" text-anchor="middle">49</text><line x1="70" y1="40" x2="70" y2="250" stroke="#1c1c1c" stroke-width="1"/><line x1="70" y1="250" x2="690" y2="250" stroke="#1c1c1c" stroke-width="1"/><line x1="247.1" y1="40" x2="247.1" y2="250" stroke="#9a9a9a" stroke-width="1" stroke-dasharray="3 3"/><text x="253.14285714285714" y="50" font-size="12" fill="#636363">2週間</text><line x1="70" y1="103.0" x2="690" y2="103.0" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="6 4"/><text x="686" y="97.0" font-size="12.5" fill="#1c1c1c" text-anchor="end">B の見積もり0.28pt</text><line x1="70" y1="218.5" x2="690" y2="218.5" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="6 4"/><text x="686" y="212.5" font-size="12.5" fill="#1c1c1c" text-anchor="end">A の見積もり0.06pt</text><polyline points="82.7,43.2 85.8,65.0 89.0,81.1 92.1,93.7 95.3,103.8 98.5,112.1 101.6,119.2 104.8,125.3 108.0,130.6 111.1,135.3 114.3,139.4 117.4,143.2 120.6,146.6 123.8,149.7 126.9,152.5 130.1,155.1 133.3,157.5 136.4,159.7 139.6,161.8 142.8,163.7 145.9,165.6 149.1,167.3 152.2,168.9 155.4,170.4 158.6,171.8 161.7,173.2 164.9,174.5 168.1,175.7 171.2,176.9 174.4,178.0 177.6,179.1 180.7,180.1 183.9,181.1 187.0,182.0 190.2,182.9 193.4,183.8 196.5,184.6 199.7,185.4 202.9,186.2 206.0,186.9 209.2,187.6 212.3,188.3 215.5,189.0 218.7,189.7 221.8,190.3 225.0,190.9 228.2,191.5 231.3,192.1 234.5,192.6 237.7,193.2 240.8,193.7 244.0,194.2 247.1,194.7 250.3,195.2 253.5,195.7 256.6,196.1 259.8,196.6 263.0,197.0 266.1,197.5 269.3,197.9 272.4,198.3 275.6,198.7 278.8,199.1 281.9,199.5 285.1,199.8 288.3,200.2 291.4,200.6 294.6,200.9 297.8,201.3 300.9,201.6 304.1,201.9 307.2,202.2 310.4,202.6 313.6,202.9 316.7,203.2 319.9,203.5 323.1,203.8 326.2,204.0 329.4,204.3 332.6,204.6 335.7,204.9 338.9,205.1 342.0,205.4 345.2,205.7 348.4,205.9 351.5,206.2 354.7,206.4 357.9,206.6 361.0,206.9 364.2,207.1 367.3,207.3 370.5,207.6 373.7,207.8 376.8,208.0 380.0,208.2 383.2,208.4 386.3,208.6 389.5,208.8 392.7,209.0 395.8,209.2 399.0,209.4 402.1,209.6 405.3,209.8 408.5,210.0 411.6,210.2 414.8,210.4 418.0,210.6 421.1,210.7 424.3,210.9 427.4,211.1 430.6,211.3 433.8,211.4 436.9,211.6 440.1,211.8 443.3,211.9 446.4,212.1 449.6,212.2 452.8,212.4 455.9,212.5 459.1,212.7 462.2,212.9 465.4,213.0 468.6,213.1 471.7,213.3 474.9,213.4 478.1,213.6 481.2,213.7 484.4,213.9 487.6,214.0 490.7,214.1 493.9,214.3 497.0,214.4 500.2,214.5 503.4,214.7 506.5,214.8 509.7,214.9 512.9,215.0 516.0,215.2 519.2,215.3 522.3,215.4 525.5,215.5 528.7,215.6 531.8,215.8 535.0,215.9 538.2,216.0 541.3,216.1 544.5,216.2 547.7,216.3 550.8,216.4 554.0,216.6 557.1,216.7 560.3,216.8 563.5,216.9 566.6,217.0 569.8,217.1 573.0,217.2 576.1,217.3 579.3,217.4 582.4,217.5 585.6,217.6 588.8,217.7 591.9,217.8 595.1,217.9 598.3,218.0 601.4,218.1 604.6,218.2 607.8,218.3 610.9,218.4 614.1,218.5 617.2,218.6 620.4,218.6 623.6,218.7 626.7,218.8 629.9,218.9 633.1,219.0 636.2,219.1 639.4,219.2 642.6,219.3 645.7,219.3 648.9,219.4 652.0,219.5 655.2,219.6 658.4,219.7 661.5,219.8 664.7,219.8 667.9,219.9 671.0,220.0 674.2,220.1 677.3,220.1 680.5,220.2 683.7,220.3 686.8,220.4 690.0,220.5" fill="none" stroke="#1c1c1c" stroke-width="2.2"/><circle cx="95.3" cy="103.0" r="4" fill="#1c1c1c"/><circle cx="614.1" cy="218.5" r="4" fill="#1c1c1c"/><circle cx="247.1" cy="194.7" r="4" fill="#1c1c1c"/><text x="255.14285714285714" y="186.72342268193518" font-size="12.5" fill="#1c1c1c">2週間の MDE 約0.1pt</text><text x="103.3061224489796" y="121.0" font-size="12.5" fill="#1c1c1c">2日</text><text x="614.0816326530612" y="238.5" font-size="12.5" fill="#1c1c1c" text-anchor="middle">43日</text><text x="380.0" y="292" font-size="12.5" fill="#636363" text-anchor="middle">実験の期間（日）</text><text x="18" y="20" font-size="12.5" fill="#636363">MDE（pt）</text></svg>
<figcaption>実験の期間と MDE の関係。1日の検索が6万件、CVR が3.0%の場合。期間を4倍にしても、MDE は半分にしかならない。</figcaption>
</figure>

見積もりが MDE を下回る施策をそのまま実験すると、「有意な差なし」で終わる可能性が高い。この結果からは、効果がないのか、効果はあるのに検出できなかったのかを区別できない。実験を始める前に、次のどれを選ぶかを決めておく。

- 期間を延ばすか、施策に割り当てる割合を増やして、サンプル数を確保する。
- 次の節で述べるように、施策が届く検索だけを比べる。
- 実験せずに見送る。見積もりが目標に対して小さい施策は、検出できたとしても優先度が低い。

効果の見積もりは、施策を選ぶときだけでなく、実験が成立するかどうかを判定するときにも使える。見積もりの作り方は、[課題の大きさを測る記事](/blog/ja/problem-first-solution/)で扱った。

### 施策が届く検索だけを比べる

A の施策で結果が変わるのは、現行のシステムで0件になる検索だけで、検索全体の4%にあたる。残りの96%は両方の群で同じ結果を返す。この96%は群の間の差を生まず、ばらつきだけを増やす。

分析の対象を、施策が届く検索に絞ると、差を検出しやすくなる。0件の検索は、対照群では購入に至らないので CVR は0%になる。施策群では、半分で結果が出て、その3.0%が購入に至るという仮定から、CVR は0.5 × 3.0% = 1.5%になる。同じ有意水準と検出力でこの差を検出するには、0件の検索が1群あたり約500件あれば足りる。検索全体に直すと約1.3万件で、全体を比べる場合の約100分の1で済む。

絞り込むには、施策群の検索についても「現行のシステムなら0件だったか」を判定できなければならない。そのために、施策群でも現行のシステムの結果件数をログに残しておく。

絞り込んで差を検出できても、KPI 全体への効果は0.06pt のままで変わらない。課題が小さいという判断は、検出できるかどうかとは別に残る。

## ランダム化の単位を決める

### ユーザー、セッション、検索のどれで割り当てるか

A と B を割り当てる単位には、ユーザー、セッション、検索の3つの候補がある。

| 単位 | 利点 | 注意点 |
| --- | --- | --- |
| ユーザー | 同じ人に同じ体験が続く。数日にまたがる行動を測れる | 単位の数が少ない |
| セッション | 単位の数が増える | 同じ人が両方の群を体験する。前のセッションの影響が残る |
| 検索 | 単位の数が最も多い | 利用者が違いに気づく変更には使えない。あとで起きる購入と結びつけにくい |

画面の見た目のように利用者が気づく変更は、ユーザー単位で割り当てる。

割り当ての単位と集計の単位はそろえる。ユーザー単位で割り当てて検索単位の CVR を集計すると、同じユーザーの検索どうしは独立ではないので、上の式で計算した分散は実際より小さくなる。その結果、偶然の差を有意と判定しやすくなる。単位が異なる場合は、デルタ法やブートストラップで分散を計算する。

前の章の表は、検索単位で割り当てた場合の件数を示している。ユーザー単位で割り当てるなら、ユーザーごとの値の分散を使って計算し直す。

### 群どうしが影響し合う場合

A/B テストは、あるユーザーへの割り当てが、ほかのユーザーの結果に影響しないことを前提にしている。在庫や供給を利用者どうしで分け合うサービスでは、この前提が崩れる。

宿泊予約のマーケットプレイスで、施策群の利用者の予約が増えたとする。同じ物件は対照群の利用者からは予約できなくなり、対照群の予約は減る。群の間の差には、施策群の増加と対照群の減少の両方が含まれ、効果は実際より大きく見える。

Holtz らは Airbnb で、ユーザー単位の割り当てと、クラスタ単位の割り当てを同時に実施して比べた。ユーザー単位の割り当てで推定した効果のうち、32.6%は群どうしの影響による偏りだった。

対策には次の2つがある。

- クラスタ単位の割り当てでは、互いに影響しやすい単位をひとまとめにして割り当てる。Airbnb の実験では、似た物件をクラスタにまとめている。偏りは減るが、単位の数が減るので検出力は下がる。
- スイッチバックでは、地域と時間帯の組を単位にして、施策のありとなしを切り替える。DoorDash は、配達員への注文の割り当て方を比べるのにこの方法を使っている。同じ地域の配達員を2つの群に分けると、互いの結果に影響してしまう。スイッチバックでは、時間帯をまたいで残る効果や、利用者が慣れていく過程は測れない。

### ランキングの比較にはインターリービングを使える

検索や推薦のランキングを比べる場合は、インターリービングという方法を使える。2つのランキングの結果を1つのリストに混ぜて同じユーザーに見せ、どちらのランキングに由来する結果が選ばれたかを数える。同じユーザーの中で比べるので、ユーザーによるばらつきが打ち消される。

Netflix は、同じ検出力を得るのに必要なユーザー数が、A/B テストの100分の1以下で済んだと報告している。

インターリービングで分かるのは、どちらの結果が選ばれやすいかに限られる。購入額や継続率のような KPI は測れない。Netflix は、多くの候補をインターリービングで絞り込み、残った候補だけを A/B テストにかけている。オフラインの評価で良くなったランキングが、実際の利用者にも選ばれるかどうかを、少ないトラフィックで確かめる用途にも使える。

<figure>
<svg viewBox="0 0 720 246" role="img" aria-label="ユーザー単位の割り当て、スイッチバック、インターリービングの違い" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="120.0" y="20" font-size="14" fill="#1c1c1c" text-anchor="middle" font-weight="600">ユーザー単位の割り当て</text><rect x="12" y="32" width="216" height="150" fill="#f5f5f3" stroke="#b8b8b8" stroke-width="1"/><text x="120.0" y="202" font-size="12" fill="#636363" text-anchor="middle">ユーザーごとに A か B を割り当てる</text><text x="360.0" y="20" font-size="14" fill="#1c1c1c" text-anchor="middle" font-weight="600">スイッチバック</text><rect x="252" y="32" width="216" height="150" fill="#f5f5f3" stroke="#b8b8b8" stroke-width="1"/><text x="360.0" y="202" font-size="12" fill="#636363" text-anchor="middle">地域と時間帯の組ごとに切り替える</text><text x="600.0" y="20" font-size="14" fill="#1c1c1c" text-anchor="middle" font-weight="600">インターリービング</text><rect x="492" y="32" width="216" height="150" fill="#f5f5f3" stroke="#b8b8b8" stroke-width="1"/><text x="600.0" y="202" font-size="12" fill="#636363" text-anchor="middle">1つのリストに A と B の結果を混ぜる</text><circle cx="45" cy="62" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="75" cy="62" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="105" cy="62" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="135" cy="62" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="165" cy="62" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="195" cy="62" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="45" cy="107" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="75" cy="107" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="105" cy="107" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="135" cy="107" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="165" cy="107" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="195" cy="107" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="45" cy="152" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="75" cy="152" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="105" cy="152" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="135" cy="152" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="165" cy="152" r="10" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><circle cx="195" cy="152" r="10" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><text x="286" y="69" font-size="11.5" fill="#636363" text-anchor="end">地域1</text><rect x="292" y="52" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="319" y="52" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="346" y="52" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="373" y="52" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="400" y="52" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="427" y="52" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="286" y="99" font-size="11.5" fill="#636363" text-anchor="end">地域2</text><rect x="292" y="82" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="319" y="82" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="346" y="82" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="373" y="82" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="400" y="82" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="427" y="82" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="286" y="129" font-size="11.5" fill="#636363" text-anchor="end">地域3</text><rect x="292" y="112" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="319" y="112" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="346" y="112" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="373" y="112" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><rect x="400" y="112" width="27" height="26" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><rect x="427" y="112" width="27" height="26" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><line x1="292" y1="150" x2="452" y2="150" stroke="#1c1c1c" stroke-width="1"/><path d="M450 146 L458 150 L450 154 Z" fill="#1c1c1c"/><text x="373" y="168" font-size="11.5" fill="#636363" text-anchor="middle">時間帯</text><text x="526" y="56.0" font-size="11.5" fill="#636363" text-anchor="end">1位</text><rect x="534" y="42.0" width="150" height="18" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="55.5" font-size="11.5" fill="#ffffff" text-anchor="middle">B の結果</text><text x="526" y="78.5" font-size="11.5" fill="#636363" text-anchor="end">2位</text><rect x="534" y="64.5" width="150" height="18" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="78.0" font-size="11.5" fill="#1c1c1c" text-anchor="middle">A の結果</text><text x="526" y="101.0" font-size="11.5" fill="#636363" text-anchor="end">3位</text><rect x="534" y="87.0" width="150" height="18" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="100.5" font-size="11.5" fill="#ffffff" text-anchor="middle">B の結果</text><text x="526" y="123.5" font-size="11.5" fill="#636363" text-anchor="end">4位</text><rect x="534" y="109.5" width="150" height="18" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="123.0" font-size="11.5" fill="#1c1c1c" text-anchor="middle">A の結果</text><text x="526" y="146.0" font-size="11.5" fill="#636363" text-anchor="end">5位</text><rect x="534" y="132.0" width="150" height="18" fill="#ffffff" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="145.5" font-size="11.5" fill="#1c1c1c" text-anchor="middle">A の結果</text><text x="526" y="168.5" font-size="11.5" fill="#636363" text-anchor="end">6位</text><rect x="534" y="154.5" width="150" height="18" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="609" y="168.0" font-size="11.5" fill="#ffffff" text-anchor="middle">B の結果</text><rect x="270" y="222" width="14" height="14" fill="#ffffff" stroke="#1c1c1c" stroke-width="1.2"/><text x="290" y="234" font-size="12.5" fill="#1c1c1c">A（現行）</text><rect x="372" y="222" width="14" height="14" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1.2"/><text x="392" y="234" font-size="12.5" fill="#1c1c1c">B（施策）</text></svg>
<figcaption>割り当て方の違い。スイッチバックは地域と時間帯の組に、インターリービングはリストの中の順位に A と B を割り当てる。</figcaption>
</figure>

## 期間と停止条件を決める

### 期間は1週間の倍数にする

平日と週末では、利用者の構成も行動も違う。必要なサンプル数が3日で集まる場合でも、1週間は続ける。期間は1週間の倍数にして、どの曜日も同じ回数だけ含める。

次の2つも、期間を決めるときに考える。

- 変更の直後は、目新しさでクリックが増えたり、慣れないために減ったりする。効果を日ごとに並べて、落ち着いたあとの値で判断する。
- セールや大型の販促と重なる期間は、利用者の構成も行動も普段と違う。その期間の結果が普段にも当てはまるとは限らないので、重なる期間を避けるか、普段の期間を含むように延ばす。

### 途中で結果を見て止めない

有意水準の5%は、決めておいたサンプル数に達した時点で、1回だけ判定する場合の値を表す。毎日結果を見て、有意になった時点で止めると、効果のない施策を「有意な差あり」と判定する割合が増える。

差がない2つの群でも、観測される差は偶然で日ごとに上下する。1回だけ判定する場合は、その時点で偶然に基準を超えている割合が5%になる。毎日判定する場合は、期間中のどこかで一度でも基準を超えれば「有意な差あり」になるので、割合は5%より大きくなる。

Armitage らは、差がない2つの群を等しい間隔で繰り返し判定し、一度でも有意になったら止める場合について、有意と判定される割合を計算している。判定が1回なら5%のままで、5回では14.2%、10回では19.3%、20回では24.8%に増える。2週間の実験を毎日判定すると、およそ5回に1回は、効果のない施策を「有意な差あり」と判定することになる。

<figure>
<svg viewBox="0 0 720 250" role="img" aria-label="判定の回数と、差がないのに有意と判定する割合" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="90" y1="171.7" x2="690" y2="171.7" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="175.66666666666666" font-size="12" fill="#636363" text-anchor="end">5%</text><line x1="90" y1="143.3" x2="690" y2="143.3" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="147.33333333333334" font-size="12" fill="#636363" text-anchor="end">10%</text><line x1="90" y1="115.0" x2="690" y2="115.0" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="119.0" font-size="12" fill="#636363" text-anchor="end">15%</text><line x1="90" y1="86.7" x2="690" y2="86.7" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="90.66666666666667" font-size="12" fill="#636363" text-anchor="end">20%</text><line x1="90" y1="58.3" x2="690" y2="58.3" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="62.333333333333314" font-size="12" fill="#636363" text-anchor="end">25%</text><line x1="90" y1="30.0" x2="690" y2="30.0" stroke="#d4d4d4" stroke-width="1"/><text x="82" y="34.0" font-size="12" fill="#636363" text-anchor="end">30%</text><rect x="130" y="171.7" width="64" height="28.3" fill="#9a9a9a"/><text x="162" y="164.66666666666666" font-size="13" fill="#1c1c1c" text-anchor="middle">5.0%</text><text x="162" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">1回</text><rect x="246" y="153.0" width="64" height="47.0" fill="#1c1c1c"/><text x="278" y="145.96666666666667" font-size="13" fill="#1c1c1c" text-anchor="middle">8.3%</text><text x="278" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">2回</text><rect x="362" y="119.5" width="64" height="80.5" fill="#1c1c1c"/><text x="394" y="112.53333333333333" font-size="13" fill="#1c1c1c" text-anchor="middle">14.2%</text><text x="394" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">5回</text><rect x="478" y="90.6" width="64" height="109.4" fill="#1c1c1c"/><text x="510" y="83.63333333333334" font-size="13" fill="#1c1c1c" text-anchor="middle">19.3%</text><text x="510" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">10回</text><rect x="594" y="59.5" width="64" height="140.5" fill="#1c1c1c"/><text x="626" y="52.46666666666667" font-size="13" fill="#1c1c1c" text-anchor="middle">24.8%</text><text x="626" y="220" font-size="12.5" fill="#1c1c1c" text-anchor="middle">20回</text><line x1="90" y1="171.7" x2="690" y2="171.7" stroke="#1c1c1c" stroke-width="1" stroke-dasharray="6 4"/><line x1="90" y1="200" x2="690" y2="200" stroke="#1c1c1c" stroke-width="1"/><text x="390" y="242" font-size="12.5" fill="#636363" text-anchor="middle">結果を判定した回数</text></svg>
<figcaption>差がない2つの群を等しい間隔で繰り返し判定したときに、一度でも有意と判定される割合。破線は設定した有意水準を示す。Armitage et al. (1969) の値による。</figcaption>
</figure>

対策には次の2つがある。

- 期間とサンプル数を先に決め、その時点まで主要指標を判定しない。途中で見るのは、次の章で述べる監視指標と割り当ての比率に限る。
- 途中で止める可能性があるなら、何度判定しても誤判定の割合が保たれる検定を使う。群逐次検定では、判定の回数と各回の基準を先に決める。Johari らが提案した always-valid p 値は、いつ判定しても誤判定の割合が保たれ、Optimizely の実験基盤に実装されている。

群逐次検定も always-valid p 値も、1回だけ判定する場合より、同じ差を検出するのに多くのサンプルを必要とする。

## 主要指標と監視指標を決め、割り当てを点検する

### 判断に使う指標は1つに絞る

多くの指標を並べて、どれか1つでも有意なら成功と判断すると、指標の数だけ誤判定の機会が増える。20個の指標を有意水準5%で判定すると、施策に効果がなくても、平均して1個は有意になる。

実験の前に、指標を役割で分けておく。

- 主要指標は、施策を公開するかどうかの判断に使う。1つに絞り、必要なサンプル数はこの指標で計算する。
- 監視指標は、悪化させてはいけない数字を表す。表示速度、エラー率、返品率などが該当する。悪化を許容する幅と、超えたら実験を止める基準を決めておく。
- 補助指標は、結果を解釈するために見る。クリック率、購入率、購入単価のような、主要指標の構成要素を記録する。公開するかどうかの判断には使わない。

複数の指標の釣り合いで判断したい場合は、重みを付けて1つにまとめた指標を主要指標にする。Kohavi らはこれを OEC（Overall Evaluation Criterion）と呼んでいる。重みは実験の前に決める。

### A/A テストで実験の仕組みを確かめる

A/A テストでは、両方の群に同じものを出す。差がないことが分かっているので、結果がそのとおりになるかどうかで、割り当てと集計の仕組みを点検できる。新しい実験基盤や新しい指標を使い始める前に実施する。

A/A テストでは、次の3つを確かめる。

- 割り当ての比率が設定どおりになっているか。同じものを出しているのに比率がずれるなら、割り当てか、ログの収集に問題がある。
- 有意になる割合が有意水準と合っているか。A/A テストを繰り返すと、有意になるのは約5%のはずで、これより多ければ分散を実際より小さく見積もっている。割り当ての単位と集計の単位がそろっていない場合に起きやすい。
- 指標の分散がどれだけあるか。必要なサンプル数の式に入れる $$\sigma^2$$ を、実際のデータから求められる。

Kohavi らは、過去のデータを何通りにも分け直して A/A テストを繰り返し、p 値が偏りなく分布するかを確かめる方法を紹介している。実際のトラフィックを使わずに、集計の仕組みを点検できる。

### 実験ごとに割り当ての比率を確かめる

A/A テストで仕組みを確かめたあとでも、個々の実験で比率がずれることがある。半分ずつ割り当てたのに、集計に残った件数が半分ずつになっていない状態を、サンプル比率の不一致（SRM）と呼ぶ。

5万件ずつになる設定で、50,500件と49,500件が残ったとする。差は1%しかないが、カイ二乗検定の p 値は約0.002で、偶然とは考えにくい。片方の群から、特定の利用者や特定の状況のデータが抜けている可能性が高い。片方の群だけで起きるエラー、リダイレクトによる離脱、ボットを除く処理の偏りなどが原因になる。

SRM が見つかった実験では、残ったデータが2つの群で同じ条件になっていないので、指標の差を判断に使わない。先に原因を調べる。Fabijan らによると、Microsoft では A/B テストの約6%で SRM が見つかっている。

## 実験を始める前に書いておく項目

実験の前に、次の項目を文書に書いておく。結果を見たあとで、指標や基準を都合よく変えることを防げる。

| 項目 | 書く内容 |
| --- | --- |
| 仮説と見積もり | どの課題に効き、主要指標がどれだけ動くと見積もっているか |
| 主要指標 | 判断に使う1つの指標と、集計の単位 |
| MDE とサンプル数 | 見積もった効果を検出できるサンプル数と、その計算 |
| ランダム化の単位 | ユーザー、セッション、検索、クラスタ、時間帯のどれか。群どうしの影響の有無 |
| 期間 | 1週間の倍数の日数。重なるセールや販促の有無 |
| 停止条件 | 判定する時点。途中で止める場合は、使う検定 |
| 監視指標 | 悪化を許容する幅と、実験を止める基準 |
| 点検 | A/A テストの結果。SRM の検定。施策が届いた割合 |
| 結果ごとの判断 | どの結果なら公開するか、見送るか、追加で調べるか |

## 参考

- Kohavi, R., Tang, D., & Xu, Y. (2020). Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing. *Cambridge University Press*.
- Deng, A., Knoblich, U., & Lu, J. (2018). Applying the Delta Method in Metric Analytics: A Practical Guide with Novel Ideas. *KDD 2018*.
- Holtz, D., et al. (2025). Reducing Interference Bias in Online Marketplace Experiments Using Cluster Randomization: Evidence from a Pricing Meta-Experiment on Airbnb. *Management Science*.
- Kastelman, D., & Ramesh, R. (2018). Switchback Tests and Randomized Experimentation Under Network Effects at DoorDash. *DoorDash Engineering Blog*.
- Netflix Technology Blog (2017). Innovating Faster on Personalization Algorithms at Netflix Using Interleaving.
- Johari, R., Koomen, P., Pekelis, L., & Walsh, D. (2017). Peeking at A/B Tests: Why It Matters, and What to Do About It. *KDD 2017*.
- Kohavi, R., et al. (2009). Online Experimentation at Microsoft.
- Bernardi, L., Mavridis, T., & Estevez, P. (2019). 150 Successful Machine Learning Models: 6 Lessons Learned at Booking.com. *KDD 2019*.
- Armitage, P., McPherson, C. K., & Rowe, B. C. (1969). Repeated Significance Tests on Accumulating Data. *Journal of the Royal Statistical Society, Series A*, 132(2), 235–244.
- Fabijan, A., et al. (2019). Diagnosing Sample Ratio Mismatch in Online Controlled Experiments: A Taxonomy and Rules of Thumb for Practitioners. *KDD 2019*.
