# DirectX12で必ず初期化する必要のある項目は主に以下の9点

1. ファクトリ
1. デバイス
1. コマンドキュー
1. スワップチェイン
1. コマンドアロケータ
1. コマンドリスト
1. レンダーターゲットビュー
1. フェンス




# ファクトリ
DXGIの各オブジェクトを生成するためのオブジェクト
[公式docs](https://learn.microsoft.com/ja-jp/windows/win32/api/dxgi1_3/nf-dxgi1_3-createdxgifactory2)
```
windows::Windows::Win32::Graphics::Dxgi
pub unsafe fn CreateDXGIFactory2<T>(flags: u32) -> ::windows_core::Result<T>
where
    T: ::windows_core::ComInterface,
```

|パラメータ|型|
|-|-|
|flags|u32|

|field|値|
|-|-|
|Ok|IDXGIFactory|
|Err|Error|

## パラメータ詳細
### flags
`DXGI_CREATE_FACTORY_DEBUG` 又は 0 が指定できる
`DXGI_CREATE_FACTORY_DEBUG`を指定するとデバッグ情報が有効になるので開発中は`DXGI_CREATE_FACTORY_DEBUG`を指定して
生成を行う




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


```::windows_core::Result<()>```
|Result|値|
|-|-|
|Ok|()|
|Err|Error|

## パラメータ詳細
### padapter: &IDXGIAdapter1
このパラメータは
デバイスを作成する際に使用するビデオアダプターへのポインタを設定

### minimumfeaturelevel: [D3D_FEATURE_LEVEL](ttps://learn.microsoft.com/ja-jp/windows/win32/api/d3dcommon/ne-d3dcommon-d3d_feature_level)
`D3D_FEATURE_LEVEL`は、デバイスがサポートするDirect3Dの機能のセット（バージョン）を指定するための指標です<br>
このバージョンはGPUによって定義されている<br>
[公式docs](https://learn.microsoft.com/ja-jp/windows/win32/direct3d11/overviews-direct3d-11-devices-downlevel-intro?redirectedfrom=MSDN#direct3d-12-feature-support-feature-levels-12_2-through-11_0)

### result__:*mut Option\<ID3D12Device>
このパラメータは生成したデバイスを受け取るのでポインタを設定する



# コマンドキュー
[【DirectX12】コマンドキューとスワップチェインの作#コマンドキュの作成](https://cocoa-programing.hatenablog.com/entry/2018/11/19/)
> コマンドキューとは、コマンドリストという[GPU](http://d.hatena.ne.jp/keyword/GPU)が実行するべき命令のリストを、指定した順序で　[GPU](http://d.hatena.ne.jp/keyword/GPU)に転送するための仕組みです。

コマンド関係のインターフェースと関連付けて説明をすると<br>
`CommandAllocator`でメモリが確保し、<br>
`CommandAllocator`で確保したメモリ上に`CommandList`でコマンドが記録され、<br>
記録されたコマンドリストが`CommandQueue`によってGPUに送信されます。<br>
この一連のフローを通じて、アプリケーションはGPUに対して描画などの指示を行うことができます。<br>

つまりこのオブジェクトは記録されたコマンドリストをGPUに送信するための`queue`という事になる
また描画コマンド実行の同期処理を行うためのメソッドの提供をしている

コマンドキューを生成するには
```ID3D12Device::CreateCommandQueue<T>(&self, pdesc: *const D3D12_COMMAND_QUEUE_DESC) -> ::windows_core::Result<T>```

|パラメータ|型|
|-|-|
|pdesc|*const [D3D12_COMMAND_QUEUE_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_COMMAND_QUEUE_DESC.html#)|

```::windows_core::Result<T> ```
|Result|値|
|-|-|
|Ok|[ID3D12CommandQueue](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12CommandQueue.html)|
|Err|Error|

## パラメータ詳細
### pdesc: *const [D3D12_COMMAND_QUEUE_DESC](ttps://learn.microsoft.com/ja-jp/windows/win32/api/d3d12/ns-d3d12-d3d12_command_queue_desc)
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
これをすることで常に完成されたフレームバッファを表示することができている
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

|パラメータ|型|
|-|-|
|pdevice|[&ID3D12CommandQueue](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12CommandQueue.html)|
|hwnd|HWND|
|pdesc|[DXGI_SWAP_CHAIN_DESC1](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.DXGI_SWAP_CHAIN_DESC1.html#)|
|pfullscreendesc|Option\<*const [DXGI_SWAP_CHAIN_FULLSCREEN_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.DXGI_SWAP_CHAIN_FULLSCREEN_DESC.html#)>|
|prestricttooutput|[IDXGIOutput](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.IDXGIOutput.html#)|

|Result|値|
|-|-|
|Ok|[IDXGISwapChain1](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.IDXGISwapChain1.html#)|
|Err|Error|


## パラメータ詳細

### pdevice: [&ID3D12CommandQueue](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12CommandQueue.html)|
使用するコマンドキューを指定


### hwnd: HWND
出力するwindowへのwindowハンドルを指定


### pdesc: [DXGI_SWAP_CHAIN_DESC1](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.DXGI_SWAP_CHAIN_DESC1.html#)
参考
[cocoa-programing](https://cocoa-programing.hatenablog.com/entry/2018/11/19/【DirectX12】コマンドキューとスワップチェインの作)

```
pub struct DXGI_SWAP_CHAIN_DESC1 {
    pub Width: u32,
    pub Height: u32,
    pub Format: DXGI_FORMAT,
    pub Stereo: BOOL,
    pub SampleDesc: DXGI_SAMPLE_DESC,
    pub BufferUsage: DXGI_USAGE,
    pub BufferCount: u32,
    pub Scaling: DXGI_SCALING,
    pub SwapEffect: DXGI_SWAP_EFFECT,
    pub AlphaMode: DXGI_ALPHA_MODE,
    pub Flags: u32,
}
```

|field|意味|
|-|-|
|Width|解像度の横幅|
|Height|解像度の縦幅|
|Format|フレームバッファの[pixelフォーマット](https://learn.microsoft.com/ja-jp/windows/win32/api/dxgiformat/ne-dxgiformat-dxgi_format) |
|Stereo|立体視を使用するか有無を指定|
|SampleDesc|サンプリングの品質`Quality`や回数を指定`Count`|
|BufferUsage|フレームバッファの使用方法を指定|
|BufferCount|バックバッファの数，ダブルバッファリングだと2，トリプルバッファリングだと3|
|Scaling|フレームバッファとウィンドウのサイズが異なる場合の表示方法を指定|
|SwapEffect|画面を切り替えた後、描画画面になったフレームバッファの扱い方を指定|
|AlphaMode|フレームバッファの内容をウィンドウに表示する際のアルファ値の扱い方を指定|
|Flags|DXGI_SWAP_CHAIN_FLAG列挙型の値の論理和を指定。|


### pfullscreendesc: Option\<*const [DXGI_SWAP_CHAIN_FULLSCREEN_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.DXGI_SWAP_CHAIN_FULLSCREEN_DESC.html#)>
[dxgi_swap_chain_fullscreen_desc](https://learn.microsoft.com/ja-jp/windows/win32/api/dxgi1_2/ns-dxgi1_2-dxgi_swap_chain_fullscreen_desc)
スワップチェーンの全画面表示モードを指定
```
pub struct DXGI_SWAP_CHAIN_FULLSCREEN_DESC {
    pub RefreshRate: DXGI_RATIONAL,
    pub ScanlineOrdering: DXGI_MODE_SCANLINE_ORDER,
    pub Scaling: DXGI_MODE_SCALING,
    pub Windowed: BOOL,
}
```

|field|意味|
|-|-|
|RefreshRate|リフレッシュレート(Hz単位)を指定.120Hzであれば`Denominator`に1,`Numerator`に120を設定する|
|ScanlineOrdering|走査線の指定.ラスターが表面上に画像を作成するために使用する方法を示すフラグ|
|Scaling|拡大縮小の設定．モニタの解像度に合わせるために、画像をどのように引き伸ばすかを示すフラグ。|
|Windowed|スワップチェーンがウィンドウモードであるかどうかを示すブール値。スワップ チェーンがウィンドウモードの場合はtrue。それ以外の場合はfalse|


### prestricttooutput: [IDXGIOutput](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Dxgi/struct.IDXGIOutput.html#)

```
pub struct IDXGIOutput(_);
```
アダプターの出力 (モニターなど) を表します




# コマンドアロケータ
コマンドリストが使用するメモリを割り当てるためのオブジェクト
生成関数
```
windows::Windows::Win32::Graphics::Direct3D12::ID3D12Device
pub unsafe fn CreateCommandAllocator<T>(&self, r#type: D3D12_COMMAND_LIST_TYPE) -> ::windows_core::Result<T>
where
    T: ::windows_core::ComInterface,
```
|パラメータ|型|
|-|-|
|type|D3D12_COMMAND_LIST_TYPE|

|result|値|
|-|-|
|Ok|ID3D12CommandAllocator|
|Err|Error|

## パラメータ詳細
### r#type: [D3D12_COMMAND_LIST_TYPE](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_COMMAND_LIST_TYPE.html#)
[command_list_type](https://learn.microsoft.com/en-us/windows/win32/api/d3d12/ne-d3d12-d3d12_command_list_type)
```
typedef enum D3D12_COMMAND_LIST_TYPE {
  D3D12_COMMAND_LIST_TYPE_DIRECT = 0,
  D3D12_COMMAND_LIST_TYPE_BUNDLE = 1,
  D3D12_COMMAND_LIST_TYPE_COMPUTE = 2,
  D3D12_COMMAND_LIST_TYPE_COPY = 3,
  D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE = 4,
  D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS = 5,
  D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE,
  D3D12_COMMAND_LIST_TYPE_NONE
} ;
```
適切なコマンドリストのタイプを選ぶことで、パフォーマンスを最適化し、GPUリソースを効果的に使用することができる。
VIDEO関連のコマンドはあまり理解できていないので簡単にしています
|Type|説明|
|-|-|
|D3D12_COMMAND_LIST_TYPE_DIRECT |3Dゲームのレンダリングや、頂点とピクセルシェーダーの実行などの作業を行いたい場合には、このタイプのコマンドリストを使用する|
|D3D12_COMMAND_LIST_TYPE_BUNDLE |複数の描画コマンドをまとめて再利用するために使用します。たとえば、ある3Dモデルを何度も描画する必要がある場合、その描画コマンドを一つのバンドルにまとめ、それを繰り返し呼び出すことが可能になる|
|D3D12_COMMAND_LIST_TYPE_COMPUTE |GPU上での並列計算作業に最適化されている，コンピュートシェーダーを使用して大量のデータを処理する場合には、このタイプのコマンドリストを使用する|
|D3D12_COMMAND_LIST_TYPE_COPY |バッファやテクスチャーなどのリソースコピーを行う為のコマンドリストであり、グラフィックボードによってはグラフィックコマンドと非同期実行可能です。|
|D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE |ビデオデコード操作を最適化するために使用します|
|D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS |ビデオポストプロセッシング操作に特化しています|
|D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE|ビデオエンコード操作を最適化します．|
|D3D12_COMMAND_LIST_TYPE_NONE|無効な値，|

Direct3D 12においてコマンドリストの種類を指定するための列挙体です。<br>
これにより、リソースの描画やコピーなどのタスクの種類に応じて、どの種類のコマンドリストを使用するかを指定できる。<br>

# コマンドリスト
コマンドリストは
コマンドアロケータが確保したメモリ内に記録された一連のグラフィックスコマンド<br>
GPUに対する描画命令、状態設定命令、リソース更新命令など、様々な種類のコマンドを含むことができる

```
windows::Windows::Win32::Graphics::Direct3D12::ID3D12Device
pub unsafe fn CreateCommandList<P0, P1, T>(&self, nodemask: u32, r#type: D3D12_COMMAND_LIST_TYPE, pcommandallocator: P0, pinitialstate: P1) -> ::windows_core::Result<T>
where
    P0: ::windows_core::IntoParam<ID3D12CommandAllocator>,
    P1: ::windows_core::IntoParam<ID3D12PipelineState>,
    T: ::windows_core::ComInterface,
```
|パラメータ|型|
|-|-|
|nodemask|u32|
|r#type|[D3D12_COMMAND_LIST_TYPE](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_COMMAND_LIST_TYPE.html#)|
|pcommandallocator|[ID3D12CommandAllocator](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12CommandAllocator.html#)|
|pinitialstate|ID3D12PipelineState|

|result|値|
|-|-|
|Ok|ID3D12GraphicsCommandList|
|Err|Error|

## パラメータ詳細
### nodemask: u32
複数のGPUノードが存在する場合に，ノードを識別するためのビットマスクを設定する
GPUが1つの場合は0を指定

### r#type:  [D3D12_COMMAND_LIST_TYPE](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_COMMAND_LIST_TYPE.html#)
コマンドリストのタイプを指定
適切なコマンドリストのタイプを選ぶことで、パフォーマンスを最適化し、GPUリソースを効果的に使用することができる。

VIDEO関連のコマンドはあまり理解できていないので簡単にしています
|Type|説明|
|-|-|
|D3D12_COMMAND_LIST_TYPE_DIRECT |3Dゲームのレンダリングや、頂点とピクセルシェーダーの実行などの作業を行いたい場合には、このタイプのコマンドリストを使用する|
|D3D12_COMMAND_LIST_TYPE_BUNDLE |複数の描画コマンドをまとめて再利用するために使用します。たとえば、ある3Dモデルを何度も描画する必要がある場合、その描画コマンドを一つのバンドルにまとめ、それを繰り返し呼び出すことが可能になる|
|D3D12_COMMAND_LIST_TYPE_COMPUTE |GPU上での並列計算作業に最適化されている，コンピュートシェーダーを使用して大量のデータを処理する場合には、このタイプのコマンドリストを使用する|
|D3D12_COMMAND_LIST_TYPE_COPY |バッファやテクスチャーなどのリソースコピーを行う為のコマンドリストであり、グラフィックボードによってはグラフィックコマンドと非同期実行可能です。|
|D3D12_COMMAND_LIST_TYPE_VIDEO_DECODE |ビデオデコード操作を最適化するために使用します|
|D3D12_COMMAND_LIST_TYPE_VIDEO_PROCESS |ビデオポストプロセッシング操作に特化しています|
|D3D12_COMMAND_LIST_TYPE_VIDEO_ENCODE|ビデオエンコード操作を最適化します．|
|D3D12_COMMAND_LIST_TYPE_NONE|無効な値，|

### pcommandallocator: [ID3D12CommandAllocator](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12CommandAllocator.html#)
コマンドリストが使用するコマンドリストアロケータを指定

### pinitialstate: [ID3D12PipelineState](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12PipelineState.html#)
シェーダーや「その他のグラフィックスパイプラインに関わる設定」をひとまとめにして効率化を図るために使用する
また，この引数はオプションでNoneを指定することができる

# レンダーターゲットビュー
レンダーターゲットを一言で表すと，描画操作の結果が出力・保存されるメモリ領域を指す
より具体的にすると
Direct3dの場合はレンダーターゲットが描画先になり，
レンダーターゲットの実態はバックバッファやテクスチャなどのリソース



レンダーターゲットの構成要素
1. リソース
1. ディスクリプタヒープ
1. 上記のリソースとディスクリプタヒープを紐づけたレンダーターゲットビュー
になる

## リソースについて
リソースとは
単にメモリ領域を持つオブジェクトが分かっているだけで，具体的にどこのGPUアドレスにあるのかはわからない
それを具体的にさせるのがリソースビューオブジェクトになる
今回は`SwapChain`で作成したバッファを使用する為,記述は省く
```
windows::Windows::Win32::Graphics::Dxgi::IDXGISwapChain4
pub unsafe fn GetBuffer<T>(&self, buffer: u32) -> ::windows_core::Result<T>
where
    T: ::windows_core::ComInterface,
```

## ディスクリプタヒープ
[【DirectX12】デスクリプタヒープの作成【初期化】#デスクリプタとは](https://cocoa-programing.hatenablog.com/entry/2018/11/21/【DirectX12】デスクリプタヒープの作成【初期化】#デスクリプタとは)
ディスクリプタヒープとはディスクリプタを保存するための配列である
ディスクリプタとは一言で表すとGPUに送ったデータをシェーダで使用するための使用書である
デスクリプタには、テクスチャの種類やフォーマット、ミップマップ数、GPUメモリ上のテクスチャへのポインタなどの、各種データが格納されています
それらのディスクリプタはディスクリプタヒープに格納される事で管理されます.

```
windows::Windows::Win32::Graphics::Direct3D12::ID3D12Device
pub unsafe fn CreateDescriptorHeap<T>(&self, pdescriptorheapdesc: *const D3D12_DESCRIPTOR_HEAP_DESC) -> ::windows_core::Result<T>
where
    T: ::windows_core::ComInterface,
```
|パラメータ|型|
|-|-|
|pdescriptorheapdesc|*const [D3D12_DESCRIPTOR_HEAP_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_DESCRIPTOR_HEAP_DESC.html#)|

|Result|値|
|-|-|
|Ok|[ID3D12DescriptorHeap](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12DescriptorHeap.html#)|
|Err|Error|

### パラメータ詳細
#### pdescriptorheapdesc|*const [D3D12_DESCRIPTOR_HEAP_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_DESCRIPTOR_HEAP_DESC.html#)
```
pub struct D3D12_DESCRIPTOR_HEAP_DESC {
    pub Type: D3D12_DESCRIPTOR_HEAP_TYPE,
    pub NumDescriptors: u32,
    pub Flags: D3D12_DESCRIPTOR_HEAP_FLAGS,
    pub NodeMask: u32,
}
```
|field|説明|
|-|-|
|Type|ディスクリプタヒープの種類を指定.今回はレンダーターゲットビューに使用するのでD3D12_DESCRIPTOR_HEAP_TYPE_RTVとする|
|NumDescriptors|ヒープ内のディスクリプタ数を指定．ダブルバッファリングの場合は2を指定|
|Flags|使用方法を指定．今回はレンダーターゲットビューなのでD3D12_DESCRIPTOR_HEAP_FLAG_NONE以外設定不可|
|NodeMask|複数のGPUが存在する場合にノードを指定するためにビットマスクを指定する|


## レンダーターゲットビュー

レンダーターゲットの場合リソースオブジェクトはレンダーターゲットビューになる
リソースをどのように扱うかをリソースビューオブジェクトの情報を持たせることでパイプラインでどのように扱うか
GPU上のアドレスはどこが対応するのかなどが解決するようになる
またレンダーターゲットビューはバックバッファやテクスチャといったリソースが2dか3d等の次元情報と
レンダーターゲットビューのpixel情報がどこに有るのかが分かれば生成できる

```
windows::Windows::Win32::Graphics::Direct3D12::ID3D12Device
pub unsafe fn CreateRenderTargetView<P0>(&self, presource: P0, pdesc: ::core::option::Option<*const D3D12_RENDER_TARGET_VIEW_DESC>, destdescriptor: D3D12_CPU_DESCRIPTOR_HANDLE)
where
    P0: ::windows_core::IntoParam<ID3D12Resource>,
```
|パラメータ|型|
|-|-|
|presource|[ID3D12Resource](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12Resource.html#)|
|pdesc|*const [D3D12_RENDER_TARGET_VIEW_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_RENDER_TARGET_VIEW_DESC.html#)|
|destdescriptor|[D3D12_CPU_DESCRIPTOR_HANDLE](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_CPU_DESCRIPTOR_HANDLE.html#)|

### パラメータ詳細
#### presource: [ID3D12Resource](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.ID3D12Resource.html#)
`CreateRenderTargetView`で生成したオブジェクトつまりレンダーターゲットビューになる
ダブルバッファリングの場合2つ作成する

#### pdesc: *const [D3D12_RENDER_TARGET_VIEW_DESC](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_RENDER_TARGET_VIEW_DESC.html#)
この構造体はレンダーターゲットビュー（RTV）を作成する際のリソースの解釈方法を指定するもの
```
pub struct D3D12_RENDER_TARGET_VIEW_DESC {
    pub Format: DXGI_FORMAT,
    pub ViewDimension: D3D12_RTV_DIMENSION,
    pub Anonymous: D3D12_RENDER_TARGET_VIEW_DESC_0,
}
```
|field|説明|
|-|-|
|Format|画面で見る時の[pixelフォーマット](https://learn.microsoft.com/ja-jp/windows/win32/api/dxgiformat/ne-dxgiformat-dxgi_format)を指定|
|ViewDimension|どのようにレンダーターゲットのリソースにアクセスするかの[次元](https://learn.microsoft.com/ja-jp/windows/win32/api/d3d12/ne-d3d12-d3d12_rtv_dimension)を指定する|
|Anonymous|情報がないので不明|




# フェンス作成
フェンスとはGPUとCPU間の同期を管理するオブジェクトである。
具体的には、フェンスオブジェクトは描画完了のような特定の状態を表現します。これはフェンスの値がインクリメントされることで示されます。
DirectX 12では、フェンスを利用してGPUが特定の描画タスクを完了したかどうかを確認します。そして、その結果に基づいてCPUは次の行動をとります。つまり、フェンスの値の変化により、CPUとGPUの間で同期がとられ、リソースの衝突を避けることが可能になる

```
windows::Windows::Win32::Graphics::Direct3D12::ID3D12Device
pub unsafe fn CreateFence<T>(&self, initialvalue: u64, flags: D3D12_FENCE_FLAGS) -> ::windows_core::Result<T>
where
    T: ::windows_core::ComInterface,
```

|パラメータ|型|
|-|-|
|initialvalue|u64|
|flags|[D3D12_FENCE_FLAGS](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_FENCE_FLAGS.html#)|

|field|値|
|Ok|ID3D12Fence|
|Err|Error|

## パラメータ詳細
### initialvalue: u64
フェンスの初期値に用いる値で0を指定する場合が多い

### flags: [D3D12_FENCE_FLAGS](https://microsoft.github.io/windows-docs-rs/doc/windows/Win32/Graphics/Direct3D12/struct.D3D12_FENCE_FLAGS.html#)

```
typedef enum D3D12_FENCE_FLAGS {
  D3D12_FENCE_FLAG_NONE = 0,
  D3D12_FENCE_FLAG_SHARED = 0x1,
  D3D12_FENCE_FLAG_SHARED_CROSS_ADAPTER = 0x2,
  D3D12_FENCE_FLAG_NON_MONITORED = 0x4
} ;
```

||説明|
|-|-|
|D3D12_FENCE_FLAG_NONE |オプションは何も指定しない|
|D3D12_FENCE_FLAG_SHARED |フェンスを共有する|
|D3D12_FENCE_FLAG_SHARED_CROSS_ADAPTER |別のGPUとフェンスを共有する|
|D3D12_FENCE_FLAG_NON_MONITORED |フェンスをGPUの監視対象外に指定する|
