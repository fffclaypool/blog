---
layout: post
title: "検索ランキングのオフライン指標を上げても、オンライン KPI が上がらないのはなぜか"
description: "nDCG などのオフライン指標を上げても、CVR や売上といったオンライン KPI が上がらないことがある。Booking.com、Airbnb、IKEA の事例を紹介し、オンライン KPI を構成要素に分けて、オフライン指標がどの要素に効いていたかから原因を整理する。"
date: 2026-12-03
lang: ja
ref: offline-metrics-business-kpi
permalink: /ja/offline-metrics-business-kpi/
translation: /en/offline-metrics-business-kpi/
translation_label: "English"
---

検索ランキングの改善では、nDCG などのオフライン指標が上がったモデルを A/B テストにかける。ところが、オフライン指標は上がったのに、CVR や売上といったオンライン KPI が上がらないことがある。

この記事では、海外の企業が公開している、上がらなかった事例を先に紹介する。そのあと、オンライン KPI を構成要素に分け、オフライン指標の改善がどの要素に効いていたかを見て、上がらなかった原因を整理する。検索以外のドメインの事例を紹介したあと、オンライン KPI と連動するオフライン指標を設計する手順をまとめる。

## オフライン指標を上げてもオンライン KPI が上がらなかった事例

### Booking.com：改善幅に相関がない

Bernardi et al.（2019）は、Booking.com で運用している約150のモデルの経験をまとめた論文で、モデルの新旧比較23件を調べている。オフライン指標は、分類モデルなら AUC、ランキングモデルなら MRR を使う。オフライン指標の改善幅と、A/B テストで測った CVR の改善幅の相関係数は−0.1で、ほとんど相関がなかった。

著者らは、オフラインの性能は健全性の確認にすぎないと位置づけ、モデルの価値は A/B テストで測るとしている。

### IKEA：オフラインで改善し、A/B テストでは差が出ない

Agapaki と Gill（2026）は、IKEA.com の商品検索で、埋め込みモデルの学習データを改善した結果を報告している。オフラインでは、実ユーザーのクエリに対するカテゴリの正解率が平均で約2.6%改善した。ところが、3語以上のクエリを対象にした2週間の A/B テストでは、クリック率にもカート追加率にも有意差が出なかった。

### Airbnb：nDCG が上がっても予約は増えない

Airbnb の検索ランキングは、予約された物件を正解とする nDCG でオフライン評価をしている。公開されている論文には、nDCG と予約がずれた実験がいくつも載っている。

- 学習時のノイズの入れ方を工夫したモデルは、オフラインの nDCG が約1%上がったが、オンラインでは有意な改善がなかった（Haldar et al., 2019）。
- 予約と長時間の閲覧を同時に学習したモデルは、長時間の閲覧を大きく増やしたが、予約は変わらなかった（同）。
- 損失に価格の項を足したモデルは、オフラインの nDCG を元のモデルと同じ水準に保ったのに、予約が0.67%減った（Haldar et al., 2020）。

2025年の論文でも、nDCG の改善が予約の増加につながる場合とつながらない場合がある理由を、未解決の課題として挙げている。

## オンライン KPI を構成要素に分ける

3社の事例では、どれもオフライン指標は上がっている。それでもオンライン KPI が上がらないなら、オフライン指標を上げればオンライン KPI も上がる、という因果関係が成り立っていないことになる。

オフライン指標を上げる前に、その改善がオンライン KPI のどの部分に効くのかを確かめておく必要がある。そのために、オンライン KPI を構成要素に分ける。

検索経由の売上は、次の4つの掛け算で表せる。

$$
\text{売上} = \text{検索回数} \times \text{クリック率} \times \text{購入率} \times \text{購入単価}
$$

| 構成要素 | 意味 | 主に決まる場所 |
| --- | --- | --- |
| 検索回数 | 検索が実行された回数 | 集客、検索窓の配置 |
| クリック率 | 検索のうち、商品が1件以上クリックされた割合 | 候補の取得、ランキング、一覧の見せ方 |
| 購入率 | クリックされた検索のうち、購入に至った割合 | ランキング、商品ページ、価格、在庫 |
| 購入単価 | 購入1回あたりの金額 | 上位に並ぶ商品の価格帯 |

クリック率と購入率の積が、検索あたりの CVR にあたる。オンライン KPI が CVR や購入件数なら前の3つ、売上金額なら4つすべてが関係する。

