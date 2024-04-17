# TexturePacker To SS
  
 TexturePacker Exporter Plugin for OPTPiX SpriteStudio

Copyright © CRI Middleware Co., Ltd.

------------------------------------------------------------------------------
# はじめに

本プラグインは、TexturePacker で作成したテクスチャアトラスをOPTPiX SpriteStudio の ssce 形式に変換するTexturePacker用のエクスポータです。  
TexturePacker でアトラスを作成した際に使用した細切れのイメージをSpriteStudioのセルとして使用できます。

------------------------------------------------------------------------------
# 更新履歴

[こちら](https://github.com/SpriteStudio/TexturePackerToSS/releases)をご覧ください。

------------------------------------------------------------------------------
# ダウンロード

### 最新版
- [v1.3](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.3.zip)

### 過去のバージョン
- [v1.2](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.2.zip)
- [v1.1](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.1.zip)
- [v1.0.1](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.0.1.zip)
- [v1.0](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.0.zip)

------------------------------------------------------------------------------
# <a name="installation">インストール手順

1. ダウンロードした.zipファイルを展開しておきます。
2. TexturePackerを起動します。
3. TexturePackerのメニュー内の「Preferences」を選びます。  
   (Windows版ではFile、macOS版ではTexturePackerメニュー内に入っています。）
4. エクスポータのフォルダを設定します。  
   - [Settings]タブに移動します。
   - [Custom data Exporters] の Exporter Directory テキストボックスを確認します。
   - 空の場合は、新規にフォルダを作成します。
   - 例えば、任意の場所に"TexturePackerPlugins"(例)という名前のフォルダを作成し、このフォルダを指定します。
   - **※ここでTexturePacker のインストール先を指定してはいけません！**  
     - 例) Windows の場合 `C:\Program Files\CodeAndWeb\TexturePacker\bin\exporters`
5. エクスポータフォルダの中に先ほど展開した作成されたSpriteStudioフォルダを移動します。
   - 例としてWindows版でダウンロード先にエクスポータフォルダを作成した場合、下記のようになります。
   - `C:\Users\ユーザー名\Downloads\TexturePackerPlugins\SpriteStudio`
   - このフォルダ内に下記ファイル群が存在することになります。
     - exporter.xml  
     - template.xml
     - grantlee/0.2/TransformCoords.qs
6. TexturePackerを再起動します。

以上で Settings の Data Format に「SpriteStudio」形式の名前が表示されます。

表示されない場合は、エクスポータフォルダが直接 SpriteStudio フォルダを指していないかご確認ください。  
この場合は、１つ上のフォルダを指すよう変更してTexturePacker を再起動してください。

------------------------------------------------------------------------------
# <a name="usage">SpriteStudio へ取り込むための手順

1. パッキングしたい画像ファイルを TexturePacker に追加します。
2. Settings パネルで各種設定を任意に変更します。
3. 一通りの設定が完了したら、Data ペインにある Data Format で SpriteStudio を選択します。※本リポジトリにあるバージョンをカスタムインストールした場合は、`SpriteStudio (External)` を選択します。
4. Data file name で出力するセルマップファイル(.ssce) の保存先とファイル名を指定します。
5. Texture file で出力する画像ファイルの保存先とファイル名を指定します。  
  【ご注意！】セルマップ、出力画像ファイルの保存先フォルダは、利用するSpriteStudioプロジェクトフォルダ以下を指定するようにして下さい。
6. Publish し、エラーが出ず完了したことを確認します。
7. SpriteStudio を起動し、追加先のプロジェクトを開いた状態にしておきます。
8. 出力された .ssce ファイルを SpriteStudio へドロップするか、「プロジェクト」メニューの「既存ファイルの追加」から .ssce ファイルを選択します。

------------------------------------------------------------------------------
# <a name="notice">ご注意

- 特別な事情が無い場合、v1.2 以降のバージョンをお使いください。  
- TexturePacker は v4.1.0 以降をご利用ください。
- TextuePacker から出力した .ssce ファイルを正しく読み込むためには SpriteStudio 5.1.0 以降のバージョンが必要です。
- Trim Mode に `Trim`, `Crop, flush postion`, `Crop, keep position` いずれを選んだ場合でも同じセルが作られ、 SpriteStudio および、SSPlayer の表示に違いはありません。

## <a name="how_to_keep_pivot">セルの原点を維持する方法

### <a name="keep_pivot_of_tp">TexturePacker で設定した原点を維持する場合

特別な事情が無い場合、v1.2 以降のバージョンをお使いください。  
以下、バージョン別に説明します。

1. v1.2以降：Settings の Data ペインにある `Write pivots` にチェックを入れておきます。
2. v1.1：常に原点が出力されます。
3. v1.0以下：原点は出力されません。

※ご注意
- TexturePacker v3.5.3 以下では画像単位で異なる原点を指定することができません。
  
### <a name="keep_pivot_of_ss">SpriteStudio で設定した原点を維持する場合

特別な事情が無い場合、v1.2 以降のバージョンをお使いください。  
以下、バージョン別に説明します。

1. v1.2以降：Settings の Data ペインにある `Write pivots` のチェックを外しておきます。
2. v1.1：常に原点が出力される仕様のため使用できません。
3. v1.0以下：原点は出力されないため、特に設定などは必要ありません。

#### TexturePacker ～ SpriteStudio の操作手順

1. TexturePacker で Publish
2. SpriteStudio で原点設定
3. TexturePacker で再度 Publish
  
という手順を行うと、SpriteStudio で設定した原点が失われてしまいます。

これを回避するには、SpriteStudio を起動したままの状態で、TexturePacker でPublish し、セルマップファイルを上書きするようにします。
次に SpriteStudio に切り替えて該当のセルマップファイルを選択し、右メニューから「リロード」を選択します。

- 一度 SpriteStudio に読み込んで、参照セルキーを追加した後に、該当するセルの元  
  画像のファイル名を変更し、再度 TexturePacker から Publish すると変更前の名前  
  を持つセルが見つからず、アニメーションが参照するセルが無効状態になります。  
  こうなった場合、該当のセルを指定し直す必要がありますのでご注意下さい。  
  パーツの画像ファイル名はなるべく事前に確定しておく事をお勧めします。  
- Windows 版 の TexturePacker で出力する場合、全角文字は使えません。  
  xml ファイルが shift-jis フォーマットになるため、Mac 版SpriteStudio と互換性
  が保てない事が理由です。  
  ※出力された .ssce ファイルのヘッダにある encoding="utf-8" をencoding="shift-jis" に  
    書き換えた上で Windows 版 SpriteStudio に読み込んで上書き保存すると utf-8 に変換され、  
    Mac 版SpriteStudioでも読み込めるようになります。  
  ※Mac 版 TexturePacker で保存した場合、UTF-8 になるため、SpriteStudio に問題なく読み込めます。
- FixedSize, MaxSize を越えてエリア外となる画像ファイルがある状態で Publish さ
  れた ssce は SpriteStudio に読み込めません。

## <a name="notice_on_TP3_6"> TexturePacker 3.6.0 以降を使う場合の注意点

### ※この項目は v1.1 以前をお使いの方を対象にしています。

TexturePacker 3.6.0 では本エクスポータの v1.1 がバンドルされるようになりました。

既に v1.0 をお使いの場合、TexturePacker 起動時のプロジェクト選択画面に "SpriteStudio" が２つ並び、どちらがバンドルされたものか分からなくなってしまいます。

このため、判別が付くよう改修したv1.0.1を[こちら](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.0.1.zip)からダウンロードし、[インストール手順](#installation)に従って上書きインストールしてください。

インストール後、TexturePacker を起動すると、プロジェクト選択画面に"SpriteStudio"と"SpriteStudio (No Pivot)"という２つの項目が表示されます。

1. TexturePacker 上で指定した Pivot を SpriteStudio 上でも有効にする場合は、"SpriteStudio"を選択して下さい。  
  **この場合 SpriteStudio 上で設定した原点の位置はリロードを行っても失われてしまいますのでご注意下さい。**。
2. SpriteStudio 上で設定した原点を維持したい場合は、"SpriteStudio (No Pivot)" を選択し、[こちら](#keep_pivot_of_ss)を参考にして運用してください。

![TexturePacker のプロジェクト選択画面](https://github.com/SpriteStudio/TexturePackerToSS/wiki/images/Open_project_TexturePacker_v3.6.png)

## <a name="inquiryy">お問い合わせ

### <a href="https://github.com/SpriteStudio/TexturePackerToSS/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/TexturePackerToSS/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/TexturePackerToSS/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/TexturePackerToSS/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/TexturePackerToSS/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
  - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[TexturePackerToSS]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
  - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
  - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

------------------------------------

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

------------------------------------

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。