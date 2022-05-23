# Animation / Animator を使ってできること
### こんなことが出来るよ
<img src="https://user-images.githubusercontent.com/75156278/168296579-54496cac-b1be-4fd7-8c26-be565dd57453.gif" width="400" height="250">　
<img src="https://user-images.githubusercontent.com/75156278/168297547-85f6c26d-fafc-43c0-8488-e57c32d6d6fb.gif" width="400" height="250">
<br>
### これらを組み合わせると...
<img src="https://user-images.githubusercontent.com/75156278/168297566-0d0e2bd6-5fb3-4cf6-a765-2bae9eb987c0.gif" width="400" height="250">　
<img src="https://user-images.githubusercontent.com/75156278/168297595-39fc0a93-7468-425b-ad7a-0af68a0d1b61.gif" width="400" height="250">  
スライムっぽい動きをさせたり、
ダメージを受けたような動きをさせたりできる  
<br>
**これらはプログラミングを一切書かないで出来る！**  
※プログラミングと組み合わせると、さらに幅広いことが出来る  
<br>
# 準備
## 1. AnimatorController
<img src="https://user-images.githubusercontent.com/75156278/168580169-f447be7d-67ec-4b2c-84a0-8827640c6201.png" width="600">

Project ウィンドウ内で、右クリック -> Create -> Animator Controller  
<br>  
<img src="https://user-images.githubusercontent.com/75156278/168579788-8b30822d-e42b-4496-a0aa-66d2de639f14.gif" width="600">  
作成した AnimatorController をダブルクリックすると、Animator ウィンドウが開くので、<br>見やすい位置にドラッグ＆ドロップする  
<br>  
<img src="https://user-images.githubusercontent.com/75156278/168581001-0025670b-1fc3-4db3-b60b-cd9be3dde9fd.png" width="600">  
Animator ウィンドウ内で右クリック -> Create State -> Empty  
<br>  
<img src="https://user-images.githubusercontent.com/75156278/168583309-1e57ce86-bd49-4c3d-b0a6-4ee4158d19ca.png" width="600">  
上記の画像のように、オレンジ色のものが表示されているのを確認する  
これで AnimatorController の準備完了  
<br>
## 2. Animation
<img src="https://user-images.githubusercontent.com/75156278/168590659-930f3f60-dd0d-4511-994a-3f273cec7225.png" width="600">

Project ウィンドウ内で、右クッリク -> Create -> Animation  
名前をテキトーにつける  
<br>
ダブルクリックすると、Animationウィンドウが出てくるので、先ほどと同じようにドラッグ＆ドロップ  
これで Animation の準備完了  
<br>
## 3. Animatorコンポーネント
<img src="https://user-images.githubusercontent.com/75156278/168591222-c187f5f1-867b-487a-93eb-17b8ec40ba2d.png" width="400">

テキトーな GameObject (EmptyはNG) に **Animator** コンポーネントをアタッチ  
Animatorコンポーネントの **Controller** に先ほど作った AnimatorController をアサイン  
これで準備完了  
<br>
# 基本操作  
## 1. アニメーションを作る前に...
<img src="https://user-images.githubusercontent.com/75156278/168420306-07f711b4-7987-4273-9f11-ec3713ff8395.png" width="700">

Animatorウィンドウ -> NewStateを選択 -> Motion に先ほど作成した Animation をアサイン  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168592804-5fa8b499-c53b-4766-b53c-c1c523be4b35.png" width="700">  
ついでに、 Animation State の名前を変更しておきましょう ( 今回は TestState にします )  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168593387-5eecfcb2-9df3-498b-9387-186cd9fb555a.png" width="800">  
次に、Animator コンポーネントをアタッチした **GameObject を選択した状態**で、Animationウィンドウを開く  
<br>
## 2. アニメーションの作成
<img src="https://user-images.githubusercontent.com/75156278/168421459-bcdc7dcb-c2b9-4f0e-b71c-2d02eb9c5490.png" width="1200" height="300">

録画マークを左クリックして、赤く変化するのを確認してください  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168594759-9b3af727-9619-4ab3-9351-1587bc11d0c1.png" width="400">  
Inspector / Transform / Position -> 右クリック -> Add Key を選択  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168595159-9fd57e44-de42-4ed7-86dd-b30fae7c076f.png" width="500">  
Animation ウィンドウに Position の項目が追加されたことを確認してください  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168595599-5c26217c-82c0-4d26-8058-4d35761fde9f.png" width="500">  
白いスクロールバーを移動させて、次の Position を設定していきます  
<br>
**移動方法は3つ**あります  
<br>
　<img src="https://user-images.githubusercontent.com/75156278/168527403-b47a91a8-1935-418d-8d8e-d0a661fea7fb.gif" width="450" height="250">
1. 左上の小さい四角の中の数値を変更する
<br>
　<img src="https://user-images.githubusercontent.com/75156278/168527380-32869a15-292f-4a4a-b3c0-30e2ae05982e.gif" width="450" height="250">  

