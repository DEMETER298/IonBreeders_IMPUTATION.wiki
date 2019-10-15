# IMPUTATION plugin version 1.0
IonTorrentのTorrentSuite上で動作するプラグインです。連鎖解析やゲノム予測をするために、遺伝子型のフィルタリングや欠測値を補完し、解析に利用可能なジェノタイプファイルを作成します。

# 1. インストールの仕方

## プラグインのダウンロード
 
IMPUTATIONプラグインは圧縮ファイル(zip形式)で、Githubの最新のCodeページからダウンロードすることができます。  
インストールに必要なファイル名はIonBreeders_IMPUTATION.zipです。

1. このページの右上にある **`Clone or download`** をクリックして**`Download ZIP`** を選択することで、自分のPCに自分のPCにzipアーカイブをダウンロードすることができます。
<kbd><img src="https://user-images.githubusercontent.com/40309394/66794979-26d4c580-ef3e-11e9-914f-997c5a6c0ad9.png"/></kbd>
2. ダウンロードしたIonBreeders_IMPUTATION-master.zipファイルを解凍することで、IonBreeders_IMPUTATION-masterというフォルダができます。

## インストール

ダウンロードしたzipファイルを指定することで、Torrentブラウザのプラグインページからインストールすることができます。

Torrentブラウザからプラグインを自動でインストールするステップを以下に示します。


1.	Torrent Browserの右上にある歯車をクリックしてください

