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