検索の外にも要素がある。検索経由の売上が増えても、推薦や特集ページ経由の売上がその分減っていれば、サイト全体の売上は変わらない。

## オフライン指標が効く構成要素

オフライン指標の改善は、構成要素のすべてに効くわけではない。nDCG は、正解ラベルの付いた商品が上位に並ぶほど高くなるので、何を正解ラベルにするかで効く要素が決まる。

<figure>
<svg viewBox="0 0 720 205" role="img" aria-label="売上の構成要素と nDCG の改善が効く範囲" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="10" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="85" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">検索回数</text><text x="175" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="190" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="265" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">クリック率</text><text x="355" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="370" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="445" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">購入率</text><text x="535" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="550" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="625" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">購入単価</text><rect x="190" y="104" width="150" height="7" fill="#1c1c1c"/><text x="190" y="132" font-size="13.5" fill="#1c1c1c">関連度やクリックをラベルにした nDCG</text><rect x="190" y="160" width="330" height="7" fill="#1c1c1c"/><text x="190" y="188" font-size="13.5" fill="#1c1c1c">購入をラベルにした nDCG</text><line x1="190" y1="72" x2="190" y2="104" stroke="#b8b8b8" stroke-width="1" stroke-dasharray="3 3"/><line x1="340" y1="72" x2="340" y2="104" stroke="#b8b8b8" stroke-width="1" stroke-dasharray="3 3"/><line x1="520" y1="72" x2="520" y2="160" stroke="#b8b8b8" stroke-width="1" stroke-dasharray="3 3"/><text x="85" y="110" text-anchor="middle" font-size="13.5" fill="#636363">効かない</text><text x="625" y="110" text-anchor="middle" font-size="13.5" fill="#636363">効かない</text><text x="625" y="130" text-anchor="middle" font-size="12.5" fill="#636363">（下がることもある）</text></svg>
<figcaption>売上の構成要素と、nDCG の改善が効く範囲。正解ラベルによって効く範囲が変わり、検索回数と購入単価にはどのラベルでも効かない。</figcaption>
</figure>

| 正解ラベル | 改善が効きやすい要素 | 効かない要素 |
| --- | --- | --- |
| 人手で付けた関連度 | クリック率 | 購入率、購入単価 |
| クリック | クリック率 | 購入率、購入単価 |
| 購入 | クリック率、購入率 | 購入単価 |

どのラベルでも、検索回数には効かない。購入単価は、効かないだけでなく下がることがある。購入をラベルにすると、買われやすい安い商品が上位に並びやすくなる。

nDCG には、指標の作りからくる制約もある。

- ログに残った検索結果を並べ替えて計算するので、表示されなかった商品を上位に出したときの反応は分からない。
- 順位しか見ないので、候補に欲しい商品がない検索や、1件もクリックされない検索では、並べ替えても結果が変わらない。

オフライン指標が上がっても、オンライン KPI を決めている要素がその指標の効かない要素なら、オンライン KPI は上がらない。

## 事例を構成要素で見直す

<figure>
<svg viewBox="0 0 720 165" role="img" aria-label="各事例でオフライン指標の改善が届かなかった構成要素" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="10" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="85" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">検索回数</text><text x="175" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="190" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="265" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">クリック率</text><text x="355" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="370" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="445" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">購入率</text><text x="535" y="52" text-anchor="middle" font-size="16" fill="#636363">×</text><rect x="550" y="20" width="150" height="52" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1.2"/><text x="625" y="52" text-anchor="middle" font-size="16" fill="#1c1c1c">購入単価</text><line x1="265" y1="72" x2="265" y2="92" stroke="#1c1c1c" stroke-width="1"/><text x="265" y="112" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">IKEA</text><text x="265" y="132" text-anchor="middle" font-size="12.5" fill="#636363">ゼロクリックの検索が多く、</text><text x="265" y="150" text-anchor="middle" font-size="12.5" fill="#636363">順位を変えても動かない</text><line x1="445" y1="72" x2="445" y2="92" stroke="#1c1c1c" stroke-width="1"/><text x="445" y="112" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">Airbnb、Booking.com</text><text x="445" y="132" text-anchor="middle" font-size="12.5" fill="#636363">閲覧やクリックは増えたが、</text><text x="445" y="150" text-anchor="middle" font-size="12.5" fill="#636363">予約は増えない</text><line x1="625" y1="72" x2="625" y2="92" stroke="#1c1c1c" stroke-width="1"/><text x="625" y="112" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">Airbnb</text><text x="625" y="132" text-anchor="middle" font-size="12.5" fill="#636363">予約の伸びと売上の伸びが</text><text x="625" y="150" text-anchor="middle" font-size="12.5" fill="#636363">一致しない</text></svg>
<figcaption>各事例で、オフライン指標の改善が届かなかった構成要素。</figcaption>
</figure>