2. 時間が表示されている範囲を左クリックして変更する  
<br>
　<img src="https://user-images.githubusercontent.com/75156278/168421740-d1c29bdd-1255-40f6-b73c-fe9c935d92af.gif" width="450" height="250">  

3. スクロールバーを長押ししながら移動させる <- よく使ってる  

状況に応じてやり方を変えてみてください  

### アニメーションさせていく  

![スクリーンショット (46)](https://user-images.githubusercontent.com/75156278/168529783-1f3bfcaa-ed08-4a47-9afb-02fa2286eb00.png)  

時間を**0:30**に設定し、**Position** の **x** を**5**に変更します  

<img src="https://user-images.githubusercontent.com/75156278/168530002-ea477e4f-4735-4d49-9525-e2f999d81d1c.gif" width="700" height="400">  

Animationウィンドウの再生ボタンを左クリックして、上記のような動きになっているのを確認してください  
現在のアニメーションは、「0:30 までに Position (5, 0, 0) に移動する」というアニメーションになっています  
移動速度が速いと感じたら...  

<img src="https://user-images.githubusercontent.com/75156278/168531111-36cdba56-737c-4cc9-976c-79ea972e7a8d.gif" width="700" height="300">  

次のアニメーションの指定時間を遅くしましょう  
再生してみて良い感じになったら録画ボタンを左クリックして、アニメーションを保存します  

![スクリーンショット 2022-05-16 152600](https://user-images.githubusercontent.com/75156278/168533401-66cdab2b-8cd7-4a84-b89a-948a71a0a3f1.png)  

赤い四角の部分が青色になっているのを確認してください  

### 実行して、アニメーションを再生しよう  
<img src="https://user-images.githubusercontent.com/75156278/168533570-c8d20972-f8ab-4e3c-959b-6b39fdd563fc.gif" width="700" height="400">

上記のように動いていれば、アニメーションを作ることに成功しました！  
実行中に Animatorウィンドウを開いて、TestState の中に青色のバーが動いているのも確認してください  

### 往復するアニメーションを作る  

下記のようにアニメーションを作成してください  

・0:00 / x /  0  
・1:00 / x /  5  
・2:00 / x /  0  
・3:00 / x / -5  
・4:00 / x /  0  

![スクリーンショット 2022-05-16 154511](https://user-images.githubusercontent.com/75156278/168535236-512a92d2-157a-4e88-b226-3f655fd29354.png)  

上記の画像のように出来ていれば大丈夫です  

### 保存して再生すると...  

<img src="https://user-images.githubusercontent.com/75156278/168535468-7b94ea5f-35f1-499c-98bd-1ae5305101fb.gif" width="700" height="400">

どこかぎこちない気がしますね  
中央に近づくときに若干減速しています  
もっとスムーズに一定の速さで往復してほしいので、細かい修正をしていきます  

![スクリーンショット 2022-05-16 160510](https://user-images.githubusercontent.com/75156278/168537502-400aeee0-85b0-445a-aa48-172e528d0e4e.png)  

Animationウィンドウの **Curves** を左クリックすると、曲線が描かれた画面に切り替わります  

![スクリーンショット 2022-05-16 161232](https://user-images.githubusercontent.com/75156278/168538501-55f0d91a-95b6-40c9-aa7b-74dc2ff80dd9.png)  

このままだと編集しにくいので、Position の左にある▶を左クリックし、Psition.x を左クリックすると、赤い曲線のみ表示されます  

![スクリーンショット 2022-05-16 162121](https://user-images.githubusercontent.com/75156278/168540980-8d2287c7-5555-41d9-931c-2aabc3bf965d.png)  

曲線の各所に点があるのを確認してください  
この点が、先ほど設定した数値です  

<img src="https://user-images.githubusercontent.com/75156278/168541534-1b12a1b8-a6f7-4eba-88be-0cf98666f518.gif" width="700" height="300">  

好きなところで、ダブルクリックすると増やせます  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168541633-8910d709-b337-4d7e-b073-aa37671baaf8.gif" width="700" height="300">  

点を右クリック -> Delete Key で削除することもできます  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168541346-0353dafe-888a-48c5-b6a0-37123a586eea.gif" width="700" height="300">  

上記の動画のように、点をいじることで、直感的な設定が出来ます  
しかし、この操作で細かい設定をするのは難しいので、今回は使いません  
<br>
![スクリーンショット 2022-05-16 165202](https://user-images.githubusercontent.com/75156278/168545064-dd12c741-1a6a-45b2-8fb5-34df39120839.png)  

0:00 の点を右クリック -> Right Tangent -> Linear で曲線を直線にします  

![スクリーンショット 2022-05-16 165232](https://user-images.githubusercontent.com/75156278/168545937-028c3a7f-e932-4af9-a25d-670bdd91d803.png)  

1:00 の点を右クリック -> Left Tangent -> Linear で曲線を直線にします  

![a15e127990fb75dfeefe18a552a4d1ae](https://user-images.githubusercontent.com/75156278/168546123-709d0c14-8d23-4b94-b999-db0446d0fafd.png)  

上記の画像のように直線になっているのを確認してください  
残りの点も同じように直線にします  

![スクリーンショット 2022-05-16 170202](https://user-images.githubusercontent.com/75156278/168546697-163e5ff5-b3ab-4737-97b8-f430f86bb763.png)  

上記の画像のように、全て直線になっていれば大丈夫です  
アニメーションを再生してみましょう  

<img src="https://user-images.githubusercontent.com/75156278/168546881-7224bf78-509f-4260-89d0-bfd5d29dd97c.gif" width="700" height="400">  

良い感じです！しかし、このまま実行すると1往復しただけで、アニメーションが止まってしまいます  
ずっとアニメーションしてほしい時は、ループさせる必要があります  

<img src="https://user-images.githubusercontent.com/75156278/168574633-5cea1dc5-9648-401b-8366-663290a7d266.gif" width="700" height="400">  

上記の動画のように操作することで、使用しているアニメーションの場所を見つけることが出来ます  

![168574995-9a1b3eb6-06a9-43ba-a9f1-4c01000c8cb1](https://user-images.githubusercontent.com/75156278/168601780-4ae39b26-ff51-4754-b9cf-f89653c2498d.png)  

Inspector / Loop Time にチェックを入れます  

<img src="https://user-images.githubusercontent.com/75156278/168575192-4eb37553-7b06-4cd6-a17a-2ae1f7fc053d.gif" width="700" height="400">  

実行して、Animatorウィンドウの TestState の青色のバーが繰り返して動いていれば**完成**です  

## 3. 複数のアニメーションを操作する
[AnimationState.unitypackage](https://github.com/RyutoShimada/lecture-meeting/raw/master/UnityPackages/AnimationState.unitypackage) をダウンロードしてインポート  
TestScene を開いてください  
### Transition の作成
AnimationState を4つ作成  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168994039-d84f996c-04a8-4f9f-a84c-70cb5bcf22dd.gif" width="500" height="300">  
ちなみに、**Ctrl + D** で複製（デュプリケート）できる  
<br>
新規作成した State にアニメーションをアサインしていく  
<br>
![スクリーンショット 2022-05-18 162542](https://user-images.githubusercontent.com/75156278/168981830-c2a6f7f4-098b-4baa-95a2-31594f9ccfed.png)  
Animationsフォルダから MoveRight 以外の Animation をそれぞれアサインし、State にアサインした Animation の名前を付ける   
<br>
<img src="https://user-images.githubusercontent.com/75156278/168982496-e5826e59-b348-4bb5-bbeb-7fd3b09e7c6e.gif" width="550" height="350">  
右クリック -> Make Transition -> 次の State を左クリックで Transition を作成  
最後は Rotate -> MoveRight  
<br>
![スクリーンショット 2022-05-18 163126](https://user-images.githubusercontent.com/75156278/168982829-bd80b1a1-1581-4e74-bcd9-1c92a09a3f20.png)  
こんな感じになってれば大丈夫です  
<br>
### アニメーションを再生していく
想定だと...  
1. 右へ移動
2. 赤色
3. 円形
4. 左へ移動
5. 回転  

これが繰り返されるはず  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168987029-5fa2dc18-d768-4ace-9f4d-be9731782c85.gif" width="600" height="350">  

こうなるはずだけど...  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168987324-ae041d28-eaf7-4798-b880-acfc4916ae3c.gif" width="600" height="350">  
このように変な動きになっていると思います  
<br>
勝手に中央に移動しているのはおかしいですね  
これには2つの原因があります  
### ・Root Motion
Position をアニメーションさせる時は、Root Motion に気を付ける必要があります  
ChangeColorRedAnimation、ChangeImageAnimation、RotateAnimation に注目してください  
それぞれの Animation で、Position はアニメーションされていませんが、
Position.x は 0に設定されているので、0に向かってアニメーションしてしまいます  
この問題を解決してくれるのが、**Apply Root Motion** です  
<br>
![スクリーンショット 2022-05-18 165237](https://user-images.githubusercontent.com/75156278/168992059-789b2169-da9d-41ac-bb08-f88bfa797ccb.png)  
Square(GameObject) -> Inspector -> Animator -> Apply Root Motion にチェックを入れる  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168995700-9fb71392-50ff-401a-9f55-d28a95f66fde.gif" width="600" height="350">  
変な動きはしなくなったけど、今度はどんどん向きが変わっていってしまっています  
### ・アニメーションの遷移
思った通りにアニメーションしていないときは、ステートマシンで AnimationState の動きを見てみましょう  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168997434-4264b754-410e-4ca7-b883-376e718eb5f0.gif" width="500" height="300">  
青色のバーが終わる前に、次の青色のバーが動き始めていますね  
つまり、前のアニメーションが終了する前に、次のアニメーションが再生されてしまっている状態です  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168998201-837c69a2-58d6-461e-8421-ca74ed2f6bb0.png" width="600" height="400">  
Transition -> Inspector -> 赤い枠に注目してください  
これは、前後の2つのアニメーションをどのように遷移させるかを設定する項目です  
2Dではほとんど使わないので、前のアニメーションが終わってから、次のアニメーションを再生するようにしましょう  
<br>
<img src="https://user-images.githubusercontent.com/75156278/168999533-3d8b692d-6ab3-4073-aeee-8135ce12f624.gif" width="500" height="300">  
この動作を全ての Transition で行ってください  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169000770-a868242a-d258-413d-8f3a-7a25fd027660.gif" width="700" height="500">  
これでちゃんとアニメーションするようになりました！  
# 応用
### アニメーションをたくさん扱うと...
![スクリーンショット 2022-05-19 192251](https://user-images.githubusercontent.com/75156278/169273326-6f333b1b-97d2-4617-a284-083400973b76.png)  
このように、ごちゃごちゃしてしまい、何がどうなっているのか分からなくなり、開発に支障が出る可能性が高まります  
そこで、プログラミングを使うことで、このステートマシンをスッキリさせることが出来ます  
<br>
※今回は2Dゲームを想定したやり方なので、3Dゲームでのやり方と異なります  
また、プログラミングを使わなくても、見やすくする方法はありますが、2Dゲームではプログラムで書いた方が楽なので紹介しません  
<br>
まず、全ての Transition を消します（Delete キーで消せます）  
Entry の Transition は消せないので、このままだと、勝手にアニメーションしてしまいます  
今回は、プログラムから制御したいので、勝手にアニメーションされると困ります  
なので、空の State を作成します  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169279284-e25c53cf-42a0-4588-9f7b-564c99e86124.gif" width="700" height="500">  
Entry を右クリック -> Set StateMachine Default State を左クリック -> DefaultState にしたい State を左クリック  
<br>
次にプログラムを書いていきます  
今回はすでに作成したスクリプトを使います  
<br>
[Script.unitypackage](https://github.com/RyutoShimada/lecture-meeting/raw/master/UnityPackages/Script.unitypackage) をダウンロードしてインポートしてください  
インポートできたら、Animatorコンポーネントがついてる GameObject にアタッチしてください  
<br>
![スクリーンショット 2022-05-23 224453](https://user-images.githubusercontent.com/75156278/169833355-cb0bdc1b-7ac6-4e13-85ed-687134bac954.png)  
AnimationStateName に **MoveRight** と入力してください  
実行して、アニメーションが再生されていれば大丈夫です！  
他の Animation State を入力して、再生されるか試してみてください  
これでプログラムからアニメーションを再生させることが出来るようになりました  
# 実践
Animation と UI を使って、タイトルシーンを作ってみましょう！  
[https://assetstore.unity.com/packages/2d/characters/sunny-land-103349#description](https://assetstore.unity.com/packages/2d/characters/sunny-land-103349#description) からアセットをダウンロードして下さい  
※今回は、アセットを選んでいると時間がかかるので、全員同じアセットを使ってもらいます  
<br>
## 必須条件
+ タイトル
+ スタートボタン (押したらConsol に "シーン遷移" と表示する)
+ 背景
+ 何かしらアニメーションしていること
## ロゴ作成サイト
[https://ja.cooltext.com/](https://ja.cooltext.com/) このサイトでタイトルロゴを作成できます  
<br>
![スクリーンショット 2022-05-23 230715](https://user-images.githubusercontent.com/75156278/169838707-6af9ee28-3600-4832-a815-503a89325427.png)  
ロゴのスタイルを選んで  
<br>
![スクリーンショット 2022-05-23 230823](https://user-images.githubusercontent.com/75156278/169838766-31d24c11-ed15-4ec0-bd41-6671abecfaca.png)  
タイトルを入力して  
![スクリーンショット 2022-05-23 230925](https://user-images.githubusercontent.com/75156278/169838836-8b30904f-a125-41f9-a562-c0b4cab4cf30.png)  
色とかも変えられます  
<br>
変更出来たら Create Logo で保存