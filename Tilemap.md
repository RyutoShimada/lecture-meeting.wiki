# Tilemap を使って出来ること  
2Dのマップを簡単に作ることが出来る  
<br>
![ae94b326622dc9dd0b3e7144f43bc5d3_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169950676-55b29ec3-4d03-481d-8fd5-a00ee0688f09.gif)  
# Tilemap を作っていく
## 2D Tilemap Editor をインポートする
![スクリーンショット 2022-05-24 132007](https://user-images.githubusercontent.com/75156278/169950940-ba4865d3-9ce0-4fb8-b4eb-9b50b30fbddb.png)  
Window -> Package Manager を左クリック  
<br>
![スクリーンショット 2022-05-24 132439](https://user-images.githubusercontent.com/75156278/169951011-81c77640-6f9c-4760-a2e2-7ab3325b77f8.png)  
Packages: Unity Registry に変更  
<br>
![スクリーンショット 2022-05-24 132509](https://user-images.githubusercontent.com/75156278/169951098-a61cc509-a051-4ef4-9fef-3cb1e3e04186.png)  
2D Tilemap Editor を Unlock もしくは Import  

## Tilemap を作成
![スクリーンショット 2022-05-24 134848](https://user-images.githubusercontent.com/75156278/169951558-e572a29d-e17b-4b12-bfb9-5a2e316bbdd9.png)  
Hierarchy を右クリック -> 2D Object -> Tilemap -> Rectangular を左クリック  
<br>
見下ろすタイプの2Dマップを作りたい方は、Tilemap Renderer の Order in Layer を-1にしましょう  
<br>
![スクリーンショット 2022-05-24 135314](https://user-images.githubusercontent.com/75156278/169951967-098133f1-5885-4db8-9819-56ced74bbb37.png)  
こうすることで、Spriteの描画順を決めることが出来ます  

## 基本操作
このままだと、ペイントのように編集できないので、Palette
ウィンドウを出します  
<br>
![スクリーンショット 2022-05-24 135753](https://user-images.githubusercontent.com/75156278/169952521-5f94c011-8615-4f30-b2c3-1d1173a7dcfa.png)  
Window -> 2D -> Tile Palette を左クリック  
できたら、見やすい位置にドラッグ＆ドロップしてください  
<br>
次に配置する Sprite を作ります  
<br>
![スクリーンショット 2022-05-24 140125](https://user-images.githubusercontent.com/75156278/169952877-71480751-081e-448b-adb5-62fc9daa75f7.png)  
Projectウィンドウ内で右クリック -> Create -> 2D -> Sprite -> Square を左クリック  
<br>
![6cd06dc2003915663e4f0c80a810bad1_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169954410-0ff6c1c3-ff14-419e-ab92-9c3aadb490f7.gif)  
Sprite をペイントみたいに扱えるようにするために、Palette を作成する  
<br>
![77f896122be99a47d6e6786499ed1263_AdobeCreativeCloudExpress](https://user-images.githubusercontent.com/75156278/169954652-b5c210d3-a55a-4dde-a09c-8173fafe3c6f.gif)  
作成した Sprite をドラッグ＆ドロップ  
### Sprite のサイズがグリッド線と合わなかったら
<img src="https://user-images.githubusercontent.com/75156278/170005154-34231268-462f-402b-b0bf-470f252639b9.gif" width="700" height="400">  

Hierarchy / Grid / Inspector / Grid で調整する  
置き方も色々あるので確認してください  
### 選択と移動ツール
<img src="https://user-images.githubusercontent.com/75156278/170006093-c2a95aab-48b8-41f1-8b9d-38ad9b31273d.gif" width="700" height="400">  

### ペイントブラシツール
<img src="https://user-images.githubusercontent.com/75156278/170006268-5e62de54-3725-413b-847a-44bf04331fda.gif" width="700" height="400">  

### ボックス塗りつぶしツール
<img src="https://user-images.githubusercontent.com/75156278/170006429-f55bb03f-6c20-4a50-b585-61275952553b.gif" width="700" height="400">  

### ピッカーツール
<img src="https://user-images.githubusercontent.com/75156278/170006574-b2bd1a0a-fd45-4ca4-88e6-209bcc225105.gif" width="700" height="400">  

### 消しゴムツール
<img src="https://user-images.githubusercontent.com/75156278/170007243-838f7afb-89e2-45c0-8cb8-0d495a07fee4.gif" width="700" height="400">  

### 塗りつぶしツール
<img src="https://user-images.githubusercontent.com/75156278/170007397-2b92700c-da4e-427e-864c-c8f24728ab94.gif" width="700" height="400">  

### Edit
Edit を使うことで、よく使う組み合わせなどを作ることが出来ます  
<br>
<img src="https://user-images.githubusercontent.com/75156278/170022009-fe57732e-40cc-4df9-a08b-af72c0880ee5.gif" width="700" height="400">  
ブラシ -> Sprite を選択 -> Edit -> 配置 -> Edit(セーブ) これを繰り返す  

## コライダー
Tilemap で作ったオブジェクトにコライダーを付けることが出来ます  
<br>
<img src="https://user-images.githubusercontent.com/75156278/170020676-e9c3a6dd-0135-44fe-a420-64bc535688b2.png" width="400" height="700">  
Tilemap / Inspector に Add Component で Tilemap Collider 2D をアタッチします  

# 注意
![スクリーンショット 2022-05-23 232612](https://user-images.githubusercontent.com/75156278/169845685-465bd61e-a894-4934-804a-9553e6e73c39.png)  
Sprite を作成すると、小さすぎたり、大きすぎたりする  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169845953-b49bd8d2-782a-4c55-8d58-a7908c815ff7.gif" width="700" height="400">  
Sprite の保存場所に行って、Sprite ではなく、Texture 2D を選択し、Inspector / Pixels Per Unit を100から10に変更し、**Apply** を左クリック  
これで、Scale を大きくし過ぎてぼやけることが無くなる  
<br>
ちなみに、Pixels Per Unit で何をやっているのかというと、Unity にあるマス目を Unit と言うらしく、その 1Unit に何ピクセル描画させるかを設定しているそうです  
![スクリーンショット 2022-05-23 233140](https://user-images.githubusercontent.com/75156278/169847967-674568a3-d382-402c-a9a5-4745bde24395.png)  
<br>
[参考ドキュメント](https://docs.unity3d.com/ja/2018.4/Manual/Tilemap-Isometric-SpritesImport.html#:~:text=Pixels%20Per%20Unit%20(PPU)%20%2D,%E3%81%8B%E3%82%89%E3%82%82%E5%BD%B1%E9%9F%BF%E3%81%95%E3%82%8C%E3%81%BE%E3%81%99%E3%80%82)
