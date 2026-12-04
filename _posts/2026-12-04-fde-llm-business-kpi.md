---
layout: post
title: "LLM による業務変革を担う Forward Deployed Engineer の仕事の進め方：業務 KPI から逆算した対象選定・評価設計・定着支援"
description: "Forward Deployed Engineer（FDE）の定義は会社によって異なる。LLM による顧客の業務変革を担う FDE に絞り、業務 KPI を決めて分解し、対象を選び、KPI と連動するオフライン評価を作って改善し、現場に定着させて引き継ぐまでの進め方を整理する。"
date: 2026-12-04
lang: ja
ref: fde-llm-business-kpi
permalink: /ja/fde-llm-business-kpi/
translation: /en/fde-llm-business-kpi/
translation_label: "English"
---

Forward Deployed Engineer（FDE）は、顧客の現場に入り、課題の特定から本番での運用までを担うエンジニアを指す。AI を扱う企業でこの職種の採用が増えているが、仕事の中身は会社によってかなり異なる。

この記事では、LLM による顧客の業務変革を担う FDE に絞って、仕事の進め方を整理する。業務 KPI を起点にして、対象の選び方、評価の作り方、改善、定着、引き継ぎまでを順に扱う。

## FDE の定義は会社によって異なる

FDE という職種は、2010年代の前半に Palantir が作った。社内では Delta と呼ばれ、顧客の現場に入り込み、自社のプラットフォームを使って顧客の最も難しい課題を解くソフトウェアエンジニアと説明されている。

この呼び名はその後、多くの企業に広がった。IDC は2026年の調査で、FDE という呼び名は単一の定義では捉えられなくなったと述べている。Palantir で FDE を務めた投資家は、FDE と呼ばれる仕事を次の2つに分けている。

| 種類 | 仕事の中心 | 向いている場面 |
| --- | --- | --- |
| プロダクトを作る FDE | 何を作るかを決め、顧客ごとのソフトウェアを作る | 大企業の複雑な業務、顧客ごとに業務が大きく異なる領域 |
| プラットフォームを運用する FDE | 既存のプラットフォームを設定し、導入と定着を進める | 多くの顧客に同じ製品を展開する場面 |

同じ FDE という肩書きでも、データの連携やパイプラインの構築が仕事の中心になる会社もあれば、LLM を使った顧客の業務変革が仕事になる会社もある。

OpenAI は自社の FDE を、モデルにできそうなことと、利用者が安定して使えることの間にある差を埋める役割と位置づけている。Anthropic の FDE も、重要な顧客の組織に入り、業務の課題を解く AI アプリケーションを本番に出すことを役割としている。この記事では、このように LLM による業務変革を担う FDE を扱う。

## 現場に入り、業務 KPI と目標値を決める

最初に、作るものではなく、動かす数字を決める。処理時間、処理件数、コスト、売上のように、顧客の事業成果を表す数字を業務 KPI として選び、どれだけ動かすのかを顧客と合意する。OpenAI の FDE チームも、成果から始めることを最初の原則に置いている。

業務 KPI を決めるには、業務を知っている必要がある。OpenAI の FDE は、数週間現場に入って業務の流れ全体を把握してから、対象を決めている。Atlassian の FDE チームは、誰が関わっているか、必要な知識がどのシステムにあるか、どこで受け渡しが滞っているかを最初に整理するとしている。

現場では、次のことを確かめる。

- 担当者の隣で、実際の作業を最初から最後まで見る。資料や聞き取りには出てこない手順が見つかる。
- 業務 KPI の現在の値を測る。測られていないことも多く、その場合は計測の仕組みを作るところから始める。
- 目標値を、顧客の事業計画から決める。「できるだけ速く」ではなく、「1件あたり40分を28分にする」と書く。

業務 KPI を決めずに「LLM で何かを作る」ところから始めると、解く課題が十分に大きいのかが分からないまま開発が進む。この問題は[課題の大きさを測ってからソリューションを決める](/blog/ja/problem-first-solution/)で扱った。

