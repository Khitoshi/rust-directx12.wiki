# window_procedure
## 参考
[DirectXを始める前にウィンドウを作ろう-ウィンドウプロシージャの作成](https://yttm-work.jp/directx/directx_0026.html#head_line_03)

## ウィンドウプロシージャとは
ウィンドウメッセージをアプリケーション内で振り分けるための通関手続きを行う関数  
言い換えるならば,OSから送られてきたメッセージを処理するための`コールバック関数`

<details>
<summary>コールバック関数</summary>
コールバック関数とは、コンピュータプログラム中で、   
ある関数を呼び出す際に引数などとして引き渡される別の関数のこと
</details>

## 引数&戻り値の情報
|   | 型 | 命名 | 説明 |
| ------------- | ------------- | ------------- | ------------- |
| 第一引数  | HWND    | hwnd   | メッセージが送信されたウィンドウのハンドル
| 第二引数  | UINT    | msg    | 送信されたメッセージ
| 第三引数  | WPARAM  | wparam | メッセージに関する付加情報
| 第四引数  | LPARAM  | lparam | メッセージに関する付加情報
| 戻り値    | LRESULT |        | メッセージに対する処理を行ったか  行った:0   行ってない:DefWIndowProcの戻り値  


# WNDCLASSW
## 参考
公式docs
[WNDCLASSW 構造体 (winuser.h)](https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/ns-winuser-wndclassw)

## WNDCLASSWとは
ウィンドウの見た目と動作を設定するウィンドウクラスを設定する構造体

## 主な構造体変数

|変数名|今回の設定|内容
|---|---|---|
|style| 0|ウィンドウクラスのスタイルの設定 0の場合は特に設定なし [その他の設定にはCS_HREDRAWやCS_VREDRAW等](https://learn.microsoft.com/ja-jp/windows/win32/winmsg/window-class-styles#constants)がある|
|lpfnWndProc| Some(window_procedure)|ウィンドウ プロシージャへのポインター|
|cbClsExtra| 0| ウィンドウクラスに関連付けられた追加メモリを確保するためのバイト数を指定します。0を設定すると追加メモリは確保されません。|
|cbWndExtra| 0|各ウィンドウに関連付けられた追加メモリを確保するためのバイト数を指定します。0を設定すると追加メモリは確保されません。|
|hInstance| unsafe { GetModuleHandleW(null_mut()) }|ウィンドウプロシージャが関連付けられているインスタンス（アプリケーション）へのハンドル。nullを渡すと現在のプロセスのインスタンスハンドルを取得を取得する|
|hIcon| null_mut()|クラス アイコンへのハンドル。nullを設定するとdefaultのアイコンが設定される|
|hCursor| null_mut()|クラス カーソルへのハンドル。nullを設定するとカーソルは設定されない|
|hbrBackground| null_mut()|クラスの背景ブラシへのハンドル。何も描画されていない場合に表示される色。これはあまり考えなくてもいい項目|
|lpszMenuName| null_mut()|リソースファイルに名前が表示されるクラスメニューのリソース名。 nullを設定するとメニューは表示されない|
|lpszClassName| window_class_name.as_ptr()|ウィンドウクラスの名前を指定します。|

<details>
<summary>cbClsExtraとcbWndExtraの違い</summary>
cbWndExtraは各ウィンドウに関連付けられた追加メモリのサイズを指定します。<br>
これは、各ウィンドウごとに独立しているため、異なるウィンドウ間でデータを共有することはありません。<br>
そのため、複数のウィンドウを作成する場合や、特定のウィンドウに特定のデータを関連付けたい場合に使用します。<br>
</details>

## より詳しく
[Direct3D12-ゲームグラフィックス実践ガイド](https://www.amazon.co.jp/Direct3D12-ゲームグラフィックス実践ガイド-Pocol/dp/4297123657)を買って読みましょう
