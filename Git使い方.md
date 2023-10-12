# 開発の流れ
1. masterブランチからpullして最新にする `git checkout master`, `git pull`
1. 開発用ブランチを切って開発する． `git checkout -b dev_{name}`
1. addとcommit． `git add .`, `git commit -m "hogehoge"`
1. remoteのmasterが進んでいる可能性があるから，masterにcheckoutしてpullしてくる． `git checkout master`, `git pull`
1. ここから分かれ道
* masterからdevをmerge， `git checkout master`, `git merge dev_{name}`
* devからmasterをmergeしてconflict解消してから，masterからdevをmerge， `git merge master`, `git checkout master`，`git merge dev_{name}`
* devからmasterをrebaseしてconflict解消してからから，masterからdevをmerge -no-ff(-no-ffしないとmasterの歴史になる．) `git rebase master`, `git checkout master`，`git merge --no-ff dev_{name}`
* devからmasterをmergeしてconflict解消してからから，remoteのdevにpushしてpull request.
# その他
- merge，conflict対応が少し怖く無くなる `https://www.r-staffing.co.jp/engineer/entry/20190927_1`
- rebaseについて `https://www-creators.com/archives/1943`
- 最新コミットに戻る(編集したファイルが消える) `git reset --hard HEAD`