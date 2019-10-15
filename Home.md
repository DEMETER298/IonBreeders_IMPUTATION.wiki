# IonBreeders version 1.0
IonTorrentのTorrentSuite上で動作するジェノタイピングとゲノム選抜のためのプラグインです。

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



# 2. プラグインマニュアル
## 2-2 IMPUTATIONプラグイン

### 2-2-1 機能

(1)	欠測率の高いマーカー、分離比が歪んだマーカーおよび完全連鎖マーカーを除きます。

(2)	ミスマップが原因と考えられるヘテロ率の高いマーカーを除きます。

(3)	各マーカーの遺伝距離に基づいて欠測遺伝子型を補完します。

(4)	欠測を補完する前と後の遺伝子型のイメージ図を出力します。

### 2-2-2 入力ファイル

(1)	CSV形式で遺伝子型ファイルを準備してください。ABHプラグインの出力ファイルはR/qtlの入力ファイルとして使用することができます。
 
(2)	タブ区切りテキストファイルで遺伝子型ファイルを準備してください。遺伝距離は推定値でも構いません。
 

### 2-2-3 実行

(1)	プラグインリストから IonBreeders_Imputationをクリックしてください。

(2)	以下の解析画面が表示されます。設定する内容は以下の通りです。

![image](https://user-images.githubusercontent.com/40309394/54862886-68283c80-4d84-11e9-90c5-c57cb4c92167.png)
 
* Exclude markers with a uniform genotype for all samples：全てのサンプルで同じ遺伝子型のマーカーを除きます。

* Exclude markers with a genotyping rate < X% ： ジェノタイピング率がX％以下のマーカーを除きます (0から100の値を入力します) 。

* Exclude samples with less than X% of markers genotyped ： ジェノタイピングできたマーカー数の比がX％以下のサンプルを除きます (0から100の値を入力します) 。

* If more than X% of samples were genotyped, remove the perfectly correlated markers retaining one representative　： ジェノタイピング率がX以上のマーカーについて、完全連鎖マーカーを１つに集約します。ジェノタイピング率がもっとも高いマーカーが残ります (0から100の値を入力します。デフォルト値は70％です) 。

* Exclude markers showing a distorted segregation rate with a p-value lower than X ： p値がX以下の分離比が歪んだマーカーを除きます。 (0から1の値を入力します。 デフォルト値は 0.0000000001です。).

* Exclude markers with a ratio of Hetero calls greater than X% ： ヘテロ率がX％以上のマーカーを除きます。  (0から100の値を入力します。デフォルト値は50％です) 。

Impute the genotype based on the selected genetic distance method among four options:
遺伝距離に基づいて欠測遺伝子型の補完を行います。imp、 argmax、 maxmarginal、 no_dbl_XO の４つの手法から選んでください。 (各方法については以下の説明をご覧ください). 

*  `2nd imputation` ：2回目の補完を実行します。 maxmarginalを選択した場合のみ選ぶことができます。maxmarginalによりミスジェノタイプを除いた後にargaxによる補完を行います。この方法は実用育種で利用することを想定しており、研究目的では使用しないでください。

* `Output of genotype image` : 遺伝子型の補完前と後の遺伝子型をイメージ図で出力します。
Output file name prefix: 出力ファイル名を入力してください。

**Imputationの各手法について**

`imp`: 単一ランダム補完(single random imputation)を実行します。隠れマルコフモデルを使用して与えられた遺伝子型から遺伝子型を模倣した結果を用いています。出力される結果に欠測はありません。

`argmax`: 遺伝子型から各個体について最も可能性の高い遺伝子型を補完する。(複数箇所のマーカー情報を使用、Viterbiアルゴリズムを使用) 出力される結果に欠測はありません。

`maxmarginal`: 各マーカー遺伝子型の確率はcalc.genoprobで計算され、最も確からしい遺伝子型が決定されます。遺伝子型が間違いであると判定されたマーカーは欠測(-)になります。

`no_dbl_XO`: 組み換えの無いマーカー間の欠測を同じ遺伝子型で埋めます。マーカー間に組み換えがある場所は欠測のまま残ります。
(例: A---A---H---H---A → AAAAA---HHHHH---A).


**遺伝子型の補完についての注意**

この機能は欠測値を持つ個体を削除せずにマーカー回帰によってラフなゲノムスキャンを実行します。
信頼性が低いことに注意してください。

使用する際には、欠測の多い個体を排除してから実行してください。




(3)	出力内容

実行が完了すると以下の項目が画面に表示されます。
 
![image](https://user-images.githubusercontent.com/40309394/54862934-395e9600-4d85-11e9-877f-e940bf2720f9.png)

`genotype data before excluding perfectly correlated markers`: 入力した遺伝子型ファイルが表示されます。

`input file`: 完全連鎖マーカーが除去された遺伝子型ファイルが表示されます。

`output genotype (R/qtl)`:  R/qtl形式の遺伝子型ファイル (.csv)

`output genotype (Antmap)`: Antmap形式の遺伝子型ファイル (.raw)

`output genotype list (MAPMAKER)`: マーカー名の対応表 (MAPMAKER用)

`marker names for MAPMAKER`: MapMerに対応した形式の遺伝子型ファイル(.raw)。MapMakerではマーカー名の文字数に制限があるため、マーカー名をAMP00Xという名前に変換して出力します。マーカー名の対応は`output genotype list (MAPMAKER)`を参照ください。

`genotype image`: 遺伝子型を補完する前と後の遺伝子型イメージ図を出力します。

`output sample list`: サンプル名のリスト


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

