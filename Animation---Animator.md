## Animation / Animator を使ってできること  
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


## 基本的な操作
### 1. AnimatorController を作成  
![animator_controller](https://user-images.githubusercontent.com/75156278/168417158-009a049c-4308-4f6e-8c71-6679174e18da.png)

## 基礎02

## 基礎03

## 実践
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