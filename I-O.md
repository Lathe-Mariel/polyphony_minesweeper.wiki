# I/O

## まずはimport
```
from polyphony.io import Port
```
  
## I/Oポートはクラス変数として宣言しておく
　基本的な使い方を次に示します．

```
from polyphony.io import Port

@module
class Lchika:
  def __init__(self):
    self.swA = Port(bool, 'in')  # 入力ポートを宣言
    self.led = Port(bool, 'out') # 出力ポートを宣言

    self.interval = interval
    self.append_worker(self.main)

  def main(self):
    while is_worker_running():
      if(self.swA.rd() == 0):    # swAの押下状態を読み出し(Tang Nano 9KのSWは負論理)
        self.led.wr(1)           # LEDを点灯
```
  
### 間違いがち
　次のような間違いに注意されたい．
```
if(self.swA == 0):                # self.swAはPortオブジェクトなので，ここでの意図とは違う記述となる
```
  
  
```
self.led = 1                      # クラス変数へは代入できないのでエラーになる．意味的にも，ここでの意図とは違う記述である
```
  
  
### 入力ポート（IN）からの読み出し
  
```

```
  
### 出力ポート（OUT）への書き込み
  
  
```

```
  