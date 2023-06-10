# DirectX12で必ず初期化する必要のある項目は主に以下の9点

1. デバイス
1. コマンドキュー
1. スワップチェイン
1. コマンドアロケータ
1. コマンドリスト
1. レンダーターゲットビュー
1. フェンス




# デバイス
ID3D12DeviceはDirect3D12の中心的なオブジェクトで、グラフィックスハードウェアとの直接的インターフェースを提供します.<br>
またこのデバイスを使用してリソースやパイプラインオブジェクトなど生成する.
なので恐らくDirectX12を使用する際にはこのデバイスの生成から行う.

デバイスの生成する関数は<br>
```D3D12CreateDevice<P0, T>(padapter: P0, minimumfeaturelevel: super::Direct3D::D3D_FEATURE_LEVEL, result__: *mut ::core::option::Option<T>) -> ::windows_core::Result<()>```

|パラメータ名|型|
|-|-|
|padapter|[&IDXGIAdapter1](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.IDXGIAdapter1.html)|
|minimumfeaturelevel|[D3D_FEATURE_LEVEL](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D/struct.D3D_FEATURE_LEVEL.html)|
|result__|Option<[ID3D12Device](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12Device.html)>|

戻り値は
```::windows_core::Result<()>```

|Result|値|
|-|-|
|Ok|()|
|Err|Error|

## パラメータ詳細
### padapter: &IDXGIAdapter1
このパラメータは
デバイスを作成する際に使用するビデオアダプターへのポインタを設定