### クリック率に届かなかった

IKEA の著者らは、A/B テストで差が出なかった原因を検索ログから調べている。人気のある検索の67%で、ゼロクリック率（1件もクリックされない検索の割合）が50%を超えていた。結果の順位に関係なくクリックされない検索が多いと、順位の改善は最初の構成要素のクリック率に届かない。

### クリックや閲覧は増えたが、購入率に効かなかった

Airbnb の2つ目の実験では、長時間の閲覧は増えたのに予約は変わらなかった。Booking.com も、相関がない理由の1つに代理指標の最適化しすぎを挙げている。クリックを増やすように調整したモデルが、予約の増加にはつながらない場合がある。

クリックや閲覧をラベルにした指標は、クリック率には効くが購入率には効かない。上の表の2行目にあたる。

### 件数は増えたが、単価が別に動いた

Haldar et al.（2020）には、予約と売上の両方を載せた実験が2つある。two-tower 構造に変えた実験では予約が0.6%、売上が0.75%増え、表示位置の偏りを補正した実験では予約が0.7%、売上が1.8%増えた。予約件数の伸びはほぼ同じなのに、売上の伸びは2倍以上違う。

<figure>
<svg viewBox="0 0 720 225" role="img" aria-label="Airbnb の2つの実験での予約と売上の伸び" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="90" y1="190" x2="630" y2="190" stroke="#1c1c1c" stroke-width="1"/><rect x="200" y="142.0" width="46" height="48.0" fill="#1c1c1c"/><text x="223" y="135.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+0.6%</text><rect x="258" y="130.0" width="46" height="60.0" fill="#9a9a9a"/><text x="281" y="123.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+0.75%</text><text x="252" y="212" text-anchor="middle" font-size="13.5" fill="#1c1c1c">two-tower 構造への変更</text><rect x="450" y="134.0" width="46" height="56.0" fill="#1c1c1c"/><text x="473" y="127.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+0.7%</text><rect x="508" y="46.0" width="46" height="144.0" fill="#9a9a9a"/><text x="531" y="39.0" text-anchor="middle" font-size="13.5" fill="#1c1c1c">+1.8%</text><text x="502" y="212" text-anchor="middle" font-size="13.5" fill="#1c1c1c">表示位置の偏りの補正</text><rect x="90" y="14" width="12" height="12" fill="#1c1c1c"/><text x="108" y="25" font-size="13" fill="#1c1c1c">予約</text><rect x="150" y="14" width="12" height="12" fill="#9a9a9a"/><text x="168" y="25" font-size="13" fill="#1c1c1c">売上</text></svg>
<figcaption>Airbnb の2つの実験での予約と売上の伸び（Haldar et al., 2020）。予約の伸びはほぼ同じでも、売上の伸びは2倍以上違う。</figcaption>
</figure>

予約件数と単価は別の構成要素なので、予約をラベルにした nDCG の改善が、売上に同じだけ効くとは限らない。

### オフラインで測れる範囲の外で差が出た

Airbnb の3つ目の実験では、nDCG が同じなのに予約が減った。著者らは、オフライン評価がログに残った上位の結果を並べ替えるだけなのに対し、本番では全物件にスコアを付けることを理由に挙げている。

### 改善の余地が残っていなかった

Booking.com は、ほかの理由として、引き出せる価値がもう残っていない場合や、新旧のモデルの出力がほとんど変わらない場合も挙げている。構成要素がすでに上限に近いと、オフライン指標をさらに上げてもオンライン KPI は動かない。

## 連動した事例

オフライン指標とオンライン KPI がよく連動した報告もある。Wang et al.（2023）は、Amazon の商品検索で113個のランキングモデルから114組を作り、オフライン指標の優劣とオンライン実験の優劣が一致するかを調べた。nDCG@10は、114組の93.9%でオンラインの優劣と一致した。オンラインで有意差が出た101組に限ると、一致率は97.0%に上がる。

