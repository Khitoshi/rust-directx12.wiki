# windows.rs
この，ファイルではwindowの作成&表示等の機能を提供しています

## 構造体

### `Window`
アプリケーションのメインウィンドウを表す構造体
|メンバ変数名|型|意味|
|-|-|-|
|hwnd|HWND|メッセージが送信されたウィンドウハンドル|

## メソッド

### `Window::create_window(app_name: &str, width: i32, height: i32) -> std::result::Result<Window, Dx12Error>`

|引数名|型|意味|
|-|-|-|
|app_name|&str|windowの名前|
|width|i32|windowの幅|
|height|i32|windowの高さ|

|state|戻り値|
|-|-|
|success|Ok(Window)|
|failed|Err(Dx12Error)|

主に[CreateWindowExW,ShowWindow](https://github.com/Khitoshi/rust-directx12/wiki/window.rsで使用されている関数の詳細)の処理をしています。<br>
これらが成功した場合は`Window`構造体のインスタンスを返します。何か問題が発生した場合は`Dx12Error`型のエラーを返します。<br>

<details>
<summary>WNDCLASSW</summary>
ウィンドウの見た目と動作を設定するウィンドウクラスを設定する構造体
<br><br>
[WNDCLASSW構造体](https://learn.microsoft.com/ja-jp/windows/win32/api/winuser/ns-winuser-wndclassw)

|変数名|今回の設定|内容
|---|---|---|
|cbSize|cbSize: std::mem::size_of::<WNDCLASSEXW>() as u32|WNDCLASSEXW構造体のサイズを指定するする|
|style| 0|ウィンドウクラスのスタイルの設定 0の場合は特に設定なし [その他の設定にはCS_HREDRAWやCS_VREDRAW等](https://learn.microsoft.com/ja-jp/windows/win32/winmsg/window-class-styles#constants)がある|
|lpfnWndProc| Some(window_procedure)|ウィンドウ プロシージャへのポインター|
|cbClsExtra| 0| ウィンドウクラスに関連付けられた追加メモリを確保するためのバイト数を指定します。0を設定すると追加メモリは確保されません。|
|cbWndExtra| 0|各ウィンドウに関連付けられた追加メモリを確保するためのバイト数を指定します。0を設定すると追加メモリは確保されません。|
|hInstance| unsafe { GetModuleHandleW(null_mut()) }|ウィンドウプロシージャが関連付けられているインスタンス（アプリケーション）へのハンドル。nullを渡すと現在のプロセスのインスタンスハンドルを取得を取得する|
|hIcon| null_mut()|クラス アイコンへのハンドル。nullを設定するとdefaultのアイコンが設定される|
|lpszClassName| window_class_name.as_ptr()|ウィンドウクラスの名前を指定します。|
<br>
その他のパラメータはdefaultで設定

ここで作成したウィンドウクラスはRegisterClassExWで登録
|パラメータ|今回の設定|型|
|-|-|-|
|param0|ウィンドウクラスのパラメータ|*const WNDCLASSEXW|

</details>


<details>
<summary>RECT-シザリング設定</summary>

RECT
|パラメータ|今回の設定|
|-|-|
|left|0|
|top|0|
|right|width(windowの幅)|
|bottom|height(windowの高さ)|

今回設定したシザリングの登録する関数
AdjustWindowRect
|パラメータ|今回の設定|意味|
|-|-|-|
|lprect|RECTで作成したシザリング|登録するシザリング|
|dwstyle|WS_OVERLAPPEDWINDOW|ウィンドウは重なり合ったウィンドウです。 WS_TILEDWINDOWと同じスタイル[スタイル](https://learn.microsoft.com/ja-jp/windows/win32/winmsg/window-styles) |
|bmenu|false|ウィンドウにメニューが存在するかを設定|

</details>

<details>
<summary>CreateWindowExW</summary>

CreateWindowExWとは、新しいウィンドウを作成し、そのハンドルを戻り値として返す関数。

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

</details>

### `Window::process_messages(&mut self, resource: &mut crate::renderer::MainRenderingResources) -> std::result::Result<(), Dx12Error>`

|引数|型|意味|
|-|-|-|
|resource|&mut crate::renderer::MainRenderingResources|directx12の描画処理を担っている|

|state|戻り値|
|-|-|
|success|Ok(())|
|failed|Err(Dx12Error)|

メッセージループを処理するメソッドです。描画リソースをパラメータとして受け取り、メッセージループを通じてアプリケーションの状態を更新します。<br>
処理が正常に行われた場合は`Ok(())`を返し、何か問題が発生した場合は`Dx12Error`型のエラーを返します。
この関数では主に以下の処理を行っている

<details>
<summary>GetMessageW</summary>
GetMessageWはウィンドウメッセージキューからメッセージを取得します。<br>
これには、ユーザーの入力、システムイベントなどが含まれます。<br>
この関数はメッセージが取得できた場合は正の値を、WM_QUITメッセージを受け取った場合は0を、エラーが発生した場合は負の値を返します。<br>
したがって、このwhileループはメッセージが存在し、かつWM_QUITメッセージが受け取られていない限り継続します。<br>
</details>

<details>
<summary>TranslateMessage関数</summary>
TranslateMessageはGetMessageWでこの関数は、キーボード入力メッセージ（主にキーの押下とリリース）を文字メッセージに変換します。<br>
これは、特定のキー押下が特定の文字を生成するために必要です（例えば、Shiftキーとaキーの同時押下による大文字のAなど）。<br>
引数にはGetMessageWで取得したユーザーの入力したデータとなっている<br>
</details>

<details>
<summary>DispatchMessageW関数</summary>
この関数は、取得されたメッセージを対応するウィンドウプロシージャに送信します。<br>
ウィンドウプロシージャは、ウィンドウがメッセージにどのように反応するべきかを定義します。<br>
この関数によって、例えばユーザーのクリックやキー押下などに対応するアクションが実行されます。<br>
引数にはGetMessageWで取得したユーザーの入力したデータとなっている<br>
</details>