## KPI を分解し、比率と実現可能性で対象を選ぶ

業務 KPI が決まったら、構成要素に分けて、それぞれが全体に占める比率を測る。

保険金請求の査定業務を例に考える。以下の数字は説明用の仮の値で、実際の事例のものではない。業務 KPI は1件あたりの処理時間で、40分を28分にする、つまり30%減らすことを目標にする。担当者の作業時間を測ると、内訳は次のようになった。

| タスク | 時間 | 比率 | 自動化で減らせる見込み | 全体への効果 |
| --- | --- | --- | --- | --- |
| 書類の不備確認 | 6分 | 15% | 70% | 10.5% |
| 約款と過去事例の調査 | 16分 | 40% | 50% | 20% |
| 追加書類の依頼 | 4分 | 10% | 20% | 2% |
| 査定結果の文書作成 | 10分 | 25% | 60% | 15% |
| 承認と記録 | 4分 | 10% | 10% | 1% |

全体への効果は、比率と、自動化で減らせる見込みの掛け算で見積もる。

<figure>
<svg viewBox="0 0 720 270" role="img" aria-label="タスクごとの処理時間の割合と、自動化で減らせる見込み" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="80" y1="220" x2="690" y2="220" stroke="#1c1c1c" stroke-width="1"/><line x1="80" y1="14" x2="80" y2="220" stroke="#1c1c1c" stroke-width="1"/><text x="80" y="238" text-anchor="middle" font-size="12" fill="#636363">0%</text><text x="200" y="238" text-anchor="middle" font-size="12" fill="#636363">10%</text><text x="320" y="238" text-anchor="middle" font-size="12" fill="#636363">20%</text><text x="440" y="238" text-anchor="middle" font-size="12" fill="#636363">30%</text><text x="560" y="238" text-anchor="middle" font-size="12" fill="#636363">40%</text><text x="680" y="238" text-anchor="middle" font-size="12" fill="#636363">50%</text><line x1="80" y1="170.0" x2="690" y2="170.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="174.0" text-anchor="end" font-size="12" fill="#636363">20%</text><line x1="80" y1="120.0" x2="690" y2="120.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="124.0" text-anchor="end" font-size="12" fill="#636363">40%</text><line x1="80" y1="70.0" x2="690" y2="70.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="74.0" text-anchor="end" font-size="12" fill="#636363">60%</text><line x1="80" y1="20.0" x2="690" y2="20.0" stroke="#b8b8b8" stroke-width="0.6" stroke-dasharray="2 4"/><text x="72" y="24.0" text-anchor="end" font-size="12" fill="#636363">80%</text><text x="385" y="260" text-anchor="middle" font-size="13" fill="#1c1c1c">処理時間に占める割合</text><text x="22" y="117" text-anchor="middle" font-size="13" fill="#1c1c1c" transform="rotate(-90 22 117)">自動化で減らせる見込み</text><circle cx="560" cy="95.0" r="16" fill="#1c1c1c"/><text x="536" y="99.0" text-anchor="end" font-size="13" fill="#1c1c1c">約款と過去事例の調査　20%</text><circle cx="380" cy="70.0" r="14" fill="#1c1c1c"/><text x="358" y="74.0" text-anchor="end" font-size="13" fill="#1c1c1c">査定結果の文書作成　15%</text><circle cx="260" cy="45.0" r="12" fill="#9a9a9a"/><text x="278" y="49.0" text-anchor="start" font-size="13" fill="#1c1c1c">書類の不備確認　10.5%</text><circle cx="200" cy="170.0" r="5" fill="#9a9a9a"/><text x="212" y="174.0" text-anchor="start" font-size="13" fill="#1c1c1c">追加書類の依頼　2%</text><circle cx="200" cy="195.0" r="4" fill="#9a9a9a"/><text x="212" y="199.0" text-anchor="start" font-size="13" fill="#1c1c1c">承認と記録　1%</text></svg>
<figcaption>タスクごとの処理時間の割合と、自動化で減らせる見込み。円の大きさは全体への効果を表す。黒は最初に取り組む対象を示す。</figcaption>
</figure>