### minimumfeaturelevel:D3D_FEATURE_LEVEL
`D3D_FEATURE_LEVEL`は、デバイスがサポートするDirect3Dの機能のセット（バージョン）を指定するための指標です<br>
このバージョンはGPUによって定義されている<br>
[公式docs](https://learn.microsoft.com/ja-jp/windows/win32/direct3d11/overviews-direct3d-11-devices-downlevel-intro?redirectedfrom=MSDN#direct3d-12-feature-support-feature-levels-12_2-through-11_0)

### result__:*mut Option\<ID3D12Device>
このパラメータは生成したデバイスを受け取るのでポインタを設定する



# コマンドキュー
[【DirectX12】コマンドキューとスワップチェインの作#コマンドキュの作成](https://cocoa-programing.hatenablog.com/entry/2018/11/19/)
> コマンドキューとは、コマンドリストという[GPU](http://d.hatena.ne.jp/keyword/GPU)が実行するべき命令のリストを、指定した順序で　[GPU](http://d.hatena.ne.jp/keyword/GPU)に転送するための仕組みです。

コマンド関係のインターフェースと関連付けて説明をすると<br>
CommandAllocatorでメモリが確保し、<br>
CommandAllocatorで確保したメモリ上にCommandListでコマンドが記録され、<br>
記録されたコマンドリストがCommandQueueによってGPUに送信されます。<br>
この一連のフローを通じて、アプリケーションはGPUに対して描画などの指示を行うことができます。<br>

つまりこのオブジェクトは記録されたコマンドリストをGPUに送信するためのqueueという事になる
また描画コマンド実行の同期処理を行うためのメソッドの提供をしている

コマンドキューを生成するには
```ID3D12Device::CreateCommandQueue<T>(&self, pdesc: *const D3D12_COMMAND_QUEUE_DESC) -> ::windows_core::Result<T>```

|パラメータ|型|
|-|-|
|pdesc|*const [D3D12_COMMAND_QUEUE_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_COMMAND_QUEUE_DESC.html#)|

戻り値
```::windows_core::Result<T> ```
|Result|値|
|-|-|
|Ok|[ID3D12CommandQueue](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12CommandQueue.html)|
|Err|Error|

## パラメータ詳細
### pdesc: *const D3D12_COMMAND_QUEUE_DESC
コマンドキューの種類を設定するための構造体
[ns-d3d12-d3d12_command_queue_desc](https://learn.microsoft.com/ja-jp/windows/win32/api/d3d12/ns-d3d12-d3d12_command_queue_desc)

|Field|型|意味|
|-|-|-|
|Type|[D3D12_COMMAND_LIST_TYPE](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_COMMAND_LIST_TYPE.html)|コマンドリストのタイプ|
|Priority|i32|コマンドリストの優先度|
|Flags|[D3D12_COMMAND_QUEUE_FLAGS](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_COMMAND_QUEUE_FLAGS.html)|コマンドリストを生成する際の特性を設定するためのフラブ|
|NodeMask|u32|GPUが1つであれば0複数のGPUが存在する場合はGPUノードを識別するためのビットを指定する|




# スワップチェイン
[ダブルバッファリング](https://e-words.jp/w/ダブルバッファリング.html#:~:text=ダブルバッファリング%20【double%20buffering,描画処理を行なう手法。)
> ダブルバッファリングとは、画面や画像を連続的に書き換える際に、描画領域と同じサイズのバッファ領域をメモリ上に2つ用意して、交互に描画処理を行なう手法。
コンピュータの画面表示や動画・映像の表示では、フィルム映画やパラパラ漫画と同じ原理で1秒間に数十回の再描画を繰り返し、時系列の変化を表示内容に反映させている。
その際、すでに利用者に対して表示済みの画面や画像に対してそのまま再描画を行うと、表示内容が一旦消去されてしまったり、描画の途中過程が表示されてしまい、表示のチラつきや乱れの原因となる。

[フレームバッファ](ttps://e-words.jp/w/フレームバッファ.html)
> フレームバッファとは、コンピュータ内部で一画面分の表示内容を丸ごと記憶しておくことができるメモリ領域やメモリ装置のこと。
画面に何かを描画する際にはまずソフトウェアがフレームバッファの内容を書き換え、その内容を一定のタイミングでディスプレイなどの表示装置に転送することで画面上に更新が反映される。これにより、描画処理の過程やその途中の状態が利用者の目に触れることを防ぐことができる。

スワップチェインは最少で2つのフレームバッファを管理している<br>
1つ目がフロントバッファで主に，ユーザーのディスプレイに表示されているフレームを保持しています。<br>
2つ目が描画を準備しているフレームバッファで次のフレームでフロントバッファに「スワップ」されるもの<br>
これをすることで常に完成されたフレームバッファを表示することがでいる
またこれの応用としてトリプルバッファリングなどもある

スワップチェインを生成する関数は
```
windows::Windows::Win32::Graphics::Dxgi::IDXGIFactory4
pub unsafe fn CreateSwapChainForHwnd<P0, P1, P2>(&self, pdevice: P0, hwnd: P1, pdesc: *const DXGI_SWAP_CHAIN_DESC1, pfullscreendesc: ::core::option::Option<*const DXGI_SWAP_CHAIN_FULLSCREEN_DESC>, prestricttooutput: P2) -> ::windows_core::Result<IDXGISwapChain1>
where
    P0: ::windows_core::IntoParam<::windows_core::IUnknown>,
    P1: ::windows_core::IntoParam<super::super::Foundation::HWND>,
    P2: ::windows_core::IntoParam<IDXGIOutput>,
```

パラメータ
|パラメータ|型|
|-|-|
|pdevice|[&ID3D12CommandQueue](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12CommandQueue.html)|
|hwnd|HWND|
|pdesc|[DXGI_SWAP_CHAIN_DESC1](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.DXGI_SWAP_CHAIN_DESC1.html#)|
|pfullscreendesc|Option\<*const [DXGI_SWAP_CHAIN_FULLSCREEN_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.DXGI_SWAP_CHAIN_FULLSCREEN_DESC.html#)>|
|prestricttooutput|[IDXGIOutput](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.IDXGIOutput.html#)|

戻り値
|Result|値|
|-|-|
|Ok|[IDXGISwapChain1](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.IDXGISwapChain1.html#)|
|Err|Error|

#

#

#

#

#
