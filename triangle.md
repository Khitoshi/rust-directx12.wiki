
# Window.h
構造体Window
||戻り値|内容|
|---|---|---|
|::new|Result<Self, &'static str>|windowの Create関数|
|process_messages|Result<bool, &'static str>|メッセージループ処理|