この例では、調査と文書作成の2つで35%になり、目標の30%に届く。書類の不備確認は減らせる見込みが最も高いが、比率が小さいので、全体への効果は3番目にとどまる。

対象は、比率と実現可能性の両方で選ぶ。比率が大きくても技術的に減らせないタスクや、簡単に自動化できても比率が小さいタスクは、後に回す。

減らせる見込みは、机上で決めずに、実際の案件を数件使って手で試す。OpenAI の FDE チームも、最初の段階では、動くものを早く作って利用者の前に出すとしている。見込みは1つの値に決めず、幅で見積もっておく。

対象が決まっても、LLM を使うのが最適とは限らない。必須項目の有無や日付の整合のように、ルールとして書ける処理は、通常のプログラムで実装する。通常のプログラムなら、結果が毎回同じになり、検証しやすく、費用も安い。LLM は、文章の読み取りや下書きの作成のように、ルールでは書けない部分に使う。OpenAI の FDE チームも、単純で安定して動く解決策を優先することを原則にしている。

## 業務 KPI と連動するオフライン指標を作る

業務 KPI は、本番に出して一定の期間が経たないと測れない。開発中は、手元で計算できるオフライン指標を見ながら改善を進める。

オフライン指標は、対象に選んだ構成要素に対応するように定義する。

- 調査の時間を減らすなら、担当者が必要とした約款の条項が、検索結果の上位5件に入っている割合を測る。
- 文書作成の時間を減らすなら、担当者が修正せずに使えた下書きの割合を測る。

「回答の自然さ」のような一般的な指標は、どの構成要素にも対応していないので、上がっても業務 KPI は動かない。オフライン指標と KPI のずれは[検索ランキングのオフライン指標を上げても、オンライン KPI が上がらないのはなぜか](/blog/ja/offline-metrics-business-kpi/)で扱った。

### 評価セットは業務の専門家と作る

何が正解なのかは、その業務の担当者にしか決められない。OpenAI の FDE チームは、本格的な開発の前に、業務の専門家と一緒にラベル付きの評価セットを作っている。LLM を使ったコードは、検証の手段ができるまで完成とみなさない、というルールも置いている。

### 評価セットの内訳を本番の分布に合わせる

評価セットは、本番で実際に届く案件と同じ内訳にする。

