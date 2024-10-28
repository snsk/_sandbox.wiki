## 通信モデル

* サーバー、クライアント間で一方向のもの、基本的に `RemoteEvent` を使う  
    * クライアント → サーバー 
        * クライアント側 `ReplicatedStorage`と、`RemoteEvent`を取得して、`RemoteEvent.FireServer(args)` で発火して
        * サーバー側 `RemoteEvent.OnServerEvent:Connect(function(player, args))` で受け取る
    * サーバー → クライアント
    * サーバー → 全クライアント
* サーバー、クライアント間で双方向のもの、基本的に `RemoteFunction` を使う  


## プレイヤーの参加時、リスポーン時に向きを指定する

humanoidRootPart.CFrame　の角度を指定する

```lua
-- プレイヤーがゲームに参加したとき
game.Players.PlayerAdded:Connect(function(player)
	-- キャラクターがリスポーンしたとき
	player.CharacterAdded:Connect(function(character)
		-- キャラクターのHumanoidRootPartを取得
		local humanoidRootPart = character:WaitForChild("HumanoidRootPart")
		print("resporn!!")
		-- 向きを指定（例：0, 90度, 0の方向を向く）
		humanoidRootPart.CFrame = CFrame.new(humanoidRootPart.Position) * CFrame.Angles(0, math.rad(0), 0)
	end)
end)

```

## LocalScriptで実行しているのに、OnClientEvent can only be used on the client と言われる

LocalScript の RunContextの設定がLegacyになっている場合がある。これをClientに変更する。この設定によって、スクリプトがクライアントサイドで確実に実行される

## ゴールに触れたらプレーヤーをリスポーンする

```lua
--Workspaceからゴールの土台部分のオブジェクトを取得する
local Workspace = game:GetService("Workspace")
local goalBase = Workspace.Base
local debounce = false  -- デバウンス状態を追跡する変数

function respawnPlayer(player)
	-- プレイヤーの現在のCharacterを取得
	local character = player.Character

	-- Characterが存在する場合は削除
	if character then
		character:Destroy()
	end

	-- 新しいCharacterが自動的に生成されるのを待つ
	player:LoadCharacter()
end



--ゴールの土台に何かが触れた時のイベント処理
local function onTouch(otherPart)
	--ゴールの土台に触れたのがPlayerだったらメッセージを出す
	local player = game.Players:GetPlayerFromCharacter(otherPart.Parent)
	if player and not debounce then
		debounce = true  -- デバウンスを有効にする
		print(player.Name .. " touched the goal!")
		wait(2)  -- 2秒間デバウンスを有効にする
		respawnPlayer(player)
		debounce = false
	end
end

--ゴールの土台にTouchedイベントハンドラを登録
goalBase.Touched:Connect(onTouch)
```

## 参考
* https://note.com/sskr2022/n/nbe41a904df95#8a4204ed-67fa-4e4d-8476-20901b4c919a