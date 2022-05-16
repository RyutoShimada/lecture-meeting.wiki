[Test](https://github.com/RyutoShimada/lecture-meeting/raw/master/Test.unitypackage)  

# Animation / Animator を使ってできること  
### こんなことが出来るよ

![animation01_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168296579-54496cac-b1be-4fd7-8c26-be565dd57453.gif)  
"position" をアニメーションさせることで、移動させることができる

![animation03_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168297547-85f6c26d-fafc-43c0-8488-e57c32d6d6fb.gif)  
"scale" と "color" をアニメーションさせるとこんな感じ

### これらを組み合わせると...  
![animation04_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168297566-0d0e2bd6-5fb3-4cf6-a765-2bae9eb987c0.gif)  
スライムっぽい動きをさせたり...  

![animation05_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168297595-39fc0a93-7468-425b-ad7a-0af68a0d1b61.gif)  
ダメージを受けたような動きをさせたりできる  

### なんとプログラミングを一切書かないで出来る！
※プログラミングと組み合わせると、さらに幅広いことが出来る


# 準備
## 1. AnimatorController

![animator_controller](https://user-images.githubusercontent.com/75156278/168417158-009a049c-4308-4f6e-8c71-6679174e18da.png)  

Project ウィンドウ内で、右クリック -> Create -> Animator Controller  

![スクリーンショット (23)](https://user-images.githubusercontent.com/75156278/168417767-dcaa45ac-1e0f-46c4-95f6-6ebc9c80c654.png)  

作成した AnimatorController をダブルクリックすると、Animator ウィンドウが開く  

![Animation](https://user-images.githubusercontent.com/75156278/168418130-1a40b5c0-0e6f-40b8-883e-df47d13c6ef6.png)  

見やすい位置にドラッグ＆ドロップする  


![スクリーンショット (26)](https://user-images.githubusercontent.com/75156278/168418170-b25cad8c-24db-412b-a64e-dd866c46c7a1.png)  

Animator ウィンドウ内で右クリック -> Create State -> Empty  

![スクリーンショット (28)](https://user-images.githubusercontent.com/75156278/168418281-d5744c83-234e-4bd3-bf9b-dff84db5441d.png)  

上記の画像のように、オレンジ色のものが表示されているのを確認する  
これで AnimatorController の準備完了  

## 2. Animation

![スクリーンショット (33)](https://user-images.githubusercontent.com/75156278/168418788-d56942c8-c037-457e-b010-d52644825ea7.png)  

Project ウィンドウ内で、右クッリク -> Create -> Animation  
名前をテキトーにつける  

![スクリーンショット (34)](https://user-images.githubusercontent.com/75156278/168418829-03f3f2c9-db2b-426c-aebc-f2f9269c8b28.png)  

ダブルクリックすると、Animationウィンドウが出てくるので、見やすい位置にドラッグ＆ドロップ  
これで Animation の準備完了  

## 3. Animatorコンポーネント

![スクリーンショット (29)](https://user-images.githubusercontent.com/75156278/168418916-314ffe4c-28be-48ff-8d51-b31cdb19ebf3.png)  

テキトーな GameObject (EmptyはNG) に **Animator** コンポーネントをアタッチ  

![スライド1](https://user-images.githubusercontent.com/75156278/168419273-f85f02e8-185d-4ac3-944d-20f6fe982ee2.PNG)  

Animatorコンポーネントの **Controller** に先ほど作った AnimatorController をアサイン  
これですべての準備が整いました  

# 基本操作  
## 0. アニメーションを作る前に...
![Animation](https://user-images.githubusercontent.com/75156278/168420306-07f711b4-7987-4273-9f11-ec3713ff8395.png)　　

Animatorウィンドウ -> NewStateを選択 -> Motion に先ほど作成した Animation をアサイン  

![スクリーンショット (37)](https://user-images.githubusercontent.com/75156278/168420128-af847d4e-ceeb-4635-b75a-9ed58a5c8ccf.png)  

ついでに、 Animation State の名前を変更しておきましょう ( 今回は TestState にします )  

![スクリーンショット (38)](https://user-images.githubusercontent.com/75156278/168420210-df3cf041-dde1-440e-b184-a0288c9cc682.png)  

次に、Animator コンポーネントをアタッチした **GameObject を選択した状態**で、Animationウィンドウを開く  

## 1. アニメーションの作成  

![4381bcad43a45ac6e5f02fcd43c1b4c2](https://user-images.githubusercontent.com/75156278/168421459-bcdc7dcb-c2b9-4f0e-b71c-2d02eb9c5490.png)  

録画マークを左クリックして、赤く変化するのを確認してください  

![スクリーンショット (41)](https://user-images.githubusercontent.com/75156278/168421490-6f9eb4b0-2595-4847-9d26-e7d564bbd110.png)  

Inspector / Transform / Position -> 右クリック -> Add Key を選択  

![スクリーンショット (42)](https://user-images.githubusercontent.com/75156278/168421529-e42ca75a-fbad-45f1-becc-8d0a5997342d.png)  

Animation ウィンドウに Position の項目が追加されたことを確認してください  

![スクリーンショット (43)](https://user-images.githubusercontent.com/75156278/168421587-3ff08a32-6774-448c-83f1-8c7ea062602e.png)  

白いスクロールバーを移動させて、次の Position を設定していきます  
**移動方法は3つ**あります  

![976980673d8b6a8196ad35678eac7c80_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168527403-b47a91a8-1935-418d-8d8e-d0a661fea7fb.gif)  

1. 左上の小さい四角の中の数値を変更する  

![b10926f760d7d803773cb5bd44a3e78f_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168527380-32869a15-292f-4a4a-b3c0-30e2ae05982e.gif)  

2. 時間が表示されている範囲を左クリックして変更する  

![AnimationScrollBar_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168421740-d1c29bdd-1255-40f6-b73c-fe9c935d92af.gif)  

3. スクロールバーを長押ししながら移動させる <- よく使ってる  

状況に応じてやり方を変えてみてください  

### アニメーションさせていく  

![スクリーンショット (46)](https://user-images.githubusercontent.com/75156278/168529783-1f3bfcaa-ed08-4a47-9afb-02fa2286eb00.png)  

時間を**0:30**に設定し、**Position** の **x** を**5**に変更します  

![lecture-meeting_-_01_Scene_-_Windows__Mac__Linux_-_Unity_2021_2_14f1_Personal__DX11__2022-05-16_15-04-27_Trim_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168530002-ea477e4f-4735-4d49-9525-e2f999d81d1c.gif)  

Animationウィンドウの再生ボタンを左クリックして、上記のような動きになっているのを確認してください  
現在のアニメーションは、「0:30 までに Position (5, 0, 0) に移動する」というアニメーションになっています  
移動速度が速いと感じたら...  

![c85a34f5560f897f1a52ad126601567b_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168531111-36cdba56-737c-4cc9-976c-79ea972e7a8d.gif)  

次のアニメーションの指定時間を遅くしましょう  
再生してみて良い感じになったら録画ボタンを左クリックして、アニメーションを保存します  

![スクリーンショット 2022-05-16 152600](https://user-images.githubusercontent.com/75156278/168533401-66cdab2b-8cd7-4a84-b89a-948a71a0a3f1.png)  

赤い四角の部分が青色になっているのを確認してください  

### 実行して、アニメーションを再生しよう  

![lecture-meeting_-_01_Scene_-_Windows__Mac__Linux_-_Unity_2021_2_14f1_Personal__DX11__2022-05-16_15-27-21_Trim_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168533570-c8d20972-f8ab-4e3c-959b-6b39fdd563fc.gif)  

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

![lecture-meeting_-_01_Scene_-_Windows__Mac__Linux_-_Unity_2021_2_14f1_Personal__DX11__2022-05-16_15-45-44_Trim_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168535468-7b94ea5f-35f1-499c-98bd-1ae5305101fb.gif)  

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

![ed611c532dfb38c5f5a140687f09ba20_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168541534-1b12a1b8-a6f7-4eba-88be-0cf98666f518.gif)  

好きなところで、ダブルクリックすると増やせます  

![08c67b40290ac9c037c3336c1ff5b9b1_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168541633-8910d709-b337-4d7e-b073-aa37671baaf8.gif)  

点を右クリック -> Delete Key で削除することもできます  

![cac4bfd45e6315dfc54eb8c28852cbce_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168541346-0353dafe-888a-48c5-b6a0-37123a586eea.gif)  

上記の動画のように、点をいじることで、直感的な設定が出来ます  
しかし、この操作で細かい設定をするのは難しいので、今回は使いません  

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

![lecture-meeting_-_01_Scene_-_Windows__Mac__Linux_-_Unity_2021_2_14f1_Personal__DX11__2022-05-16_16-56-13_Trim_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168546881-7224bf78-509f-4260-89d0-bfd5d29dd97c.gif)  

良い感じです！しかし、このまま実行すると1往復しただけで、アニメーションが止まってしまいます  
ずっとアニメーションしてほしい時は、ループさせる必要があります  

![sagashikata_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168574633-5cea1dc5-9648-401b-8366-663290a7d266.gif)  

上記の動画のように操作することで、使用しているアニメーションの場所を見つけることが出来ます  

![スクリーンショット 2022-05-16 192340](https://user-images.githubusercontent.com/75156278/168574995-9a1b3eb6-06a9-43ba-a9f1-4c01000c8cb1.png)  

Inspector / Loop Time にチェックを入れます  

![loop_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/168575192-4eb37553-7b06-4cd6-a17a-2ae1f7fc053d.gif)  

実行して、Animatorウィンドウの TestState の青色のバーが繰り返して動いていれば**完成**です  

## 2. 複数のアニメーションを操作する

## 3. 実践

2Dゲームでよくアニメーションさせるものは、以下の5つです  

### ・ Position
### ・ Rotation
### ・ Scale
### ・ Sprite
### ・ Color

## 応用
1. [AssetStore](https://assetstore.unity.com/packages/2d/characters/bandits-pixel-art-104130#description) でアセットをダウンロード

2. UnityHub にログインしているメールアドレスで、AssetStore にログイン又は新規登録

3. ダウンロードが終わったら、フォルダをクリックすると下記のような確認が出てくるので、Unity Editor を開くをクリック

![Bandits - Pixel Art _ 2D Characters _ Unity Asset Store - Google Chrome 2022_05_11 20_02_57](https://user-images.githubusercontent.com/75156278/167835152-8b79d3ee-dcff-4959-8749-033ed387443c.png)


4. 必要なものだけをインポート

![lecture-meeting - 02_Scene - Windows, Mac, Linux - Unity 2021 2 14f1 Personal _DX11_ 2022_05_11 18_53_49](https://user-images.githubusercontent.com/75156278/167833757-692bb1e5-0cc6-4a5d-bbeb-b93000d3aa8a.png)

4. 
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

[RequireComponent(typeof(Rigidbody2D))]
[RequireComponent(typeof(Animator))]
public class Player : MonoBehaviour
{
    [SerializeField]
    float _speed = 15f;

    Rigidbody2D _rb2d = default;
    Animator _anim = default;

    void Start()
    {
        TryGetComponent(out _rb2d);
        TryGetComponent(out _anim);
    }
    
    void Update()
    {
        float x = Input.GetAxisRaw("Horizontal");

        var velo = _rb2d.velocity;

        if (x != 0)
        {
            velo.x = x * _speed;
            // Œü‚«‚ð•Ï‚¦‚é
            transform.localScale = new Vector3(-x, transform.localScale.y, transform.localScale.y);
        }
        else
        {
            velo.x = 0;
        }

        _rb2d.velocity = velo;
    }
}
```