この研究では、オンライン KPI が購入点数で、オフライン指標の正解ラベルも購入をもとにしている。ラベルとオンライン KPI が同じ構成要素を見ているので、連動しやすい。オンライン KPI は金額ではないので、購入単価を含めた売上と連動するかは、この結果からは分からない。

## 他のドメインの事例

オフライン指標を上げてもオンライン KPI が上がらない例は、検索以外にもある。どれも、オンライン KPI の構成要素のうち、オフライン指標が効くのは一部だけになっている。

### 需要予測と在庫コスト

需要予測のオフライン指標は MAPE や RMSE などの予測誤差で、オンライン KPI は在庫コストになる。Theodorou et al.（2025）は、M5 コンペの小売データを使い、在庫コストを保管、発注、欠品による販売機会の損失に分けて、予測精度との関係をシミュレーションで調べた。精度と在庫成績の関係は弱いことも多く、商品の特性、発注方式、費用の構造によって変わる。

同じ著者らは、予測精度を上げるより発注方式を最適化したほうが効果が大きい場合があることも報告している。

### 解約予測と解約率

解約予測のオフライン指標は AUC などの分類精度で、オンライン KPI は解約率になる。解約率が下がるには、解約しそうな顧客を当てることに加えて、その顧客に打つ施策が効く必要がある。予測精度は前者にしか効かない。

Radcliffe と Surry（2011）は、携帯キャリアの解約防止施策で、解約率が9%から10%に上がった例を紹介している。施策が効く3割の顧客に対象を絞ると、解約率は8%未満に下がり、費用は7割減った。

### 推薦と視聴

Netflix は、賞金100万ドルのコンペ（Netflix Prize）で RMSE を10%改善した優勝手法を、本番には入れなかった。オフラインで測った精度の向上は、導入にかかる工数に見合わないと判断している。Steck et al.（2021）も、深層学習のモデルではオフライン指標とオンライン指標のずれが大きくなりうると述べている。

## オンライン KPI と連動するオフライン指標を設計する手順

オフライン指標は、オンライン KPI を構成要素に分けたうえで、動かしたい要素に合わせて設計する。

<figure>
<svg viewBox="0 0 720 220" role="img" aria-label="オンライン KPI と連動するオフライン指標を設計する流れ" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><text x="10" y="22" font-size="14" font-weight="600" fill="#1c1c1c">分解する</text><line x1="10" y1="32" x2="220" y2="32" stroke="#1c1c1c" stroke-width="1.2"/><rect x="10" y="48" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="24" y="79" font-size="15" font-weight="600" fill="#1c1c1c">1</text><text x="46" y="79" font-size="12.5" fill="#1c1c1c">オンライン KPI を</text><text x="46" y="98" font-size="12.5" fill="#1c1c1c">構成要素に分ける</text><rect x="10" y="136" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="24" y="167" font-size="15" font-weight="600" fill="#1c1c1c">2</text><text x="46" y="167" font-size="12.5" fill="#1c1c1c">施策で動かす</text><text x="46" y="186" font-size="12.5" fill="#1c1c1c">構成要素を決める</text><line x1="115" y1="120" x2="115" y2="130" stroke="#1c1c1c" stroke-width="1"/><path d="M110 129 L115 136 L120 129 Z" fill="#1c1c1c"/><line x1="226" y1="128" x2="244" y2="128" stroke="#636363" stroke-width="1"/><path d="M243 123 L250 128 L243 133 Z" fill="#636363"/><text x="255" y="22" font-size="14" font-weight="600" fill="#1c1c1c">指標を設計する</text><line x1="255" y1="32" x2="465" y2="32" stroke="#1c1c1c" stroke-width="1.2"/><rect x="255" y="48" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="269" y="79" font-size="15" font-weight="600" fill="#1c1c1c">3</text><text x="291" y="79" font-size="12.5" fill="#1c1c1c">その要素に対応する</text><text x="291" y="98" font-size="12.5" fill="#1c1c1c">オフライン指標を選ぶ</text><rect x="255" y="136" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="269" y="167" font-size="15" font-weight="600" fill="#1c1c1c">4</text><text x="291" y="167" font-size="12.5" fill="#1c1c1c">動かさない要素に</text><text x="291" y="186" font-size="12.5" fill="#1c1c1c">監視指標を置く</text><line x1="360" y1="120" x2="360" y2="130" stroke="#1c1c1c" stroke-width="1"/><path d="M355 129 L360 136 L365 129 Z" fill="#1c1c1c"/><line x1="471" y1="128" x2="489" y2="128" stroke="#636363" stroke-width="1"/><path d="M488 123 L495 128 L488 133 Z" fill="#636363"/><text x="500" y="22" font-size="14" font-weight="600" fill="#1c1c1c">実験で検証する</text><line x1="500" y1="32" x2="710" y2="32" stroke="#1c1c1c" stroke-width="1.2"/><rect x="500" y="48" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="514" y="79" font-size="15" font-weight="600" fill="#1c1c1c">5</text><text x="536" y="79" font-size="12.5" fill="#1c1c1c">A/B テストで要素ごとに</text><text x="536" y="98" font-size="12.5" fill="#1c1c1c">一致を確かめる</text><rect x="500" y="136" width="210" height="72" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="514" y="167" font-size="15" font-weight="600" fill="#1c1c1c">6</text><text x="536" y="167" font-size="12.5" fill="#1c1c1c">一致しなければ</text><text x="536" y="186" font-size="12.5" fill="#1c1c1c">ラベルや指標を見直す</text><line x1="605" y1="120" x2="605" y2="130" stroke="#1c1c1c" stroke-width="1"/><path d="M600 129 L605 136 L610 129 Z" fill="#1c1c1c"/></svg>
<figcaption>オンライン KPI と連動するオフライン指標を設計する流れ。</figcaption>
</figure>

