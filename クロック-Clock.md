# クロック Clock
  
高位合成はクロック単位の処理を記述するのは苦手です．
そこで，1秒を生成するロジックはSystemVerilogで記述し，1秒を刻むクロックを作ります．
Python上に記述するクラス（モジュール）へ，そのクロックを入力することで，Python上で1秒ごとにトグルする信号を得ます．
SystemVerilog記述を次に示します．
  
```top.sv
`default_nettype none

module top (
  input  wire clk,
  output wire boardLED1,    # TangNano9KのオンボードLED
);

  logic       oneSecondClk;    # 1秒おきにトグルする
  logic       oneSecondOverflow;    # 1秒を作るためのカウンタ

  oneSecondTimer_m inst (
    .clk(clk),
    .rst(1'b0),
    .boardLED1(boardLED1),
    .oneSecondClk(oneSecondClk),
  );

  timer #(
    .COUNT_MAX(27000000)          # TangNano9Kには27MHzの水晶振動子が搭載されている
  ) inst_1 (
    .clk (clk),                   # システムクロック（TangNano9Kでは27MHzでトグルしている）
    .overflow(oneSecondOverflow)  # 1秒ごとにトグルさせる信号
  );
endmodule

module timer #(        # Timerモジュール 任意のクロック数で信号(overflow)をトグルさせる
  parameter COUNT_MAX = 27000000    # デフォルト値
) (
  input  wire  clk,        # カウントに使用するクロック
  output logic overflow    # カウントアップ時にトグルさせる信号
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
  