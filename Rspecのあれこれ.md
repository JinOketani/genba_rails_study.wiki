## Specの書き方
```
describe [使用を記述する対象（テスト対象）], type: [specの種類] do
  context [ある状況・状態] do
    [事前準備]
  end

  it [使用の内容（期待の概要）] do
    [期待する動作]
  end
```
**describe, contextを何個も重ねて使うこともできるよ！**

## System Specのコード例
```
describe '〜機能', type: :system do
  describe '登録', do

    context 'Aの場合'
      before do
        # 事前準備（context内を確認する上で事前に必要なものはここで用意する）
      end

    it 'Aすること（〜する, 〜になること..分かりやすい日本語で..）' do
      # 期待する動作
    end
     .
     .
     .
  end
end
```