1. オンライン KPI を構成要素の掛け算や足し算に分ける。
2. 構成要素のうち、今回の施策で動かす要素を決める。検索ランキングで動かせるのはクリック率と購入率で、検索回数は動かせない。
3. 動かす要素に対応するオフライン指標を選ぶ。正解ラベルを要素に合わせ、購入率を動かすなら購入をラベルにする。購入単価まで含めたいなら、利得を価格で重み付けする。
4. 動かさない要素には監視指標を置く。検索なら、上位の平均価格、ゼロクリック率、検索以外の経路の売上がこれにあたる。
5. A/B テストでは構成要素を別々に記録し、オフライン指標の優劣と、動かす要素の優劣が一致するかを確かめる。
6. 一致しなければ、正解ラベルや評価データを見直す。一致しているのにオンライン KPI が動かないなら、ほかの構成要素が打ち消しているので、その要素を直す施策を先に進める。

## 参考

- Haldar, M., et al. (2019). Applying Deep Learning To Airbnb Search. *KDD 2019*. [arXiv:1810.09591](https://arxiv.org/abs/1810.09591)
- Haldar, M., et al. (2020). Improving Deep Learning for Airbnb Search. *KDD 2020*. [arXiv:2002.05515](https://arxiv.org/abs/2002.05515)
- Haldar, M., et al. (2025). Beyond Pairwise Learning-To-Rank At Airbnb. [arXiv:2505.09795](https://arxiv.org/abs/2505.09795)
- Wang, X., et al. (2023). How Well do Offline Metrics Predict Online Performance of Product Ranking Models? *SIGIR 2023*.
- Agapaki, E., & Gill, A. S. (2026). Negative Data Mining for Contrastive Learning in Dense Retrieval at IKEA.com. [arXiv:2605.00353](https://arxiv.org/abs/2605.00353)
- Bernardi, L., Mavridis, T., & Estevez, P. (2019). 150 Successful Machine Learning Models: 6 Lessons Learned at Booking.com. *KDD 2019*.
- Theodorou, E., Spiliotis, E., & Assimakopoulos, V. (2025). Forecast accuracy and inventory performance: Insights on their relationship from the M5 competition data. *European Journal of Operational Research*, 322(2), 414–426.
- Theodorou, E., & Spiliotis, E. (2023). Better Forecasts or More Appropriate Stock Control Policies? *Foresight*, 68, 40–44.
- Radcliffe, N. J., & Surry, P. D. (2011). Real-World Uplift Modelling with Significance-Based Uplift Trees. *Portrait Technical Report TR-2011-1*.
- Amatriain, X., & Basilico, J. (2012). Netflix Recommendations: Beyond the 5 stars (Part 1). *Netflix Technology Blog*.
- Steck, H., et al. (2021). Deep Learning for Recommender Systems: A Netflix Case Study. *AI Magazine*, 42(3), 7–18.
