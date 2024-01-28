Unityのキャラクター関連メモ

## サードパーソンのキャラクター移動（空間固定、X軸カメラ移動、カメラの向きにフォワード）

宣言

```cs
    public float speed = 10f;
    private float inputHorizontal;
    private float inputVertical;
    private Vector3 cameraForword;
    private Vector3 moveForword;
```

Update()でキー入力をキャッチ  
GetAxisRawで入力の縦横を -1 から　1 の範囲で取得。  
キー入力でアニメーションをON、キーを話すとOFF

```cs
        inputHorizontal = Input.GetAxisRaw("Horizontal");
        inputVertical = Input.GetAxisRaw("Vertical");

        if (inputHorizontal != 0 || inputVertical != 0)
        {
            animator.SetBool("Run", true);
        }

        if (Input.GetKey(KeyCode.Space))
        {
            animator.SetBool("Attack", true);
        }

        if (Input.GetKeyUp(KeyCode.UpArrow) || Input.GetKeyUp(KeyCode.DownArrow) || Input.GetKeyUp(KeyCode.RightArrow) || Input.GetKeyUp(KeyCode.LeftArrow) || Input.GetKeyUp(KeyCode.Space))
        {
            animator.SetBool("Run", false);
            animator.SetBool("Attack", false);
        }
```

FixedUpdate()で移動、向きの変更、カメラ方向に前を向く

```cs
        cameraForword = Vector3.Scale(Camera.main.transform.forward, new Vector3(1, 0, 1)).normalized;
        moveForword = cameraForword * inputVertical + Camera.main.transform.right * inputHorizontal;
        rigidBody.velocity = moveForword * speed + new Vector3(0, rigidBody.velocity.y, 0);

        if(moveForword != Vector3.zero) 
        {
            transform.rotation = Quaternion.LookRotation(moveForword);
        }
```

```
cameraForword = Vector3.Scale(Camera.main.transform.forward, new Vector3(1, 0, 1)).normalized;
```
カメラの前方向を取得し、y軸の成分を0にして平面化（地面に対して平行な方向）し、正規化（長さを1にする）する

```
moveForword = cameraForword * inputVertical + Camera.main.transform.right * inputHorizontal;
```
カメラの前方向と右方向を使って、プレイヤーの入力に応じた移動方向を計算

```
rigidBody.velocity = moveForword * speed + new Vector3(0, rigidBody.velocity.y, 0);
```
計算された移動方向に速度を乗算し、キャラクターの物理的な速度（rigidBody）に適用する。y軸の速度は変更されない（重力の影響を保持するため
velocityを直接変更するのは、物理計算が適用されないため、推奨されない

```
if(moveForword != Vector3.zero) { transform.rotation = Quaternion.LookRotation(moveForword); }
```
移動方向が0ベクトルでない場合、キャラクターをその方向に向ける。Quaternion.LookRotationは、指定された方向を向くように回転を生成する。

## Unityちゃんのダウンロード

https://unity-chan.com/download/index.php
ここから。

### Unityちゃんピンク色問題

* PackageManagerから Add package from git URL… で、com.unity.toonshader として、トゥーンシェーダーを追加
* Models　→　Materials から、ピンク色になっているマテリアルのshaderをStandardに設定してまわっても解決する

あとは適当にTerrinなどに配置する。

## キャラクターにカメラを追従させる

StaterAssetをImportして、"Tools > Starter Assets > Reset Third Person Controller Armature" でセットアップ済みのArmatureをhierarchyに配置する解説がよくあるが、ToolsがUnityのMenuに出てこないことがある。この場合、Armatureを自力でセットアップする必要がある。

* PlayerArmature.prefab をhierarchyに配置する。マテリアルが飛んでいる場合があるので、shaderをstandardに設定していく。
* PlayerFollowCamera.prefab をhierarchyに配置
* PlayerArmature の子オブジェクトのPlayerCameraRoot をPlayerFollowCamera のChinemachineVirtualCamera のFollowに設定
* シーンのデフォルトのMain Camera を非アクティブにする
* Assets→StarterAssets→ThirdPersonController→Prefab のMainCamera.prefab をhierarchyに配置する

以上でWASDでの移動、マウスでのカメラ移動など一通りのことができるようになる。  
参考：【Standard Assetsが使えない!】Third Person Character Controller でキャラクターを動かす | 在宅プログラマーの迷走記 https://home-programming.com/2023/03/07/unitythirdpersoncc/

## PlayerArmatureからコンポーネントを移植する

StaterAssetのPlayerArmatureから各種コンポーネントを移植して、別のキャラクター（移植先）を動作させる。

* さまざまな変更を行うため、PlayerArmatureと別のキャラクターは、Unpackして元データに影響を与えないようにする
* PlayerArmatureの以下のコンポーネントを移植先にコピペする（インスペクタの三点リーダーからコピーもペーストも可能）
    * Character Controller
    * Third Person Controller (Script)
    * Basic Rigid Body Push (Script)
    * Starter Assets Inputs (Script)
    * Player Input
* 必要に応じてPlayerArmatureのPlayerタグを外し、動かしたいキャラクターのほうにPlayerタグを設定する

* 移植先のインスペクタの「Animator > Controller」をProjectの「StarterAssets > ThirdPersonController > Character > Animations > StarterAssetsThirdPerson」に変更
* 移植先のインスペクタの「Player Input > Actions」をProjectの「StarterAssets > InputSystem > StarterAssets」に変更
* 移植先のインスペクタの「Third Person Controller (Script) > Cinemachine Camera」をProjectの「移植先> LookPos」に変更
* ヒエラルキーの「PlayerFollowCmera」をUnpackする
* 「PlayerFollowCmera」のインスペクタの「CinemachineVirtualCamera > Follow」を、移植先の「LookPos」に変更する（カメラが移植先に追従する）
* 「PlayerFollowCmera」の肩越し度合い→Inspectorの「Body > Shoulder Offset」の座標を指定

### ジャンプがおかしいとき

* 移植先のインスペクタの「Third Person Controller (Script) > Grounded Offset」の値を調整する（球体の半径「Grounded Radius」と同じ「0.28」とする、など）
* 必要に応じて、Character Controller のカプセルの形状も調整する