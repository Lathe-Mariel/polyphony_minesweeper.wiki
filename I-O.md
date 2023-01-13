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
  
### 出力ポート（OUT）へbit8（1バイト）の書き込み
　マトリクスLEDのダイナミック点灯を例に，1バイトを出力するプログラムを次に示します．  
  
```plural.py
from polyphony import module, is_worker_running
from polyphony.io import Port
from polyphony.typing import bit, bit8

@module
class Plural:

    def __init__(self):
        self.col = Port(bit8, 'out')    # top.svと接続する8ビットの配線
        self.row = Port(bit8, 'out')
        self.append_worker(self.main)

    def main(self):
        frameBuffer:List[bit] =[0,1,1,1,1,1,0,0,
                                0,1,0,0,0,0,1,0,
                                0,1,0,0,0,0,1,0,
                                0,1,0,0,0,0,1,0,
                                0,1,1,1,1,1,0,0,
                                0,1,0,0,0,0,0,0,
                                0,1,0,0,0,0,0,0,
                                0,1,0,0,0,0,0,0]

#MatrixLED Driver
            for i in range(8):                 # 8行繰り返す
                self.row.wr(i)
                self.col.wr(frameBuffer[i])    # 8ビットの書き込み
```
  
  
　SystemVerilogファイル`top.sv`を次に示します．
  
```top.sv
module top (
  input  wire clk,
  input  wire sw1,

  output wire [7:0] anode,
  output wire [7:0] cathode
);

  logic [7:0] row, col;
  assign cathode = col;
  assign anode = ~row;
  assign io86 = sw1;

  LEDMatrixAB_m inst (
    .clk(clk),
    .rst(1'b0),
    .swA(sw1),
    .col(col),
    .row(row)
  );

endmodule
```
  
  