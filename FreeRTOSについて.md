# FreeRTOSについての調査まとめ

## FreeRTOSの入手
 * [freertos.org](http://www.freertos.org) の`Download Source`でダウンロードページに飛び、`Download Source Code and Projects` をクリックするとダウンロードが始まる。
ただし、こちらでは直接自己解凍形式のExeファイルにリンクされるようなのでZipでほしい場合は [ここ](https://sourceforge.net/projects/freertos/files/FreeRTOS/) からダウンロード。

## FreeRTOSシミュレータ
 * [ここ](http://www.freertos.org/FreeRTOS-Windows-Simulator-Emulator-for-Visual-Studio-and-Eclipse-MingW.html) によるとVisual Studio Community 2015なら特に何もせずにシミュレータが動く模様。実際にFreeRTOS/Demo/WIN32-MSVCを実行してコマンドプロンプトにて動作しているのを確認した。