<figure>
<svg viewBox="0 0 720 180" role="img" aria-label="本番の請求と評価セットの内訳" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><rect x="180" y="6" width="12" height="12" fill="#f5f5f3" stroke="#1c1c1c" stroke-width="1"/><text x="198" y="17" font-size="13" fill="#1c1c1c">通院</text><rect x="280" y="6" width="12" height="12" fill="#d4d4d4" stroke="#1c1c1c" stroke-width="1"/><text x="298" y="17" font-size="13" fill="#1c1c1c">入院</text><rect x="380" y="6" width="12" height="12" fill="#1c1c1c" stroke="#1c1c1c" stroke-width="1"/><text x="398" y="17" font-size="13" fill="#1c1c1c">手術・高額</text><text x="168" y="54" text-anchor="end" font-size="13" fill="#1c1c1c">本番の請求</text><rect x="180" y="32" width="312" height="34" fill="#f5f5f3"/><text x="336" y="54" text-anchor="middle" font-size="13" fill="#1c1c1c">60%</text><rect x="492" y="32" width="156" height="34" fill="#d4d4d4"/><text x="570" y="54" text-anchor="middle" font-size="13" fill="#1c1c1c">30%</text><rect x="648" y="32" width="52" height="34" fill="#1c1c1c"/><text x="674" y="54" text-anchor="middle" font-size="12" fill="#ffffff">10%</text><rect x="180" y="32" width="520" height="34" fill="none" stroke="#1c1c1c" stroke-width="1"/><line x1="492" y1="32" x2="492" y2="66" stroke="#1c1c1c" stroke-width="1"/><text x="168" y="102" text-anchor="end" font-size="13" fill="#1c1c1c">偏った評価セット</text><rect x="180" y="80" width="468" height="34" fill="#f5f5f3"/><text x="414" y="102" text-anchor="middle" font-size="13" fill="#1c1c1c">90%</text><rect x="648" y="80" width="42" height="34" fill="#d4d4d4"/><text x="669" y="102" text-anchor="middle" font-size="12" fill="#1c1c1c">8%</text><rect x="690" y="80" width="10" height="34" fill="#1c1c1c"/><rect x="180" y="80" width="520" height="34" fill="none" stroke="#1c1c1c" stroke-width="1"/><line x1="648" y1="80" x2="648" y2="114" stroke="#1c1c1c" stroke-width="1"/><text x="168" y="150" text-anchor="end" font-size="13" fill="#1c1c1c">本番に合わせた評価セット</text><rect x="180" y="128" width="312" height="34" fill="#f5f5f3"/><text x="336" y="150" text-anchor="middle" font-size="13" fill="#1c1c1c">60%</text><rect x="492" y="128" width="156" height="34" fill="#d4d4d4"/><text x="570" y="150" text-anchor="middle" font-size="13" fill="#1c1c1c">30%</text><rect x="648" y="128" width="52" height="34" fill="#1c1c1c"/><text x="674" y="150" text-anchor="middle" font-size="12" fill="#ffffff">10%</text><rect x="180" y="128" width="520" height="34" fill="none" stroke="#1c1c1c" stroke-width="1"/><line x1="492" y1="128" x2="492" y2="162" stroke="#1c1c1c" stroke-width="1"/></svg>
<figcaption>本番の請求と評価セットの内訳。評価セットが簡単な案件に偏っていると、オフライン指標が高くても本番の成績は下がる。</figcaption>
</figure>

集めやすい案件だけで評価セットを作ると、簡単な通院の請求に偏る。その評価セットで90%の成績が出ても、入院や手術の請求が4割を占める本番では、同じ成績にならない。

評価セットを作るときは、次の点を確かめる。

- 過去の案件から、本番と同じ比率で抽出する。請求の種類だけでなく、書類の質や難しさの分布も合わせる。
- 件数は少ないが間違えると影響が大きい種類は、別の評価セットにして個別に見る。
- 本番に出たあとは、実際の案件を定期的に評価セットに加える。業務の内訳は時間とともに変わる。

## 失敗を分類しながら改善する

評価セットができたら、出力を1件ずつ読み、失敗を種類ごとに分類する。Husain と Shankar は、このエラー分析を評価の中で最も重要な作業としている。どの失敗が多いのかが分かって初めて、どの評価を書き、何を直すのかが決まる。

改善は、件数の多い失敗から順に進める。OpenAI が通信会社向けに作った音声応対の案件では、評価の成績が6か月かけて60%から80%、90%以上へと上がっている。改善は月単位で続く。

必ず守らなければならないルールは、LLM に任せずコードで書く。OpenAI の自動車メーカー向けの案件では、重要な部品には2社以上の仕入先を確保する、といった制約をコードで毎回検査し、LLM には説明や分析を任せている。保険金請求の例なら、支払限度額の計算がこれにあたる。

本番に出たあとは、オフライン指標と業務 KPI が同じ方向に動いているかを確かめる。オフライン指標が上がっても処理時間が減らないなら、指標の定義か、評価セットの内訳を見直す。

## 使われる状態にする

業務 KPI の改善は、作ったものが使われた割合と、使われたときの効果の掛け算で決まる。

