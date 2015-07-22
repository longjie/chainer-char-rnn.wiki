Welcome to the chainer-char-rnn wiki!

CharRNN.py

LSTMを用いたRNNのクラス。
[The Unreasonable Effectiveness of Recurrent Neural Networks](http://karpathy.github.io/2015/05/21/rnn-effectiveness/)

* EmbedID(n_vocab, n_units)
Wordをベクトルに変換する層

* 3層のRNN

* forward_one_step
state: 各層(c1, h1, c2, h2)の状態を保存するVariable

  全層ドロップアウト.
  隠れ層 h0, h1, h2
 h1_in <- l1_x(h0+

* predict: 順方向の評価
sample.pyで使う

# train.py
* CharRNN (n_vocab, n_units)
n_vocabは入力の数。
* (optimizers.RMSprop)[http://docs.chainer.org/en/latest/reference/optimizers.html#chainer.optimizers.RMSprop)

* load_data
テキストファイルからdataset(文字数分のndarray, 各文字がintになってる)とwords(文字のリスト)とvocabulary(文字の種類)を返す。wordsは使ってない。

*[model.collect_parameters()](http://docs.chainer.org/en/latest/reference/core/function_set.html#chainer.FunctionSet.collect_parameters)

