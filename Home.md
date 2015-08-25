==============================================================================

# TexturePacker To SS v1.0.1
  
 TexturePacker Exporter Plugin for OPTPiX SpriteStudio 5

  Copyright(C) Web Technology Corp.

==============================================================================

------------------------------------------------------------------------------
# はじめに

本プラグインは、TexturePacker で作成したテクスチャアトラスをOPTPiX SpriteStudio 5 の
ssce 形式に変換するTexturePacker用のエクスポータです。

Texture Packerでアトラスを作成した際に使用した細切れの
イメージをSpriteStudioのセルとして使用できます。

このプラグインはTexture Packerにインストールしてご使用いただけます。

------------------------------------------------------------------------------
# 更新履歴

1.0.1 (2014/12/25)
- v1.0 のプロジェクト選択画面に表示される名前を SpriteStudio (No Pivot) に変更しました。

1.1 (2014/12/16)
- Pivot の出力に対応しました。
  ※TexturePacker 3.4.0 以降が必要です。
  ※SpriteStudio上で原点を指定している方はPublish時に原点情報が上書きされるため
    v1.0 を使用してください。

1.0 (2013/9/26)
- 初回リリース

------------------------------------------------------------------------------
# ダウンロード

- [v1.1](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.1.zip)
- [v1.0.1](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.0.1.zip)
- [v1.0](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.0.zip)

------------------------------------------------------------------------------
# <a name="installation">インストール手順

1. ダウンロードした.zipファイルを解凍しておきます。

1. Texture Packerを起動します。

1. Texture Packerのメニュー内の「Preferences」を選びます。  

  (Windows版ではFile、MacではTexturePackerメニュー内に入っています。）

1. エクスポータのフォルダを設定します。  

  [Settings]タブに移動します。
  
  [Custom data Exporters] の Exporter Directory テキストボックスを確認します。

  空の場合は、新規にフォルダを作成します。

  例えば、任意の場所に"TexturePackerPlugins"(例)という名前のフォルダを作成し、このフォルダを指定します。

  **※ここでTexturePacker のインストール先を指定してはいけません！**  
    例) Windows の場合 `C:\Program Files\CodeAndWeb\TexturePacker\bin\exporters`

1. エクスポータフォルダの中に先ほど解凍してできたSpriteStudioフォルダを移動します。

  例としてWindows版でダウンロード先にエクスポータフォルダを作成した場合、下記のようになります。
  
  `C:\Users\ユーザー名\Downloads\TexturePackerPlugins\SpriteStudio`
  
  このフォルダ内に下記２ファイルが存在することになります。
    - exporter.xml  
    - template.xml

1. Texture Packerを再起動します。

以上で Output - Data Formatへ「SpriteStudio」形式の名前が表示されます。

表示されない場合は、エクスポータフォルダが直接 SpriteStudio フォルダを指していないかご確認ください。
この場合は、１つ上のフォルダを指すよう変更してTexture Packer を再起動してください。

------------------------------------------------------------------------------
# <a name="usage">SpriteStudio へ取り込むための手順

1. まずパッキング対象となるイメージをTexturePackerへ登録し、各種設定を任意の値に
  変更します。

2. 一通りの設定が完了したら、Output ペインに移ります。

3. Data Format で SpriteStudio を選択します。

4. Data file name で出力するセルマップファイル(.ssce) の保存先とファイル名を指定
  します。

5. Texture file で出力する画像ファイルの保存先とファイル名を指定します。

  【ご注意！】
  セルマップ、出力画像ファイルの保存先フォルダは、利用するSpriteStudioプロジェ
  クトフォルダ以下を指定するようにして下さい。

6. Publish し、エラーが出ず完了したことを確認します。

7. SpriteStudio を起動し、追加先のプロジェクトを開いた状態にしておきます。

8. 出力された .ssce ファイルを SpriteStudio へドロップするか、「プロジェクト」メ
  ニューの「既存ファイルの追加」から .ssce ファイルを選択します。

------------------------------------------------------------------------------
# <a name="notice">ご注意

- TextuePacker から出力した .ssce ファイルを正しく読み込むためには
  SpriteStudio 5.1.0 以降のバージョンが必要です。

