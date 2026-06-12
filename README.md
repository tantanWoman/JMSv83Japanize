# JMSv83Japanize
メイプルな物語のビックバン前を再現するプロジェクト物置き

> [!NOTE]
> 現状メモレベルなので、なにかあれば聞いて下さい。

## 構築

### サーバ側

HeavenMS系列のCosmicを利用。

1.  [Cosmic](https://github.com/P0nk/Cosmic)の`Getting started`セクションに従って構築 → 起動確認
2.  Cosmic/scripts/questのjsファイルのテキストを日本語化

### クライアント側

JMSとGMSをインストールし、GMS側のwzファイルを解凍、上書きする?

-   [JMSのクライアントセットアップファイル](https://archive.org/download/mp_setups/JMS/)のv184と[GMSのクライアントセットアップファイル](https://archive.org/download/mp_setups_2/GMS/)のv83を用意しインストール
-   GMS側に任意のローカルホストツール（本来企業のゲームサーバにつながってしまうところを上で構築した自身のサーバに接続させるツール; [kaentake](https://github.com/iw2d/kaentake)など）を導入
-   それぞれのインストールフォルダのString.wz、Quest.wzをxmlに変換
    -   メインとして[Harepacker](https://github.com/lastbattle/Harepacker-resurrected)を使うが、JMSに一部Exportできない内容があるため、[WzComparerR2](https://github.com/Kagamia/WzComparerR2)も利用
-   このレポジトリのxml置換ツールを利用してGMSのxmlの英文テキストをJMSのxmlの日本語テキストで置換し、Harepackerでwzファイルに埋め込み
-   日本語表示にクライアントが対応しておらず文字化けするので、クライアントの`canvas.dll`を任意のパイナリエディタ (おすすめは[Stirling](https://www.vector.co.jp/soft/win95/util/se079072.html)）で開き、`c6 46 17 01`で検索し、`c6 46 17 80`に変更
    -   メモ: [LOGFONTA 構造体](https://learn.microsoft.com/ja-jp/windows/win32/api/wingdi/ns-wingdi-logfonta)の17バイト目（lfCharSet）をShift-JIS (80) に変更
-   TBD
