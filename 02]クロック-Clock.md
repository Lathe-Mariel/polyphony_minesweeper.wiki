# クロック Clock
  
高位合成はクロック単位の処理を記述するのは苦手です．  
そこで，1秒を生成するロジックはSystemVerilogで記述し，top.svの中で1秒を刻むクロックを作ります．  
Python上に記述するクラス（モジュール）へ，そのクロックを入力することで，Python上で1秒ごとにトグルする信号を得ます．  
  
![](https://github.com/Lathe-Mariel/polyphony_minesweeper/blob/main/doc/polyphony_clock.png)
  
SystemVerilog記述を次に示します(top.sv)．  
  
  
```top.sv
`default_nettype none

module top (
  input  wire clk,
  output wire boardLED1,            # TangNano9KのオンボードLED
);

  logic       oneSecondClk;         # 1秒おきにトグルする
  logic       oneSecondOverflow;    # 1秒ごとにワンショットのパルスを得る

  oneSecondTimer_m inst (
    .clk(clk),
    .rst(1'b0),
    .boardLED1(boardLED1),
    .oneSecondClk(oneSecondClk),
  );

  always@(posedge oneSecondOverflow)begin     //ワンショットのパルスを元に1秒ごとにトグルする信号を生成
    oneSecondClk <= oneSecondClk + 1'b1;
  end

  timer #(
    .COUNT_MAX(27000000)             # TangNano9Kには27MHzの水晶振動子が搭載されている
  ) inst_1 (
    .clk (clk),                      # システムクロック（TangNano9Kでは27MHzでトグルしている）
    .overflow(oneSecondOverflow)     # 1秒ごとにトグルさせる信号
  );
endmodule

module timer #(                      # Timerモジュール 任意のクロック数で信号(overflow)をトグルさせる
  parameter COUNT_MAX = 27000000     # デフォルト値
) (
  input  wire  clk,                  # カウントに使用するクロック
  output logic overflow              # カウントアップ時にワンショットのパルスを生成
);

  logic [31:0] counter = 'd0;

  always_ff @ (posedge clk) begin
    if (counter == COUNT_MAX) begin
      counter  <= 'd0;
      overflow <= 'd1;
    end else begin
      counter  <= counter + 'd1;
      overflow <= 'd0;
    end
  end
endmodule

`default_nettype wire
```
  
  
Pythonで記述する回路は，1秒ごとにトグルする信号を読み取り，それに応じてオンボードLEDの点灯状態を変化させるだけのものです．  
コードを次に示します．  
  
```oneSecondTimer.py
from polyphony import module, is_worker_running
from polyphony.io import Port
from polyphony.typing import bit, bit8

@module
class oneSecondTimer:

  def __init__(self):
    self.boardLED1 = Port(bit, 'out')       #onboard LED on TangNano9K
    self.oneSecondClk = Port(bool, 'in')    # SystemVerilogで作った1秒トグル信号を入力する

    self.append_worker(self.main)

  def main(self):
    while is_worker_running():
      if(self.oneSecondClk == 1):
        self.boardLED1.wr(1)
      else:
        self.boardLED1.wr(0)

m = oneSecondTimer()
```
  
  
この様にPythonが得意な処理はPython側に記述し，HDLが得意な処理はHDL（SystemVerilo/Verilog）側で担当することで，効率よく回路を記述できます．  
2つを同時に考える必要があるので，慣れるまでは少し複雑に感じるかもしれません．  
  
  