- <a name="how_to_keep_pivot">セルの原点を維持する方法

 ●<a name="keep_pivot_of_tp">TexturePacker で設定した原点を維持する場合
 
  本エクスポータのバージョンは v1.1 を使用して下さい。
  TexturePacker v3.5.3 以下ではセル単位で異なる原点を指定することができませんので
  ご注意ください。
  
 ●<a name="keep_pivot_of_ss">SpriteStudio で設定した原点を維持する場合
  
  本エクスポータのバージョンは v1.0 を使用してください。
  
  TexturePacker 自体には原点の情報が含まれないため、
  1. TexturePacker で Publish
  2. SpriteStudio で原点設定
  3. TexturePacker で再度 Publish
  
  すると、原点の設定が失われてしまいます。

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
  
  ※出力された .ssce ファイルのヘッダにある encoding="utf-8" を
    encoding="shift-jis" に書き換えた上で Windows 版 SpriteStudio に読み込んで
    上書き保存すると utf-8 に変換され、Mac 版SpriteStudioでも読み込めるようにな
    ります。
  
  ※Mac 版 TexturePacker で保存した場合、UTF-8 になるため、SpriteStudio に問題
    なく読み込めます。

- FixedSize, MaxSize を越えてエリア外となる画像ファイルがある状態で Publish さ
  れた ssce は SpriteStudio に読み込めません。

## <a name="notice_on_TP3_6"> TexturePacker 3.6.0 を使う場合の注意点

TexturePacker 3.6.0 では本エクスポータの v1.1 がバンドルされるようになりました。

既に v1.0 をお使いの場合、TexturePacker 起動時のプロジェクト選択画面に "SpriteStudio" が２つ並び、どちらがバンドルされたものか分からなくなってしまいます。

このため、判別が付くよう改修したv1.0.1を[こちら](https://github.com/SpriteStudio/TexturePackerToSS/archive/1.0.1.zip)からダウンロードし、[インストール手順](#installation)に従って上書きインストールしてください。

インストール後、TexturePacker を起動すると、プロジェクト選択画面に"SpriteStudio"と"SpriteStudio (No Pivot)"という２つの項目が表示されます。

1. TexturePacker 上で指定した Pivot を SpriteStudio 上でも有効にする場合は、"SpriteStudio"を選択して下さい。  
  **この場合 SpriteStudio 上で設定した原点の位置はリロードを行っても失われてしまいますのでご注意下さい。**。
2. SpriteStudio 上で設定した原点を維持したい場合は、"SpriteStudio (No Pivot)" を選択し、[こちら](#keep_pivot_of_ss)を参考にして運用してください。

![TexturePacker のプロジェクト選択画面](https://github.com/SpriteStudio/TexturePackerToSS/wiki/images/Open_project_TexturePacker_v3.6.png)

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/FlashToSS/issues?labels=question" target="_blank">投稿する前にこちらのFAQをご確認ください。</a>
- (重要)投稿した内容について  
投稿した内容は全て一版に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
各プレイヤー、各ツールにはそれぞれのIssueへ投稿してください。

- 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちら](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。

### <a name="report_issue_bug">不具合を報告する
1. <a href="https://github.com/SpriteStudio/FlashToSS/issues?labels=bug&state=open" target="_blank">こちら</a>で既に同じ内容の不具合が無いかご確認ください。  

1. 同じ内容の報告があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の報告がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入します。
  - 同じ欄に、ご利用の SS5Player のバージョンを記載
  - 同じ欄に、ご利用の Unity のバージョンを記載
 - [Submit new issue] を押して完了です。

1. 再現データの添付が必要な場合
 - メール添付にて送付してください。
 - 宛て先はウェブテクノロジの専用アドレス `github-spritestudio@webtech.co.jp` になります。
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[FlashToSS]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、添付ファイルを暗号化し、パスワードは別途お知らせください。**

### <a name="report_issue_question">質問を投稿する
1. <a href="https://github.com/SpriteStudio/FlashToSS/issues?labels=question" target="_blank">こちら</a>で既に同じ内容の質問が無いかご確認ください。  

1. 同じ内容の質問があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の質問がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

### <a name="report_issue_request">要望を投稿する
1. <a href="https://github.com/SpriteStudio/FlashToSS/issues?labels=request" target="_blank">こちら</a>で既に同じ内容の要望が無いかご確認ください。  

1. 同じ内容の要望があった場合
 - 何か追加情報がある場合はコメントに書いて下さい。

1. 同じ内容の要望がない場合
 - [New Issue]ボタンを押して新規作成します。
 - 概要を Title に記入し、
 - 詳細を Leave a comment に記入して、
 - [Submit new issue] を押して完了です。

==============================================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

==============================================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。