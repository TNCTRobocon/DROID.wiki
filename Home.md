Welcome to the DROID wiki!<br>
ここではモタドラのコマンドの説明を記入しておきます。<br>
・sel address ：機能はアドレスが一致した時に命令を受け取るようになるコマンドです。addressの値は16～32です。<br>
・reboot:再起動します。<br>
・recall:直前のコマンドを再実行する。<br>
・echo (str):送った文字列が返ってきます。<br>
・repeat:コマンドを繰り返します。例：repeat echo A<br>
・get:登録されているモタドラ内の変数の値を得る。<br>
・set:指定した変数に値を代入。例：set p 0.001<br>
・dt : デューティー比でモタドラを制御するコマンド。例：dt 0.5<br>
・dta : 同上。立ち上がりが緩やか　例：dts 0.5<br>
・mode:pidモードの変更。（p:1,pi:2,pd:3）<br>
・mc:ロリコンによる回転数のPID制御<br>
・sc:ロリコンによる角度制御（遅い、雑)　例：sc 175<br>
・ev:エンコーダーの値を制御周期と同じタイミングで表示<br>
・period:PID制御の周期変更<br>
・rady:モーターのmc命令を一斉にセットするコマンド。(値セット)<br>
・go:radyで設定した値で一斉動作<br>
・stop:モーターの全停止<br>