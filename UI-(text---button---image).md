# UI (text / button / image) を使って出来ること
文字やボタン、画像を、ゲームシーンとは別に表示できる  
<br>
![スクリーンショット 2022-05-20 183937](https://user-images.githubusercontent.com/75156278/169507777-de5a8183-203a-4bc3-8e3f-5234b47fdb30.png)  
タイトルシーンに使われたり、ゲーム中のスコアやメニューボタンに使われる  
<br>
![101c585816efd5dfad324621e1516213_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169509550-d71c68f8-49d9-4482-ac5e-62a39ea3dfa5.gif)  
Gameシーン上には存在しないので、GameObjectなどとは干渉しない
# Text
文字を表示できる  
## 1. Text を作成
<img src="https://user-images.githubusercontent.com/75156278/169508217-860a82a1-77fc-43ae-8cde-ab78ee5c4cee.png" width="500" height="700">  

Hierarchyで右クリック -> UI -> Legacy -> Textを左クリック  
<br>
![スクリーンショット 2022-05-20 185025](https://user-images.githubusercontent.com/75156278/169508897-6ac7de22-d41f-467d-8ef7-651491a42a0e.png)  
Gameウィンドウの左下に小さく出ている  
## 2. Text を編集
![スクリーンショット 2022-05-20 185626](https://user-images.githubusercontent.com/75156278/169513519-3c20e58d-cd65-4b5f-a8b0-c211c06bc174.png)  
よく編集する箇所は赤枠のところです  
### Font Size
まずは、このままだと小さくて見えづらいので、Font Size の値を変更して大きさを変えましょう  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169510583-fd2bf6db-cb7a-4afd-b614-adc7dd589892.gif" width="700" height="300">  
おかしい... 一定の大きさを越えると消えてしまいますね  
これは、TextObject の Width と Height の大きさを FontSize が越えた時に、はみ出して表示させるか、改行させるかという設定が原因です  
現状は、縦にも横にもはみ出さずに改行しようとしているので、表示しきれずに消えている状態です  
次の設定を変更することで、消えなくなります  
### Horizontal Overflow & Vertical Overflow
![スクリーンショット 2022-05-20 185238](https://user-images.githubusercontent.com/75156278/169511330-2f4abfab-2d32-41f4-928a-fc8de5040ce6.png)  
Inspector / Text / Paragraph / Horizontal Overflow & Vertical Overflow を Wrap から Overflow に変更してください  
そして、Text の位置が見えづらいので、Inspector / Rect Transform を右クリックして、Reset をクリックしてください  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169511878-07d69f68-c046-48a3-80aa-27a5ac255570.gif" width="700" height="300">  
これでサイズを変えても消えなくなりました  
### Text
ここで表示させるテキスト内容を変更出来ます  
Text 内に書いてある New Text を消して、**こんにちは**と書いてみましょう  
Gameビューに表示されているテキストが変更されていれば大丈夫です  
### Font
ここでフォントを変更出来ます  
[http://www.fontna.com/blog/1706/](http://www.fontna.com/blog/1706/) からダウンロードして、フォントを変更してみましょう  
※フォントを変えるだけでも、ゲーム全体のクオリティが高くなるので、積極的に使っていきましょう  
フォントを選ぶ際には、利用規約に気を付けましょう  
商用OK、クレジット表記不要、この辺りのものなら使い勝手が良いでしょう  
<br>
![スクリーンショット 2022-05-20 185926](https://user-images.githubusercontent.com/75156278/169515403-60be0a94-0a53-4d7c-8429-b806f16d768b.png)  
下の旧バージョンをダウンロード  
<br>
zip を解凍して、C:\Users\...\Downloads\LightNovelPOP_FONT\LightNovelPOP_FONT\ラノベPOP.otf  を Unity にドラッグ＆ドロップ  
Font にアタッチして、テキストの見た目が変わっていれば大丈夫です  
### Font Style
・Normal -> そのまま  
・Bold -> 太くなる  
・Italic -> 斜めになる  
・Bold And Italic -> 太くなって斜めになる  
<br>
それぞれ試してみてください  
大体 Normal と Bold しか使わないです  
### Alignment
テキストの揃え方です  
<img src="https://user-images.githubusercontent.com/75156278/169516954-ef66e08b-82c8-4e78-9fe1-7691a6bc3ee9.gif" width="700" height="300">  
基本中央揃えで、スコアやタイムなどの端っこに表示させたいものは、端に寄せます  
### Color
テキストの色を変更できます  
<img src="https://user-images.githubusercontent.com/75156278/169517418-c6efe8f9-7306-46c0-9515-67b232e20b59.gif" width="700" height="400">  
## 3. プログラミングと組み合わせる
[UI-Scripts.unitypackage](https://github.com/RyutoShimada/lecture-meeting/raw/master/UnityPackages/UI-Scripts.unitypackage) をダウンロード&インポート  
<br>
空の GameObject を作成し、TestTextScript をアタッチ  
オブジェクトの名前は **TestText** に変更しておきましょう  
作成した Text (Legacy) を TestTextScript の Text にアサイン  
実行するとタイマーが表示されます  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169643734-b7d83ac4-4db1-4c78-a3e0-7e8262e6875a.gif" width="600" height="400">  
このように、スクリプトからテキストを変更することもできます  
## 4.ちょっとした注意
Text の大きさは、**Scale ではなく、Font Size** で変更してください  
<br>
![スクリーンショット 2022-05-23 111321](https://user-images.githubusercontent.com/75156278/169730945-5e6e2b25-7fa7-4b90-8790-b4c7df2fd825.png)  
このように Scale で大きさを変更すると、ぼやけてしまうので注意してください  

# Image
画像を表示できる  
## 1. Image を作成
![スクリーンショット 2022-05-21 174901](https://user-images.githubusercontent.com/75156278/169645405-490656be-8702-4a69-b9dc-7b5d3232d3cc.png)  
Hierarchyで右クリック -> UI -> Image を左クリック  
## 2. Source Image を変更
[Sprites.unitypackage](https://github.com/RyutoShimada/lecture-meeting/raw/master/UnityPackages/Sprites.unitypackage) をダウンロード&インポート  
※ペイントでテキトーに作ったものです  
<br>
![スクリーンショット 2022-05-21 175531](https://user-images.githubusercontent.com/75156278/169645571-afbac113-f124-49be-915a-1d7d4d3460c6.png)  
インポートした Sprite / Inspector / Texture Type を確認してください  
Sprite (2D and UI) になっていれば大丈夫です  
あとは、Source Image に **スマイル01** をアサインすれば、画像を変更できます  
## 3. Color を変更
Text と同様に色の変更が出来ます  
※色違いのイラストを作りたい場合は、オリジナルの色は白にしていないと、Color での調整が難しくなります  
<br>
![8f93e25c6e4dd4204b27b3557f317141_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169645969-24aafc39-5a7f-49f6-abb1-27f57ce0c5bb.gif)  
## 4. プログラミングと組み合わせる
空の GameObject を作成し、TestImageScript をアタッチ  
オブジェクトの名前は **TestImage** に変更しておきましょう  
作成した Image を TestImageScript の Imgae Object にアサイン  
インポートしてきたスマイル01とスマイル02を Source1 と Source2 にアサイン  
Interval を 0.1 に設定  
<br>
![スクリーンショット 2022-05-21 182936](https://user-images.githubusercontent.com/75156278/169646350-2ba7dca6-31c0-4a0b-93b8-a8ae90a68ab7.png)  
こんな感じに設定できていれば大丈夫です  
実行すると画像が切り替わります  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169646475-e2f4422c-8a38-4a91-a319-30c52d4a030d.gif" width="600" height="400">  
このように、スクリプトから画像を変更することもできます  

# Button
Button は、先程やった Text + Image + Button という構成でできています  
ボタンを使うことで様々なアクションが出来ます  
## 1. Button を作成
![スクリーンショット 2022-05-21 190420](https://user-images.githubusercontent.com/75156278/169646624-ddc4c48a-5d55-46b0-8870-46c9a578c9df.png)  
Hierarchyで右クリック -> UI -> Legacy -> Button を左クリック  
<br>
位置や大きさを良い感じに整えてください  
Hierarchy の Button の 子供に Text があるので、先程と同じように良い感じに整えてください  
## 2. On Click()
![スクリーンショット 2022-05-23 112843](https://user-images.githubusercontent.com/75156278/169732670-26c1c9f0-9ba0-493a-8d04-44ff5b302cb8.png)  
＋ボタンを押してください  
<br>
![スクリーンショット 2022-05-23 113303](https://user-images.githubusercontent.com/75156278/169732715-6b2ef106-41a4-41e2-b257-3b4bdd855414.png)  

None (Object) には、オブジェクトをアサインすることが出来ます  
そして、そのオブジェクトにアタッチされているコンポーネントの機能(関数)を、ボタンが押された時に呼び出すことが出来ます  
<br>
Text と Image でプログラミングを使って行った動作を Button でやってみましょう  
### On Click() で Text を変更する
作った Textオブジェクトをアサインしてみましょう  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169733098-2f65d9ab-050f-4439-9d2f-be3c241d6946.gif" width="500" height="600">  
No Function -> Text -> string text を左クリック  
すると、入力できるところが出てきます  
そこに**ボタン**と入力してみましょう  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169733946-66a82fb1-512d-42c1-83f5-be01ad261f38.gif" width="600" height="400">  
ボタンを押したタイミングで、文字が変わりましたね  
### On Click() で Image を変更する
作った Imageオブジェクトをアサインしてみましょう
<br>
<img src="https://user-images.githubusercontent.com/75156278/169736070-8689b1d7-b832-4047-ae99-d4ba45a3f612.gif" width="500" height="600">  
No Function -> Imgae -> Sprite sprite を左クリック  
すると、Sprite をアサインできるところが出てきます  
そこに**スマイル2**をアサインしてみましょう  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169736334-19ab6fb7-7a00-4de8-b704-6f2369012269.gif" width="600" height="400">  
ボタンを押したタイミングで、画像が変わりましたね  
<br>
このように、プログラミングを書かなくても、ボタンを押すことで機能(関数)を呼び出すことが出来ます  
## 3. プログラミングと組み合わせる
先程は Unity既存のオブジェクトの機能を呼び出していましたが、基本的には自分で作ったオブジェクトの機能(関数)を呼び出すことがほとんどです  
<br>
まずは、Button をデュプリケート(Ctrl + D) し、名前を **TextButton** と **ImageButton** に変更しておきましょう  
それぞれの Button の Text / Text を **Text** と **Image** に変更しておきましょう  
![スクリーンショット 2022-05-23 130031](https://user-images.githubusercontent.com/75156278/169740982-74d20599-face-4fe3-98cc-327b28d041ba.png)  
こんな感じになっていれば大丈夫です  
<br>
それぞれの Button の On Click に TestTextObject と TestImageObject をアサインしましょう  
<br>
![c789fcfb9686563567e32dc06c6250ef_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169740471-03df4d0e-67e6-4b4f-914a-e556b2438497.gif)  
No Function -> TestText -> ControlTime を左クリック  
これは、TestTextObject の TestTextScript の ControlTime を実行するということです (TestText.TestText.ControlTime())  
![56912ef303cad748297746da6f52b680_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169741202-165f3375-525a-4fbf-9f0c-a010d65225a7.gif)  
TestText**Object** から TestText**Script** に変わっています  
<br>
実行してみましょう  
![c410eaec34f24e15f7bf43328396e833_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169742238-57319868-8564-4950-a6e7-8d3e060676f5.gif)  
これで、自分で作成したスクリプトから関数を呼び出すことが出来ました！  

# 注意
## Layer
UIを表示する順番です  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169773334-6061a758-8146-4408-b971-fee0ea77701d.gif" width="500" height="400">  
Hierarchy / Canvas の中で、上に行くほど奥に表示され、下に行くほど手前に表示されます  

## Canvas Scaler - UI Scale Mode -
画面比率が変わっても、UI の大きさが変わらないように、設定した画面比率を基に UI の大きさを決めるよう設定します  
何も設定せずに、画面比率が変わると...  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169776043-bb907f06-0ce9-4075-a19a-c11f700c7a0f.gif" width="600" height="400">  
このように、UI の大きさが変わってしまいます  
皆さんのモニターと同じサイズでゲームをしてもらう場合は大丈夫ですが、大きいモニターや小さいモニターでプレイした場合、UI のサイズが異なってしまいます  
<br>
![スクリーンショット 2022-05-23 165204](https://user-images.githubusercontent.com/75156278/169774782-a5bfd426-b80f-4749-8686-f60dd7cd9edf.png)  
Canvas / Canvas Scaler に注目してください  
<br>
![スクリーンショット 2022-05-23 165414](https://user-images.githubusercontent.com/75156278/169774918-4d965574-e73f-4011-8679-841e9e291cc2.png)  
Constant Pixel Size から Scale With Screen Size に変更し、x を**1920**、y を**1080**に設定します  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169775960-a46cff7a-0c36-4930-95ca-3220a7a5f499.gif" width="600" height="400">  
これで、画面比率が変わって、UI の大きさが 1920 × 1080 に固定されました  

## Anchor
これを設定することで、UI の位置が画面比率に合わせて固定されるようになります  
たとえば、「こんにちは」というテキストを左上の角に固定したいとき、Anchor を設定していないと...  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169777593-9284fe72-78e7-4443-886b-37d834ea4ea1.gif" width="600" height="400">  
このように、画面比率によって全然位置が変わってしまいます  
こうならないように、Anchor を設定していきます  
<br>
![3dd2ad51629c2dd0aa8dbc3f4c6fff69_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169778296-914da305-18c0-49d8-ad8f-ab34425c38f0.gif)  
Text / Inspector / Rect Transform の赤を左クリックし、左上に設定してください  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169778662-44e45acc-04d5-4fbf-ad34-098f7817b771.gif" width="500" height="400">  
これで、「こんにちは」というテキストを左上の角に固定できるようになりました  

## UI の背景
背景を UI としておく時に、ちょっとしたコツがあります  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169779451-3dba1106-6c76-41fe-87c9-016d39e5dcbe.png" width="900" height="400">  
このように、背景の大きさを画面比率に合わせて作るのも良いですが、ちょっと問題があります  
<br>
それは、開発最中に画面比率を変更することになった場合です  
フルHD(1920 x 1080) でやる予定が、4K(3840 x 2160)に変更された場合  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169780769-b8a01086-3c7b-43c5-b786-99c48609341a.png" width="900" height="500">  
このままだと、Canvas Scale と 背景の大きさを変更しなくてはなりません  
そこで、Anchor を使います  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169780897-e9f9aeee-60cf-4add-943d-b0b774665d1d.gif" width="800" height="400">  
これで、Canvas の大きさに合わせて、変更されるようになりました  
こうすることで、背景の大きさを変更する必要がなくなりました！