デスクトップ版のずんだテラーの場合、同一PCにインストールしたVOICEVOXのアプリケーションとすぐに連携できます。

## VOICEVOXアプリのインストール

以下の公式サイトから「ダウンロード」ボタンからアプリケーションをインストールしてください。

[VOICEVOX | 無料のテキスト読み上げソフトウェア](https://voicevox.hiroshiba.jp/)

## VOICEVOXアプリとの連携

- VOICEVOXアプリを起動しておきます（内部でVOICEVOX Engineのサーバーが立ち上がります）。
- ずんだテラーの設定画面で「ローカルネットワークのVOICEVOX Engineを使う」にチェックを入れ、URLに`http://localhost:50021/`を入力します（デフォルト設定です）。

## (Option)別の端末のVOICEVOXに接続したい場合（モバイル端末からのアクセスなど）

VOICEVOXアプリを立ち上げておくのが面倒な場合や、[WEB版VOICEVOX API](https://github.com/mikito/zunda-teller/wiki/WEB%E7%89%88VOICEVOX-API%E3%81%A8%E3%81%AE%E9%80%A3%E6%90%BA%E6%96%B9%E6%B3%95)を利用せずにモバイル端末から利用したい場合は、
別途ローカルネットワーク内のPCにVOICEVOXのサーバーを立てて利用することもできます。

以下の記事を参考にしてください。

[Mac上にVOICEVOX Engineを立てて自宅ネットワークに音声合成サーバを用意する - Qiita](https://qiita.com/mikito/items/21aa74c3850a70c647f7)

この設定の場合、ずんだテラーの設定画面のURLにて立ち上げたサーバーアドレスを入力します。