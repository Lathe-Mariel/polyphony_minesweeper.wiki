# まずはLチカしてみる

　高位合成でFPGAを使う場合，登場する要素が多いため最初は全体像を把握するのが難しいと思います．  
　Pythonのコードで記述する回路とFPGAの物理的なピン（足）との対応について全体像を次の図に示します．  
　Pythonコードでの変数の識別子とコンパイル後のVerilog上でのIN/OUTの端子名，及び物理制約ファイル上での端子の番号，それぞれがどのように対応するかを確認してください．  
![](https://github.com/Lathe-Mariel/polyphony_minesweeper/blob/main/doc/polyphony_lchika_2.png)