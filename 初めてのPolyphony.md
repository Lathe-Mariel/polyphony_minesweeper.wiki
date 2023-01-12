# まずはLチカしてみる

　高位合成でFPGAを使う場合，登場する要素が多いため最初は全体像を把握するのが難しいと思います．  
　Pythonのコードで記述する回路とFPGAの物理的なピン（足）との対応について全体像を次の図に示します．  
　Pythonコードでの変数の識別子とコンパイル後のVerilog上でのIN/OUTの端子名，及び物理制約ファイル上での端子の番号，それぞれがどのように対応するかを確認してください．  
![](https://github.com/Lathe-Mariel/polyphony_minesweeper/blob/main/doc/polyphony_lchika_2.png)
<small>※Pin10はTang Nano 9KのオンボードLED1に接続されている</small>  
<small>※Pin52はTang Nano 9Kボードに搭載された水晶発振子に接続されている</small>  
  
  
　PythonソースコードをPolyphonyでコンパイル（高位合成）すると，ファイル名に `_m` というポストフィックスが付いたVerilogファイルが生成されます．  
これが高位合成の成果物です（正確にはもう1つ生成されるファイルがある）．  
  
#### Pythonで記述した回路
（これを高位合成によってVerilogにコンパイルする）  
  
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

  
　SystemVerilog（あるいはVerilog）で記述するtopモジュールで行うのは，基本的には配線の結合のみです．  
　しかし，SystemVerilogファイルに，HDL記述でモジュールを作ったり，ベンダ提供のIPを使ったりすることもできます．  
　それらを，高位合成によって生成したモジュールと組み合わせてFPGAデザインを行うこともできます．  
  
  
#### SystemVerilogで記述するtopモジュール
（中で高位合成で生成したLchika_m.vをインスタンス化している）  
  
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
  
　各々のモジュールが持つ信号をモジュール間で接続する方法に絞って，次の図に示す．  
　ラベル（識別子）の対応関係に注意されたし．  
  
![](https://github.com/Lathe-Mariel/polyphony_minesweeper/blob/main/doc/polyphony2.png)
  
  
　`SystemVerilog記述内の信号線（wireやreg，logic）`　と　`FPGAチップの物理的なピン`　との対応付けは，物理制約ファイルに記述する（GUIによる設定ツールもある）．  
　上の図では線が省略されていますが， `FPGAチップの物理的なピン`（例えばPin52）　と　`Tang Nano 9Kボード上のデバイス（例えば水晶振動子）`　との接続は物理的な配線（基板上のパターン）です．ボードメーカ提供のSchematicsで確認してください．  
  
  
#### 物理制約ファイル  
```top.cst
IO_LOC "clk" 52;
IO_PORT "clk" IO_TYPE=LVCMOS18 PULL_MODE=UP;

IO_LOC "led1" 10;
IO_PORT "led1" IO_TYPE=LVCMOS18 PULL_MODE=UP DRIVE=8;
```
  
