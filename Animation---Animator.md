## Animation / Animator とは  
オブジェクトをアニメーションさせる

## こんなことが出来るよ


https://user-images.githubusercontent.com/75156278/168292560-6c0f6ffd-be20-44b2-952a-04a93780306c.mp4


https://user-images.githubusercontent.com/75156278/168292598-988122ae-1040-4b55-9c22-47cedc98ba77.mp4


https://user-images.githubusercontent.com/75156278/168292620-fdb7244f-23ff-4304-91cc-fbfdb44354a4.mp4


https://user-images.githubusercontent.com/75156278/168292643-f9f72587-0c05-4713-8ba5-baf71ad629f0.mp4


https://user-images.githubusercontent.com/75156278/168292661-8f1ede1e-53b7-47c1-bc2a-ce1c86853dd2.mp4





## 基礎01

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