$$
\text{業務 KPI の改善} = \text{利用率} \times \text{利用したときの効果}
$$

評価セットで高い成績が出ていても、担当者の3割しか使っていなければ、効果は3割しか出ない。

Morgan Stanley の事例では、検索の調整や基本的な評価を含む技術的な仕組みは、6〜8週間でできた。そのあと、試験導入、利用者からのフィードバック、評価の見直しを通じて信頼を築くのに、さらに約4か月かかっている。最終的に、資産アドバイザーの98%が使うようになった。作る期間より、信頼を築く期間のほうが長い。

使われる状態にするために、次のことを進める。

- 利用者に早い段階から出力を見てもらい、フィードバックを評価セットに反映する。
- 出力と一緒に根拠を見せる。保険金請求の例なら、参照した約款の条項を表示し、担当者がすぐに確かめられるようにする。
- 担当者がすでに使っている画面や業務の流れの中に組み込む。新しい画面を開かせる設計は使われにくい。
- 権限と監査の仕組みを最初から設計する。LLM に任せる範囲は、信頼が積み上がるのに合わせて段階的に広げる。

利用率は、業務 KPI の構成要素として最初から測っておく。

## 引き継ぎ、再利用できる形にする

FDE の仕事は、FDE がいなくなったあとも成果が続いて初めて完了する。Anthropic は FDE の役割に、顧客が自分で運用できるシステムを引き渡すことを含めている。Atlassian は、顧客のチームが自分たちで運用できるようになるまでの期間を、約12週間としている。

引き継ぐときは、コードだけでなく、評価セットと評価の手順も一緒に渡す。モデルやプロンプトを変えたときに、顧客が自分で成績を確かめられるようにする。

複数の顧客で繰り返し必要になった仕組みは、共通の部品にする。OpenAI は、個別に書いたコードを共通の部品に載せ替え、案件ごとのコードの約9割をなくした。ある用途では、最初の導入に2か月かかったものが、2つ目のチームへの展開では1日で済んでいる。

部品にする順番には注意がいる。OpenAI は、はっきりした課題がないまま汎用的な仕組みを作ることを、失敗の原因に挙げている。先に1社で成果を出し、繰り返し必要になった仕組みだけを部品にする。

## 全体の流れ

