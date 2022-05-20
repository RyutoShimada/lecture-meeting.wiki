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
<br>
まずは、このままだと小さくて見えづらいので、Font Size の値を変更して大きさを変えましょう  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169510583-fd2bf6db-cb7a-4afd-b614-adc7dd589892.gif" width="700" height="300">  
おかしい... 一定の大きさを越えると消えてしまいますね  
これは、TextObject の Width と Height の大きさを FontSize が越えた時に、はみ出して表示させるか、改行させるかという設定が原因です  
現状は、縦にも横にもはみ出さずに改行しようとしているので、表示しきれずに消えている状態です  
2ヵ所の設定を変更することで、消えなくなります  
<br>
![スクリーンショット 2022-05-20 185238](https://user-images.githubusercontent.com/75156278/169511330-2f4abfab-2d32-41f4-928a-fc8de5040ce6.png)  
Inspector / Text / Paragraph / Horizontal Overflow & Vertical Overflow を Wrap から Overflow に変更してください  
そして、Text の位置が見えづらいので、Inspector / Rect Transform を右クリックして、Reset をクリックしてください  
<br>
<img src="https://user-images.githubusercontent.com/75156278/169511878-07d69f68-c046-48a3-80aa-27a5ac255570.gif" width="700" height="300">  
これでサイズを変えても消えなくなりました  