![1](https://user-images.githubusercontent.com/40309394/54818632-14aee380-4cdd-11e9-845c-7c7d8ac95a1f.png)
  
2.	Pluginタブの中にある **`Install or Upgrade Plugin`** ボタンをクリックしてください

![2](https://user-images.githubusercontent.com/40309394/54819228-8fc4c980-4cde-11e9-92ba-1d4b64e70e64.png) 

3.	 **`Install or Upgrade Plugin`** タブ内のIonBreeders_IMPUTATION-masterフォルダ内にあるIonBreeders_IMPUTATION.zipファイルを指定し **Upload and Install**をクリックしてください。
![3](https://user-images.githubusercontent.com/40309394/54819317-e29e8100-4cde-11e9-91a8-3873b1263a93.png)



# 2. IMPUTATION プラグインマニュアル

### 2-1 機能

(1)	欠測率の高いマーカー、分離比が歪んだマーカーおよび完全連鎖マーカーを除きます。

(2)	ミスマップが原因と考えられるヘテロ率の高いマーカーを除きます。

(3)	多型の得られなかったサイトを除去します。（例：全てのサンプルでB型）

(4)	各マーカーの遺伝距離に基づいて欠測遺伝子型を補完します。

(5)	欠測を補完する前と後の遺伝子型のイメージ図を出力します。

(6)	マーカー間のLODスコアおよび組換え画分のイメージ図を出力します。


### 2-2 入力ファイル

(1)	CSV形式で遺伝子型ファイルを準備してください。ABHプラグインの出力ファイル(`ABH(R/qtl,IonBreeders)`) はR/qtlおよびIMPUTATIONプラグインの入力ファイルとして使用することができます。
 * このCSVファイルはエクセルで開くことができます。
      <img src="https://user-images.githubusercontent.com/40309394/65671484-4d5fb900-e082-11e9-9b82-8caf8e2905c5.png" width="600"> 


(2)	CSVファイルで遺伝子型ファイルを準備してください。エクセルで作成することができます（csvとして保存）。遺伝距離(cM)は推定値でも構いません。欠測値補完の手法で"no_dbl_XO"を選択する場合のみ物理位置の入力が可能です。
  ![distance_file](https://user-images.githubusercontent.com/40309394/65736913-b47b7d00-e117-11e9-8019-12c086bcea37.png)


### 2-3 実行

(1)	プラグインリストから IonBreeders_IMPUTATIONをクリックしてください。

(2)	以下の解析画面が表示されます。設定する内容は以下の通りです。

<kbd><img src="https://user-images.githubusercontent.com/40309394/65737626-ff968f80-e119-11e9-8674-7747b8abd3e1.png" /></kbd>

`Exclude markers with a uniform genotype for all samples` : 全てのサンプルで同じ遺伝子型のマーカーを除きます。

`Exclude markers with a genotyping rate < X% ` : ジェノタイピング率がX％以下のマーカーを除きます (0から100の値を入力します)

`Exclude samples with less than X% of markers genotyped` : ジェノタイピング率がX％以下のサンプルを除きます (0から100の値を入力します)

* Exclude samples with less than X% of markers genotyped ： ジェノタイピングできたマーカー数の比がX％以下のサンプルを除きます (0から100の値を入力します) 。

`If more than X% of samples were genotyped, remove the perfectly correlated markers retaining one representative`  : ジェノタイピング率がX以上のマーカーについて、完全連鎖マーカーを１つに集約します。ジェノタイピング率がもっとも高いマーカーが残ります (0から100の値を入力します。デフォルト値は95％です) 。

`Exclude markers showing a distorted segregation rate with a p-value lower than X` : p値がX以下の分離比が歪んだマーカーを除きます。 (0から1の値を入力します。 デフォルト値は 0.0000000001です。).

`Exclude markers with a ratio of Hetero calls greater than X%` : ヘテロ率がX％以上のマーカーを除きます。  (0から100の値を入力します。デフォルト値は90％です) 。

`Impute the genotype` :遺伝距離に基づいて欠測遺伝子型の補完を行います。imp、 argmax、 maxmarginal、 no_dbl_XO の４つの手法から選んでください。 (各方法については以下の説明をご覧ください). 

`2nd imputation` ：2回目の補完を実行します。 maxmarginalを選択した場合のみ選ぶことができます。maxmarginalによりミスジェノタイプを除いた後にargaxによる補完を行います。この方法は実用育種で利用することを想定しており、研究目的では使用しないでください。

`Output of genotype image` : 遺伝子型の補完前と後の遺伝子型をイメージ図で出力します。

`Output file name prefix` : 出力ファイル名を入力してください。


**Imputationの各手法について**

`imp`: 単一ランダム補完(single random imputation)を実行します。隠れマルコフモデルを使用して与えられた遺伝子型から遺伝子型を模倣した結果を用いています。出力される結果に欠測はありません。

`argmax`: 遺伝子型から各個体について最も可能性の高い遺伝子型を補完する。(複数箇所のマーカー情報を使用、Viterbiアルゴリズムを使用) 出力される結果に欠測はありません。

`maxmarginal`: 各マーカー遺伝子型の確率はcalc.genoprobで計算され、最も確からしい遺伝子型が決定されます。遺伝子型が間違いであると判定されたマーカーは欠測(-)になります。

`no_dbl_XO`: 組み換えの無いマーカー間の欠測を同じ遺伝子型で埋めます。マーカー間に組み換えがある場所は欠測のまま残ります。
(例: A---A---H---H---A → AAAAA---HHHHH---A).

<br>
**遺伝子型の補完についての注意**

この機能は欠測値を持つ個体を削除せずにマーカー回帰によってラフなゲノムスキャンを実行します。
信頼性が低いことに注意してください。使用する際には、欠測の多い個体を排除し、マーカーの順序が正しいことを確認してから実行してください。




### 2-4	出力内容

実行が完了すると以下の項目が画面に表示されます。
 
　　　<img src="https://user-images.githubusercontent.com/40309394/65763462-73f32200-e15e-11e9-9cae-6683289b0734.png">  

`input file=`: プラグインに入力したファイル

`output genotype (R/qtl,IonBreeders)`: R/qtl やIonBreedersのプラグインに対応したフォーマットの出力ファイル

`output genotype (Antmap)`: Antmapの遺伝子型入力ファイルとして利用できる出力ファイル

`output genotype (MAPMAKER)`: MAPMAKER の遺伝子型入力ファイルとして利用できる出力ファイル

`prep file for MAPMAKER`:  MAPMAKERの入力ファイルとして利用できる出力ファイル

`marker names for MAPMAKER`: マーカー名の対応表 (MAPMAKER用)。 MAPMAKERはマーカー名の文字数制限があるため、全てのマーカー名をAMP0001~AMPL9999に変換するため、対応表を出力します。

　　<div align="center">
    <img src="https://user-images.githubusercontent.com/40309394/65842464-c4d56700-e366-11e9-8c23-6cddb31d8d7e.png" width="300">  
　　</div>  
`genotype image`: 入力から各処理をした場合の遺伝子型をイメージ図として出力します。

`output sample list`: サンプル名のリストを出力します。

`list of removed perfectly linked markers`: 完全連鎖マーカーとして削除されたマーカーを出力します。  
出力されるファイルは以下の通りです（エクセルファイルで開くことができます）    
 　　<div align="center">
     <img src="https://user-images.githubusercontent.com/40309394/65842473-d454b000-e366-11e9-9574-2582c575e307.png"  width="400">
 　　</div>   

<br>
<br>
<br>


# バージョン情報
Version 1.0


# 問い合わせ先
小木曽映里　博士(理学)  

demeter@affrc.go.jp 

305-8518 茨城県つくば市観音台2-1-2 

農業・食品産業技術総合研究機構次世代作物開発研究センター



# 使用許諾
IonBreedersソフトウェアの利用は、非商用に限ります。
1. 研究目的での使用は無料で利用可能です。
2. IonBreedersの著作権は国立研究開発法人農業・食品産業技術総合研究機構(NARO)に帰属します。
3. 利用者は、本ソフトウェアを商用以外の目的で改変できるものとします。
4. 改変したソフトウェアは Web サイト等、公衆が視認できる媒体にて公開するものとします。
5. 改変したソフトウェアの改変部分に関しては、改変した利用者がその該当部分の著作権を保持します。該当箇所が分かるよう、ソースコードにその旨を記載することとします。
6. IonBreedersの販売、貸与、ライセンスの再利用、事業目的などへの利用はできません。商業利用のためには商業利用の許可が必要です。
7. NAROは、IonBreedersのダウンロードおよび使用によって直接的または間接的に引き起こされた、または引き起こされたと考えられるいかなる損害または損失についても責任を負いません。
8. IonBreedersは変更または事前通知なしに配布が取り消される可能性があります。IonBreedersを使用して得られた結果が学術誌等に使用されている場合は、IonBreedersの論文を引用してください。


（C）2019年 国立研究開発法人農業・食品産業技術総合研究機構(NARO)が著作権を有しています

# こちらを引用してください
Ogiso-Tanaka E, Yabe S and Tanaka T (2019)

**IonBreeders: semi-automated bioinformatics plugins toward genomics-assisted breeding.**

