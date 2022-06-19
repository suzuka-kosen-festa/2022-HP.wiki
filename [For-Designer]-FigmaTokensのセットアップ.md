# FigmaTokensのセットアップ
とりあえずFigmaTokensというもののセットアップをしていきます。その前に、なぜやるか・何に使うのかがわからないとあれなので、デザイントークン周りから説明していきたいと思います。

## デザイントークンとは？
こちらの[デザイントークンって何？](https://note.com/seyanote/n/n7b327a9cfd72)という記事がとても参考になります。抜粋すると、デザイントークンとは **「色、スペーシング、タイポグラフィのスケールなど、デザインシステムを構成する不可分なピースのこと」** と記載されています。

## デザイントークンがあると何が嬉しい？
ズバリ言うと **「一貫性のあるUIを作る基礎」** になります。カラーやスペース等がきちんと定義されていることで、適当な値が使われることが防げたりします。

## なぜFigmaTokens？
FigmaTokensというプラグインを導入することで、Figma上でデザイントークンを管理することができます。またGitHubを活用することで、Figma上で管理しているデザイントークンをコード側へそのまま移すことができます。
これによって、Figma上でデザイントークンの追加や変更があったときでも、すぐにコード側に新しいトークンを渡すことができ、スムーズに開発を進めることができます。

## 実際にセットアップ
### Figma Tokens のインストール
https://www.figma.com/community/plugin/843461159747178978/Figma-Tokens

↑こちらのページの右上の **Install** ボタンを押すだけです

### Figma上で起動
Figma Tokens を起動したいページで 「 ctrl + / 」 をするとモーダルが出るので、そこで  「Figma Tokens」 と入力します。

![image](https://user-images.githubusercontent.com/60056125/174476850-85a9d858-83bb-4905-8c54-d216a89fe83c.png)

Enter で起動します。

![image](https://user-images.githubusercontent.com/60056125/174476887-e5c17582-f30e-4977-8be6-1ac4930414ff.png)

適当に説明は流し読みしてください。右下で画面サイズは変更できます。

以下のような画面になったら、上部の 「Setting」タブをクリックします。

![image](https://user-images.githubusercontent.com/60056125/174476926-47faa5a4-bacd-4e16-8358-0896fa9074c8.png)

Settingタブに移動したら、 Token Storage を GitHub に変更します。

![image](https://user-images.githubusercontent.com/60056125/174476981-dfca4bd8-ef9e-40c0-984f-99ffa88cfe31.png)

上のような画面になったら、 Add new credentials をクリックします。
以下のような画面になると思うので、それぞれの欄に入力していきます。

- Name: 2022-HP
- Personal Access Token: 後で記載
- Repository: suzuka-kosen-festa/2022-HP
- Default branch: figma
- File Path: data/tokens.json

![image](https://user-images.githubusercontent.com/60056125/174477090-e07859a1-ab42-4196-9f26-880d8270a446.png)

Personal Access Token はこのページから取得します。

https://github.com/settings/tokens

Generate new token をクリックして、以下のように設定してください。

- Note: 2022-HP
- Expiration: 90 days
- Select scopes: repo にチェック

![image](https://user-images.githubusercontent.com/60056125/174477267-078d6f48-7e27-4cc9-9e88-f40ae40885b7.png)

Generate token をクリックすると、トークンが生成されるので忘れずコピーしましょう！
コピーしたものを Figma Tokens の Personal access token の欄にペーストします。

この状態で Save を押します。

![image](https://user-images.githubusercontent.com/60056125/174477380-f3bc083f-f06a-4188-82a5-4c95f848e596.png)

(Repositoryの部分、正しくは suzuka-kosen-festa/2022-HP です)
