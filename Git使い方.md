# 開発の流れ
1. masterでpullして最新の状態にする．
1. checkout -b dev で自分のところで開発する．
1. masterが進んでいる可能性があるから，masterにcheckoutしてpullしてくる
1. ここで分かれ道
  1. masterからdevをmergeしてconflict解消してまたcommitしてpush(一旦devの方にmergeしてきて確かめてからの方がbetter)
  1. devからmasterをrebaseしてconflict解消して, masterからdevをmerge -no-ffしてpush. (-no-ff)しないとmasterの歴史になる．多分この方がcommitが綺麗になるけどまだやってない．
  1. 本当だったらremoteのdevにpushしてpull requestを送る?今は自分でmergeしてokだから不要

- merge，conflict対応 https://www.r-staffing.co.jp/engineer/entry/20190927_1
- rebaseについて https://www-creators.com/archives/1943
- 最新コミットに戻る `git reset --hard HEAD`