<figure>
<svg viewBox="0 0 720 144" role="img" aria-label="LLM による業務変革を担う FDE の仕事の流れ" style="display:block;width:100%;height:auto;font-family:'Helvetica Neue',Arial,'Hiragino Sans','Yu Gothic',sans-serif"><line x1="58.0" y1="74" x2="661.5999999999999" y2="74" stroke="#1c1c1c" stroke-width="1.2"/><line x1="18" y1="34" x2="299" y2="34" stroke="#1c1c1c" stroke-width="1"/><line x1="18" y1="34" x2="18" y2="42" stroke="#1c1c1c" stroke-width="1"/><line x1="299" y1="34" x2="299" y2="42" stroke="#1c1c1c" stroke-width="1"/><text x="159" y="24" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">何を解くかを決める</text><line x1="320" y1="34" x2="500" y2="34" stroke="#1c1c1c" stroke-width="1"/><line x1="320" y1="34" x2="320" y2="42" stroke="#1c1c1c" stroke-width="1"/><line x1="500" y1="34" x2="500" y2="42" stroke="#1c1c1c" stroke-width="1"/><text x="410" y="24" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">作って確かめる</text><line x1="521" y1="34" x2="702" y2="34" stroke="#1c1c1c" stroke-width="1"/><line x1="521" y1="34" x2="521" y2="42" stroke="#1c1c1c" stroke-width="1"/><line x1="702" y1="34" x2="702" y2="42" stroke="#1c1c1c" stroke-width="1"/><text x="611" y="24" text-anchor="middle" font-size="13.5" font-weight="600" fill="#1c1c1c">成果として残す</text><circle cx="58" cy="74" r="14" fill="#1c1c1c"/><text x="58" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">1</text><text x="58" y="112" text-anchor="middle" font-size="12.5" fill="#1c1c1c">現場に入り</text><text x="58" y="130" text-anchor="middle" font-size="12.5" fill="#1c1c1c">業務を把握する</text><circle cx="159" cy="74" r="14" fill="#1c1c1c"/><text x="159" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">2</text><text x="159" y="112" text-anchor="middle" font-size="12.5" fill="#1c1c1c">業務 KPI と</text><text x="159" y="130" text-anchor="middle" font-size="12.5" fill="#1c1c1c">目標値を決める</text><circle cx="259" cy="74" r="14" fill="#1c1c1c"/><text x="259" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">3</text><text x="259" y="112" text-anchor="middle" font-size="12.5" fill="#1c1c1c">分解して</text><text x="259" y="130" text-anchor="middle" font-size="12.5" fill="#1c1c1c">対象を選ぶ</text><circle cx="360" cy="74" r="14" fill="#1c1c1c"/><text x="360" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">4</text><text x="360" y="112" text-anchor="middle" font-size="12.5" fill="#1c1c1c">評価セットと</text><text x="360" y="130" text-anchor="middle" font-size="12.5" fill="#1c1c1c">指標を作る</text><circle cx="460" cy="74" r="14" fill="#1c1c1c"/><text x="460" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">5</text><text x="460" y="112" text-anchor="middle" font-size="12.5" fill="#1c1c1c">失敗を分類し</text><text x="460" y="130" text-anchor="middle" font-size="12.5" fill="#1c1c1c">改善する</text><circle cx="561" cy="74" r="14" fill="#1c1c1c"/><text x="561" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">6</text><text x="561" y="112" text-anchor="middle" font-size="12.5" fill="#1c1c1c">現場に</text><text x="561" y="130" text-anchor="middle" font-size="12.5" fill="#1c1c1c">定着させる</text><circle cx="662" cy="74" r="14" fill="#1c1c1c"/><text x="662" y="79" text-anchor="middle" font-size="13" font-weight="600" fill="#ffffff">7</text><text x="662" y="112" text-anchor="middle" font-size="12.5" fill="#1c1c1c">引き継ぎ、</text><text x="662" y="130" text-anchor="middle" font-size="12.5" fill="#1c1c1c">再利用する</text></svg>
<figcaption>LLM による業務変革を担う FDE の仕事の流れ。4と5は、本番に出たあとも繰り返す。</figcaption>
</figure>

1. 現場に入り、業務の流れ全体を把握する。
2. 業務 KPI と目標値を顧客と合意し、現在の値を測る。
3. KPI を構成要素に分け、比率と実現可能性の掛け算で対象を選ぶ。
4. 対象に選んだ構成要素に対応するオフライン指標を定義し、本番の分布に合わせた評価セットを業務の専門家と作る。
5. 失敗を分類し、件数の多いものから直す。守るべきルールはコードで書く。
6. 利用率を測り、根拠の表示、既存の業務への組み込み、権限の設計で、使われる状態にする。
7. 評価セットごと顧客に引き継ぎ、繰り返し必要になった仕組みを部品にする。

## 参考

- Orosz, G. (2025). What are Forward Deployed Engineers, and why are they so in demand? *The Pragmatic Engineer*.
- IDC (2026). The Role of Forward Deployed Engineers in Enterprise Intelligence Services.
- There are two completely different roles called FDE. *CIO.com*.
- Jarvis, C. (2026). What FDE means at OpenAI. *OpenAI*.
- ZenML LLMOps Database. Forward Deployed Engineering: Bringing Enterprise LLM Applications to Production.
- Atlassian. Forward Deployed Engineering Playbook.
- Anthropic. Forward Deployed Engineer, Applied AI（求人情報）.
- Husain, H., & Shankar, S. (2025). Frequently Asked Questions (And Answers) About AI Evals.
