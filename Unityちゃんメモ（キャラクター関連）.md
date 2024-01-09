Unityのキャラクター関連メモ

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