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
|padapter|&IDXGIAdapter1|
|minimumfeaturelevel|D3D_FEATURE_LEVEL|
|result__|Option<ID3D12Device>|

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

コマンドキューを生成するには
ID3D12Device::CreateCommandQueue<T>(&self, pdesc: *const D3D12_COMMAND_QUEUE_DESC)

|パラメータ|型|
|pdesc|*const D3D12_COMMAND_QUEUE_DESC|


#

#

#

#

#

#
