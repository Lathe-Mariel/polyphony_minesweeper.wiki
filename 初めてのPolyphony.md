# まずはLチカしてみる

　高位合成でFPGAを使う場合，登場する要素が多いため最初は全体像を把握するのが難しいと思います．  
　Pythonのコードで記述する回路とFPGAの物理的なピン（足）との対応について全体像を次の図に示します．  
　Pythonコードでの変数の識別子とコンパイル後のVerilog上でのIN/OUTの端子名，及び物理制約ファイル上での端子の番号，それぞれがどのように対応するかを確認してください．  
![](https://github.com/Lathe-Mariel/polyphony_minesweeper/blob/main/doc/polyphony_lchika_2.png)
<small>※Pin10はTang Nano 9KのオンボードLED1に接続されている</small>  
<small>※Pin52はTang Nano 9Kボードに搭載された水晶発振子に接続されている</small>  
  
  
```Lchika.py
from polyphony import module,   is_worker_running
from polyphony import Port
from polyphony import bit, bit32

@module
class Lchika:
  def __init__(self):
    self.clock = Port(bool, 'in')
    self.onBoardLED1 = Port(bool, 'out')

    self.append_worker(self.main)

  def main(self):
    counter:bit32 = 0
    while is_worker_running():
      if (self.clock == 1):
        counter = (counter + 1) % 24000000
        if (counter < 12000000):
          self.onBoardLED1.wr(1)
        else:
          self.onBoardLED1.wr(0)
```

  
  
```top.sv
module top(
  input wire clk,
  output wire led1
);

  Lchika_m inst(
  .clock(clk),
  .onBoardLED1(led1)
  );

endmodule
```
  
![](https://github.com/Lathe-Mariel/polyphony_minesweeper/blob/main/doc/polyphony2.png)
  

  
```top.cst
IO_LOC "clk" 52;
IO_PORT "clk" IO_TYPE=LVCMOS18 PULL_MODE=UP;

IO_LOC "led1" 10;
IO_PORT "led1" IO_TYPE=LVCMOS18 PULL_MODE=UP DRIVE=8;
```
  
