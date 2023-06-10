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

#### 処理
主にCreateWindowExW,ShowWindowの処理をしています。<br>
これらが成功した場合は`Window`構造体のインスタンスを返します。何か問題が発生した場合は`Dx12Error`型のエラーを返します。<br>
<br>

### `Window::process_messages(&mut self, resource: &mut crate::renderer::MainRenderingResources) -> std::result::Result<(), Dx12Error>`

|引数|型|意味|
|-|-|
|resource|&mut crate::renderer::MainRenderingResources|directx12の描画処理を担っている|

|state|戻り値|
|-|-|
|success|Ok(())|
|failed|Err(Dx12Error)|

メッセージループを処理するメソッドです。描画リソースをパラメータとして受け取り、メッセージループを通じてアプリケーションの状態を更新します。<br>
処理が正常に行われた場合は`Ok(())`を返し、何か問題が発生した場合は`Dx12Error`型のエラーを返します。

## 関数

### `window_procedure(hwnd: HWND, msg: u32, wparam: WPARAM, lparam: LPARAM) -> LRESULT`
ウィンドウメッセージをアプリケーション内で振り分けるための通関手続きを行う関数
OSからアプリケーションに向けて送られてきたウィンドウハンドル、メッセージ、およびメッセージのパラメータを受け取り、<br>
それぞれのメッセージに対応する適切な処理するためのコールバック関数