# Gene 
## Ensembl gene
## Ensembl transcript
## NCBI gene
* [COSMIC - The Cancer Gene Census (CGC) tier 2 158 genes](https://docs.google.com/spreadsheets/d/1vKk2SYp47a9rgoxfhehy2PPyfDriDGtz4SqAuPbZwZk/edit#gid=0) 
   * Source: https://cancer.sanger.ac.uk/cosmic/census?tier=2
   * The Cancer Gene Census (CGC) is an ongoing effort to catalogue those genes which contain mutations that have been causally implicated in cancer and explain how dysfunction of these genes drives cancer. 
   * Tier 2: A new section of the Census, which consists of genes with strong indications of a role in cancer but with less extensive available evidence. These are generally more recent targets, where the body of evidence supporting their role is still emerging.
      * leukaemia/lymphoma だけで絞ると 38 genes

# Protein
## UniProt

- P10275,P18846,P49715,P16220,P03372,Q01844,Q12778,P15976,P23771,P20823,P35680,Q13422,P10914,Q15306,Q99612,P25800,P12980,P01106,Q92570,P23760,Q02548,P23759,P40424,Q99453,P29590,Q01196,Q13485,O15105,P51692,P17542,Q12888,P19544,Q05516

33 がん関連TF ([Cell. 2013 Mar 14;152(6):1237](https://www.cell.com/cell/fulltext/S0092-8674(13)00203-1) doi:10.1016/j.cell.2013.02.014)
- GO は適切にあたる
- PTMs でリン酸化で高い p-value 。リン酸化で活性化調節を受けるからか？

# Compound

## ChEBI compound

- 3128
- 9927
- 4785
- 9589
- 32301
- 2668
- 9637

## ChEMBL compound

- CHEMBL1472989
- CHEMBL1069
- CHEMBL578
- CHEMBL1717
- CHEMBL1200772
- CHEMBL1491
- CHEMBL1148

心臓疾患の薬

- メインテート　Bisoprolol Fumarate　β（ベータ）遮断薬
- バルサルタン 【アンジオテンシンⅡ受容体拮抗薬】
- レニベース　enalapril maleate　【ACE阻害薬】
- パナルジン錠　Ticlopidine Hydrochloride　抗血小板薬
- ワーファリン　Warfarin Potassium　経口抗凝固剤
- アムロジピン錠　Amlodipine　カルシウム拮抗薬
- ルプラック錠　利尿剤

# Disease

## NANDO

筋ジストロフィー症の群

- 2200856
- 2200857
- 2200858
- 2200859
- 2200860

- 2200856(デュシェンヌ型筋ジストロフィー 責任遺伝子：DMD）
- 2200861(メロシン欠損型先天性筋ジストロフィー　責任遺伝子：LAMA2）
- 2200862(ウルリッヒ型先天性筋ジストロフィー1型　責任遺伝子：COL6A1, COL6A2, COL6A3）
- 2200860(福山型先天性筋ジストロフィー/α-ジストログリカノパチー4型　責任遺伝子：FKTN）
- 2200857(エメリー・ドレフュス型筋ジストロフィー1型　責任遺伝子：EMD）

memo: nando,MONDOについては同じ疾患を選択。遺伝子を検索すると責任遺伝子が該当し、タンパク質も関連タンパク質がマップされる

memo: `nando->mondo` しかリンクはないが、routingで `nando->medgen` のrouteを通っているやつがいる、mapで刺さらない (chebi, chembl, pubchem compound)

## MONDO

筋ジストロフィー症の群

- 0010679
- 0016830
- 0016971
- 0001347
- 0009678


- 0010679(デュシェンヌ型筋ジストロフィー 責任遺伝子：DMD）
- 0011925(メロシン欠損型先天性筋ジストロフィー　責任遺伝子：LAMA2）
- 0000355(ウルリッヒ型先天性筋ジストロフィー1型　責任遺伝子：COL6A1, COL6A2, COL6A3）
- 0009678(福山型先天性筋ジストロフィー/α-ジストログリカノパチー4型　責任遺伝子：FKTN）
- 0016830(エメリー・ドレフュス型筋ジストロフィー1型　責任遺伝子：EMD）

memo: nando,MONDOについては同じ疾患を選択。遺伝子を検索すると責任遺伝子が該当し、タンパク質も関連タンパク質がマップされる

### memo

- glytoucan, togovar につながらない
 - `mondo->medgen->glytoucan` が入ってるかどうか？
 - `mondo->medgen->togovar` はつながるのにピンが刺さらない, togoidではつながること確認済み

## MeSH

筋ジストロフィー症の群

- D020389
- D020388
- D049288
- D020391

### memo

- 同じく glytoucan, togovar につながらない
 - `mondo->medgen->glytoucan` が入ってるかどうか？
 - `mondo->medgen->togovar` はつながるのにピンが刺さらない, togoidではつながること確認済み

### 新しいサンプルID　肉腫
- D013584(滑膜肉腫 関連遺伝子：SSX1）
- D018234(胞巣状軟部肉腫 関連遺伝子:ASPSCR1)
- D018232(横紋筋肉腫 関連遺伝子：FOXO1)
- D002813(軟骨肉腫 関連遺伝子:EXT1)

memo: MeSH,HPについては同じ疾患を選択。遺伝子を検索すると関連遺伝子が該当

## HP

### Set 1

ドメイン3つ, cancer

- 0001629
- 0100244
- 0100768
- 0002859

#### memo

- interaction, disease, compound にしか刺さらない、なぜ
- mondo, meshに刺さらない、なぜ

### Set 2

debug用, disease4種共有しているはずのID

- 0002859
- 0100768
- 0005584
- 0002861

#### memo

- interaction, disease, compound にしか刺さらない
- meshには刺さるけどmondoには刺さらない、なぜ

### Set 3

nervous system 関連のHPO

- 0000643
- 0000717
- 0000739
- 0000863
- 0001321

### 新しいサンプルID　肉腫
- 0012570(滑膜肉腫 関連遺伝子：SSX1）
- 0012218(胞巣状軟部肉腫 関連遺伝子:ASPSCR1)
- 0006779(横紋筋肉腫 関連遺伝子：FOXO1)
- 0006765(軟骨肉腫 関連遺伝子:EXT1)

memo: MeSH,HPについては同じ疾患を選択。遺伝子を検索すると関連遺伝子が該当
