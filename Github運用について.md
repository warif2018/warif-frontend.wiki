### ブランチモデル
ブランチモデルはgit-flowで定義されている6種類のブランチを利用していきます。
- masterブランチ
- developブランチ
- featureブランチ
- releaseブランチ
- hotfixブランチ
- supportブランチ

git-flowをインストールする必要はありませんが、ブランチ名のプレフィックスとして適切な物を利用してください。

参考： http://tracpath.com/bootcamp/learning_git_git_flow.html#git-flow6

### issueを立てる
新しく作業を始める場合は、まずissueを立てて**アサインを自分に変更**してください。  
issueのタイトルはストーリーやタスクにちなんだもので日本語でも英語でも良いです。  
シンプルでわかりやすいものにしましょう。

issueを立てたらそのIDを利用して、ブランチを切ります。  
ブランチ名の最初にアンダースコア区切りでつけます。 
※ブランチ名はもちろん英語で！ 
```
$ git checkout -b "feature/#1_display_player"
$ git branch
  develop
* feature/#1_display_player
  master
```

### コミットをする
コミットログには関連するissueIDを末尾に追加してください。そうすることで、issueリストにコミットが関連づけられます。  
```
git commit --allow-empty -m "test commit #1"
```

### コミットをプッシュする
普通にpushする
```
git push
```

### マージ作業はプルリクエストを送信してください
プルリクエストのマージ時に関連Issueのクローズを行いたいので  
プルリクエストの説明文に `Close #9` のようにClose [Issue ID]を追加してください。
閉じたいIssueを複数記述することも可能です。


なるべく別の人間がプルリクに目を通し、マージ作業をします。
（基本的に宮がやります。）
