# メンバーをPimホームページに追加する方法(手順に誤りがあったので修正中です。)
[Pimホームページのメンバー](https://pim-shimane.com/member/)にメンバー(自分)を追加する手順です。

**ここで説明するやり方はGitを知らない人向けです。**  
なるべく手間がかからない方法でやってます。  
Gitについて知識がある方は[こちら](https://github.com/pim-shimane/pim-homepage/blob/master/docs/pimhackmemo.md)を参考にしてください。

## 必要なもの
* PC(スマホでもできますがオススメしません)
* Webブラウザ
* GitHubアカウント

## 手順
### 1. GitHubアカウントを作成する。  
既にアカウントがある方はそれを利用してください。  
**ただし、このGitHubアカウントで設定されているアバター画像がPimホームページに掲載されるので注意してください。**  
GitHubのアカウント作成は[こちら](https://github.com/join)からどうぞ  
英語で書かれててよく分からないって人は[ここ](https://qiita.com/rshibasa/items/f62db870ed573ca4dced)を参考にしてください。
  
### 2. メンバーのページファイルを作成する。
ここからの作業はGitHubにログインしている状態で行ってください。  
[こちら](https://github.com/pim-shimane/pim-homepage/tree/add-member/_members)から**Create new file**を選択する。
![create new file](https://raw.githubusercontent.com/pim-shimane/pim-homepage/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2014.30.40.png)
  
**この下の背景の色が変わっているテキストをコピペして情報を書き換えてください。**  
紛らわしいですが---で囲まれたところでは「 # 」以降がコメントアウトになっていてWebページとしては表示されません。  
---で囲まれていないところはマークダウン記法と呼ばれる書き方になっています。詳しくは[Google先生](https://www.google.co.jp/search?q=%E3%83%9E%E3%83%BC%E3%82%AF%E3%83%80%E3%82%A6%E3%83%B3+%E6%9B%B8%E3%81%8D%E6%96%B9&rlz=1C5CHFA_enJP725JP725&oq=%E3%83%9E%E3%83%BC%E3%82%AF%E3%83%80%E3%82%A6%E3%83%B3&aqs=chrome.4.69i57j69i61j69i59j0l3.15993j0j7&sourceid=chrome&ie=UTF-8)に聞いてください。
```
---
layout: page ## 書き換えないで
name: 島大 太郎 ## 自分の名前
github: taro ## GitHubのアカウント名
soft_hard: 30 ## 0から100でハードウェアかソフトウェアか
enjoy_work: 15 ## 0から100で趣味よりか仕事よりか
---

## 名前
- {{ page.name }}

## 学部・学科
- 人間科学部 福祉社会コース

## なんでPimに入ろうと思ったの？
- エンジニア系に興味をもったため

## 出身地と、そこのお気に入りポイント
- 静岡
- マグロがおいしいところ

## 主なスキル
- スモウルビー
- CPU設計

## リンク
- [Github](https://github.com/{{ page.github }})
```
このサンプルだと[こんな感じ](https://pim-shimane.com/members/ShimadaiTaro/)で表示されます。　　  

**書き換えが終わったらファイル名を自分の名前で半角で「〇〇.md」でつけてください。**
![Edit file](https://raw.githubusercontent.com/pim-shimane/pim-homepage/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.22.34.png)


### 3. 作成したファイルをコミットする
下の方にある**Commit new file**を選択します。ラジオボタンの選択肢は上の方のままにして下さい。
![commit new file](https://github.com/pim-shimane/pim-homepage/blob/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.51.46.png?raw=true)
  
### 4. add-memberからmasterへプルリクエストする
自分が作成したmdファイルがあることを確認してPull requestsを選択します。
![pull requests](https://github.com/pim-shimane/pim-homepage/blob/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.52.24.png?raw=true)

**New pull request**を選択します。
![new pull requests](https://github.com/pim-shimane/pim-homepage/blob/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.53.00.png?raw=true)

compare: masterの部分で**add-member**を選択します。base: masterはそのままにしてください。
![new pull requests](https://github.com/pim-shimane/pim-homepage/blob/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.53.59.png?raw=true)

**Create pull request**を選択します。
![create pull  requests](https://github.com/pim-shimane/pim-homepage/blob/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.54.22.png?raw=true)

**Create pull request**を選択します。コメントはあってもなくてもいいです。
![create pull requests](https://github.com/pim-shimane/pim-homepage/blob/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.54.41.png)

この画面が表示されればプルリクエスト完了です。  
あとはこのプルリクがマージされるのを待つだけです。マージはページの管理者の人が気づいたらやってくれます。  
すぐにページが更新して欲しかったら管理者に催促して下さい。
![created pull requests](https://github.com/pim-shimane/pim-homepage/blob/md-picture/pictute_file/%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202018-03-10%2015.55.04.png?raw=true)

何かミスがあれば管理者から指摘されるので大丈夫です。お疲れ様でした。
  