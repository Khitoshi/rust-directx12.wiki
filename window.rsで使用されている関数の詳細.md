# window_procedure
## 参考
[DirectXを始める前にウィンドウを作ろう-ウィンドウプロシージャの作成](https://yttm-work.jp/directx/directx_0026.html#head_line_03)

## ウィンドウプロシージャとは
ウィンドウメッセージを処理するためのコールバック関数です<br>
ウィンドウハンドル、メッセージ、およびメッセージのパラメータを受け取り、それぞれのメッセージに対応する適切なアクションを実行します。<br>
この関数はOSから呼び出され、ウィンドウメッセージをアプリケーション内で分配します。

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


# RegisterClassW
## 参考
[ウィンドウの作成 - Rustで作るWindowsアプリ](https://yu-nix.com/archives/windows-rs-create-window/#RegisterClassW%E9%96%A2%E6%95%B0)
## RegisterClassWとは
>この関数はCreateWindowExW関数で使用するウィンドウクラスを登録します。引数はWNDCLASSWへのポインタになっています。この関数は成功するとアトムを返します。アトムとは整数のことで、これは登録されているウィンドウクラスを一意に識別するものです。関数が失敗した場合は0を返します。
アプリケーションが登録するウィンドウクラスは終了と同時に登録が解除されますがDLLがアンロードされる場合は異なり、登録解除されません。DLLの場合は明示的な解除が必要です。

つまりCreateWindowExW関数で使用したいウィンドウクラスを引数に入れる必要があるということになる

## 要素
| 関数名 | 引数型 | 戻り値 |
|---|---|---|
| RegisterClassW | *const WNDCLASSW | ATOM |

# CreateWindowExW
## 参考

## CreateWindowExWとは
CreateWindowExWとは、新しいウィンドウを作成し、そのハンドルを戻り値として返す関数。

## 構成要素
|  |型|今回の設定 | 内容 |
|---|---|---|---|
|dwExStyle|DWORD|0|ウィンドウの拡張ウィンドウスタイルを設定。例えばWS_EX_TRANSPARENTを設定すると透明になる|
|lpClassName|LPCWSTR|window_class_name.as_ptr()|ウィンドウクラスの名前を指定します。これは以前にRegisterClassExW関数で登録したウィンドウクラスの名前である必要がある|
|lpWindowName|LPCWSTR|to_wstring("Hello, world!").as_ptr()|ウィンドウのタイトルバーに表示されるテキストを指定します。今回は「Hello, world!」がタイトルに置かれる|
|dwStyle|DWORD|WS_OVERLAPPEDWINDOW \| WS_VISIBLE,|ウィンドウのスタイルを指定します|
|x|c_int|CW_USEDEFAULT|左上を原点とするウィンドウの最初の横方向の位置。CW_USEDEFAULTを設定するとdefaultの位置が設定される|
|y|c_int|CW_USEDEFAULT|左上を原点とするウィンドウの最初の縦方向の位置。CW_USEDEFAULTを設定するとdefaultの位置が設定される|
|nWidth|c_int|CW_USEDEFAULT|ウィンドウの幅を指定する。x,yと違いピクセル単位で指定します。CW_USEDEFAULTを設定するとdefaultの幅が設定される|
|nHeight|c_int|CW_USEDEFAULT|ウィンドウの高さを指定する。x,yと違いピクセル単位で指定します。CW_USEDEFAULTを設定するとdefaultの高さが設定される|
|hWndParent|HWND|null_mut()|親ウィンドウのハンドルを指定します。通常のトップレベルウィンドウを作成する場合、このパラメーターはnullになる|
|hMenu|HMENU|null_mut()| ウィンドウのメニューハンドル、または子ウィンドウ識別子を指定します。トップレベルウィンドウを作成する場合、通常このパラメーターはNULLになる|
|hInstance|HINSTANCE|GetModuleHandleW(null_mut())|ウィンドウに関連付けるモジュールのインスタンスへのハンドルを指定。
|lpParam|LPVOID|null_mut()|CREATESTRUCT構造体へのポインターを指定します。この構造体はウィンドウ作成時にウィンドウプロシージャへ送られます。追加データが必要ない場合nullになる|
|戻り値|HWND||ウィンドウのハンドル


<details>
<summary>WS_OVERLAPPEDWINDOW | WS_VISIBLEについて</summary>
WS_OVERLAPPEDWINDOW：<br>
これは WS_OVERLAPPED, WS_CAPTION, WS_SYSMENU, WS_THICKFRAME, WS_MINIMIZEBOX, WS_MAXIMIZEBOX の組み合わせを表します。<br>
これらは、ウィンドウにタイトルバー、システムメニュー、サイズ変更可能なフレーム、最小化ボタン、最大化ボタンを提供している<br>
<br>
WS_VISIBLE：<br>
ウィンドウを初期状態で表示します。<br>
このスタイルがない場合、ウィンドウは作成されるときに非表示状態となり、ShowWindow 関数を呼び出して明示的に表示する必要があります。<br>
<br>
ウィンドウのスタイルで使用する。<br>
これらは複数のウィンドウスタイルを組み合わせることができる。<br>
「|」は結合という意味になる<br>
なので今回はWS_OVERLAPPEDWINDOW + WS_VISIBLEのスタイル効果ということになる<br>
</details>


# メッセージループ
## 参考
[DirectXを始める前にメインループを作ろう-メッセージ対応](https://yttm-work.jp/directx/directx_0025.html#head_line_03)

## メッセージループとは
ユーザーからの入力とその他のイベントを処理し、ウィンドウに適切な反応を行わせるための処理。
WindowsのGUIプログラミングでは、メッセージループが中心的な役割を果たします。

## GetMessageW関数
GetMessageWはウィンドウメッセージキューからメッセージを取得します。<br>
これには、ユーザーの入力、システムイベントなどが含まれます。<br>
この関数はメッセージが取得できた場合は正の値を、WM_QUITメッセージを受け取った場合は0を、エラーが発生した場合は負の値を返します。<br>
したがって、このwhileループはメッセージが存在し、かつWM_QUITメッセージが受け取られていない限り継続します。<br>

## TranslateMessage関数
TranslateMessageはGetMessageWでこの関数は、キーボード入力メッセージ（主にキーの押下とリリース）を文字メッセージに変換します。<br>
これは、特定のキー押下が特定の文字を生成するために必要です（例えば、Shiftキーとaキーの同時押下による大文字のAなど）。<br>
引数にはGetMessageWで取得したユーザーの入力したデータとなっている<br>

## DispatchMessageW関数
この関数は、取得されたメッセージを対応するウィンドウプロシージャに送信します。<br>
ウィンドウプロシージャは、ウィンドウがメッセージにどのように反応するべきかを定義します。<br>
この関数によって、例えばユーザーのクリックやキー押下などに対応するアクションが実行されます。<br>
引数にはGetMessageWで取得したユーザーの入力したデータとなっている<br>