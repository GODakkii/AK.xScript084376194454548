-- Rayfield UI セットアップ - 修正版
local success, Rayfield = pcall(function()
    return loadstring(game:HttpGet('https://sirius.menu/rayfield'))()
end)

if not success then
    warn("Rayfield UIの読み込みに失敗しました。代替URLを試します...")
    
    -- 代替URLを試す
    local success2, Rayfield2 = pcall(function()
        return loadstring(game:HttpGet('https://raw.githubusercontent.com/shlexware/Rayfield/main/source'))()
    end)
    
    if not success2 then
        error("Rayfield UIを読み込めませんでした。インターネット接続を確認してください。")
    else
        Rayfield = Rayfield2
    end
end

-- ウィンドウ作成前に待機を追加
wait(1)

local Window = Rayfield:CreateWindow({
    Name = "🪐AK.xScript🪐",
    LoadingTitle = "AK Script Loading...",
    LoadingSubtitle = "by akkii",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "AKScript",
        FileName = "Config"
    },
    Discord = {
        Enabled = false,
        Invite = "noinvitelink",
        RememberJoins = true
    },
    KeySystem = false,
})

-- メインタブ
local MainTab = Window:CreateTab("Main", 4483362458)

-- Noclip
local NoclipEnabled = false
local NoclipConnection
local NoclipToggle = MainTab:CreateToggle({
    Name = "Noclip オン/オフ",
    CurrentValue = false,
    Flag = "NoclipToggle",
    Callback = function(Value)
        NoclipEnabled = Value
        if Value then
            if NoclipConnection then
                NoclipConnection:Disconnect()
            end
            NoclipConnection = game:GetService('RunService').Stepped:Connect(function()
                if NoclipEnabled and game.Players.LocalPlayer.Character then
                    for _, v in pairs(game.Players.LocalPlayer.Character:GetDescendants()) do
                        if v:IsA("BasePart") then
                            v.CanCollide = false
                        end
                    end
                end
            end)
        else
            if NoclipConnection then
                NoclipConnection:Disconnect()
                NoclipConnection = nil
            end
        end
    end,
})

-- X-Ray
local XRayToggle = MainTab:CreateToggle({
    Name = "X-Ray オン/オフ",
    CurrentValue = false,
    Flag = "XRayToggle",
    Callback = function(Value)
        if Value then
            for _, part in pairs(workspace:GetDescendants()) do
                if part:IsA("BasePart") and part.Transparency < 1 then
                    part.LocalTransparencyModifier = 0.5
                end
            end
        else
            for _, part in pairs(workspace:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.LocalTransparencyModifier = 0
                end
            end
        end
    end,
})

-- Infinite Jump
local InfiniteJumpEnabled = false
local InfiniteJumpToggle = MainTab:CreateToggle({
    Name = "Infinite Jump オン/オフ",
    CurrentValue = false,
    Flag = "InfiniteJumpToggle",
    Callback = function(Value)
        InfiniteJumpEnabled = Value
    end,
})

-- Infinite Jump 機能
local JumpConnection
JumpConnection = game:GetService("UserInputService").JumpRequest:Connect(function()
    if InfiniteJumpEnabled and game.Players.LocalPlayer.Character then
        local humanoid = game.Players.LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if humanoid and humanoid:GetState() ~= Enum.HumanoidStateType.Dead then
            humanoid:ChangeState("Jumping")
        end
    end
end)

-- Speed 100
local SpeedToggle = MainTab:CreateToggle({
    Name = "Speed 100 オン/オフ",
    CurrentValue = false,
    Flag = "SpeedToggle",
    Callback = function(Value)
        if game.Players.LocalPlayer.Character then
            local humanoid = game.Players.LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
            if humanoid then
                if Value then
                    humanoid.WalkSpeed = 100
                else
                    humanoid.WalkSpeed = 16
                end
            end
        end
    end,
})

-- ESP
local ESPEnabled = false
local ESPInstances = {}
local ESPToggle = MainTab:CreateToggle({
    Name = "ESP オン/オフ",
    CurrentValue = false,
    Flag = "ESPToggle",
    Callback = function(Value)
        ESPEnabled = Value
        if Value then
            -- 既存のプレイヤーにESPを追加
            for _, player in pairs(game.Players:GetPlayers()) do
                if player ~= game.Players.LocalPlayer then
                    if player.Character then
                        addESP(player)
                    end
                end
            end
        else
            -- すべてのESPを削除
            for player, _ in pairs(ESPInstances) do
                removeESP(player)
            end
            ESPInstances = {}
        end
    end,
})

-- ESP追加関数
function addESP(player)
    if not player or ESPInstances[player] then return end
    
    local function createESP(character)
        if not character then return end
        
        -- 既存のESPを削除
        removeESP(player)
        
        -- Highlightを追加
        local highlight = Instance.new("Highlight")
        highlight.Name = "AK_ESP_Highlight"
        highlight.Parent = character
        highlight.Adornee = character
        highlight.FillColor = Color3.new(1, 0, 0)
        highlight.OutlineColor = Color3.new(1, 1, 1)
        highlight.FillTransparency = 0.5
        highlight.OutlineTransparency = 0
        
        -- 名前表示を追加
        local head = character:WaitForChild("Head", 5)
        if head then
            local billboard = Instance.new("BillboardGui")
            billboard.Name = "AK_ESP_Billboard"
            billboard.Parent = character
            billboard.Adornee = head
            billboard.Size = UDim2.new(0, 200, 0, 50)
            billboard.StudsOffset = Vector3.new(0, 3, 0)
            billboard.AlwaysOnTop = true
            
            local textLabel = Instance.new("TextLabel")
            textLabel.Parent = billboard
            textLabel.Size = UDim2.new(1, 0, 1, 0)
            textLabel.Text = player.Name
            textLabel.TextColor3 = Color3.new(1, 1, 1)
            textLabel.TextScaled = true
            textLabel.BackgroundTransparency = 1
            textLabel.Font = Enum.Font.GothamBold
        end
        
        ESPInstances[player] = {
            Highlight = highlight,
            Billboard = billboard
        }
    end
    
    if player.Character then
        createESP(player.Character)
    end
    
    -- キャラクター変更を監視
    local connection = player.CharacterAdded:Connect(function(character)
        if ESPEnabled then
            wait(1)
            createESP(character)
        end
    end)
    
    ESPInstances[player] = ESPInstances[player] or {}
    ESPInstances[player].Connection = connection
end

-- ESP削除関数
function removeESP(player)
    if not player or not ESPInstances[player] then return end
    
    if ESPInstances[player].Connection then
        ESPInstances[player].Connection:Disconnect()
    end
    
    if player.Character then
        local highlight = player.Character:FindFirstChild("AK_ESP_Highlight")
        if highlight then
            highlight:Destroy()
        end
        
        local billboard = player.Character:FindFirstChild("AK_ESP_Billboard")
        if billboard then
            billboard:Destroy()
        end
    end
    
    ESPInstances[player] = nil
end

-- プレイヤー接続時のESP処理
game.Players.PlayerAdded:Connect(function(player)
    if ESPEnabled then
        addESP(player)
    end
end)

-- プレイヤー退出時の処理
game.Players.PlayerRemoving:Connect(function(player)
    removeESP(player)
end)

-- 既存のプレイヤーにESPを設定
for _, player in pairs(game.Players:GetPlayers()) do
    if player ~= game.Players.LocalPlayer and ESPEnabled then
        addESP(player)
    end
end

-- 代替機能タブ
local AltTab = Window:CreateTab("代替機能", 4483362458)

-- VFlyスクリプト実行ボタン
AltTab:CreateButton({
    Name = "VFly Scriptを実行",
    Callback = function()
        Rayfield:Notify({
            Title = "VFly Script",
            Content = "VFly Scriptを読み込んでいます...",
            Duration = 3,
            Image = 4483362458,
        })
        
        local success, err = pcall(function()
            loadstring(game:HttpGet("https://raw.githubusercontent.com/makkurokurosukescript/VFly-gui/refs/heads/main/VFly%20gui", true))()
        end)
        
        if success then
            wait(2)
            Rayfield:Notify({
                Title = "VFly Script",
                Content = "VFly Scriptが正常に読み込まれました！",
                Duration = 5,
                Image = 4483362458,
            })
        else
            Rayfield:Notify({
                Title = "エラー",
                Content = "VFly Scriptの読み込みに失敗しました",
                Duration = 5,
                Image = 4483362458,
            })
        end
    end,
})

-- R6エモートボタン
AltTab:CreateButton({
    Name = "R6エモートを実行",
    Callback = function()
        Rayfield:Notify({
            Title = "R6エモート",
            Content = "R6エモートスクリプトを読み込んでいます...",
            Duration = 3,
            Image = 4483362458,
        })
        
        local success, err = pcall(function()
            loadstring(game:HttpGet("https://gist.githubusercontent.com/MelonsStuff/f018928d2f010789a150b4924e279b16/raw/8de399eb9cbccbde430fcd37270cd4ff171f8b8e/AnimationGUI.txt"))()
        end)
        
        if success then
            wait(2)
            Rayfield:Notify({
                Title = "R6エモート",
                Content = "R6エモートスクリプトが正常に読み込まれました！",
                Duration = 5,
                Image = 4483362458,
            })
        else
            Rayfield:Notify({
                Title = "エラー",
                Content = "R6エモートスクリプトの読み込みに失敗しました",
                Duration = 5,
                Image = 4483362458,
            })
            warn("R6エモート読み込みエラー: " .. tostring(err))
        end
    end,
})

-- シェーダーボタン
AltTab:CreateButton({
    Name = "シェーダーを実行",
    Callback = function()
        Rayfield:Notify({
            Title = "シェーダー",
            Content = "シェーダースクリプトを読み込んでいます...",
            Duration = 3,
            Image = 4483362458,
        })
        
        local success, err = pcall(function()
            loadstring(game:HttpGet('https://raw.githubusercontent.com/randomstring0/pshade-ultimate/refs/heads/main/src/cd.lua'))()
        end)
        
        if success then
            wait(2)
            Rayfield:Notify({
                Title = "シェーダー",
                Content = "シェーダースクリプトが正常に読み込まれました！",
                Duration = 5,
                Image = 4483362458,
            })
        else
            Rayfield:Notify({
                Title = "エラー",
                Content = "シェーダースクリプトの読み込みに失敗しました",
                Duration = 5,
                Image = 4483362458,
            })
            warn("シェーダー読み込みエラー: " .. tostring(err))
        end
    end,
})

-- キーボードボタン
AltTab:CreateButton({
    Name = "キーボードを実行",
    Callback = function()
        Rayfield:Notify({
            Title = "キーボード",
            Content = "キーボードスクリプトを読み込んでいます...",
            Duration = 3,
            Image = 4483362458,
        })
        
        local success, err = pcall(function()
            loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-Delta-keyboard-28340", true))()
        end)
        
        if success then
            wait(2)
            Rayfield:Notify({
                Title = "キーボード",
                Content = "キーボードスクリプトが正常に読み込まれました！",
                Duration = 5,
                Image = 4483362458,
            })
        else
            Rayfield:Notify({
                Title = "エラー",
                Content = "キーボードスクリプトの読み込みに失敗しました",
                Duration = 5,
                Image = 4483362458,
            })
            warn("キーボード読み込みエラー: " .. tostring(err))
        end
    end,
})

-- 透明化ボタン
AltTab:CreateButton({
    Name = "透明化を実行",
    Callback = function()
        Rayfield:Notify({
            Title = "透明化",
            Content = "透明化スクリプトを読み込んでいます...",
            Duration = 3,
            Image = 4483362458,
        })
        
        local success, err = pcall(function()
            loadstring(game:HttpGet('https://pastebin.com/raw/3Rnd9rHf'))()
        end)
        
        if success then
            wait(2)
            Rayfield:Notify({
                Title = "透明化",
                Content = "透明化スクリプトが正常に読み込まれました！",
                Duration = 5,
                Image = 4483362458,
            })
        else
            Rayfield:Notify({
                Title = "エラー",
                Content = "透明化スクリプトの読み込みに失敗しました",
                Duration = 5,
                Image = 4483362458,
            })
            warn("透明化読み込みエラー: " .. tostring(err))
        end
    end,
})

-- 復帰タブ
local ReturnTab = Window:CreateTab("復帰", 4483362458)

-- 自分の位置を保存する変数
local SavedPosition = nil

-- 位置ステータスを更新する関数
local function UpdatePositionStatus()
    if SavedPosition then
        PositionStatusLabel:Set("保存された位置: あり")
    else
        PositionStatusLabel:Set("保存された位置: なし")
    end
end

-- 位置保存機能セクション
local SaveSection = ReturnTab:CreateSection("位置保存機能")

-- 現在位置を保存するボタン
local SavePositionButton = ReturnTab:CreateButton({
    Name = "現在位置を保存",
    Callback = function()
        local localPlayer = game.Players.LocalPlayer
        if localPlayer.Character then
            local humanoidRootPart = localPlayer.Character:FindFirstChild("HumanoidRootPart") or 
                                   localPlayer.Character:FindFirstChild("Torso") or
                                   localPlayer.Character:FindFirstChild("UpperTorso")
            if humanoidRootPart then
                SavedPosition = humanoidRootPart.CFrame
                Rayfield:Notify({
                    Title = "位置保存",
                    Content = "現在の位置を保存しました",
                    Duration = 3,
                    Image = 4483362458,
                })
                UpdatePositionStatus()
            else
                Rayfield:Notify({
                    Title = "エラー",
                    Content = "テレポート部位が見つかりません",
                    Duration = 3,
                    Image = 4483362458,
                })
            end
        else
            Rayfield:Notify({
                Title = "エラー",
                Content = "キャラクターが存在しません",
                Duration = 3,
                Image = 4483362458,
            })
        end
    end,
})

-- 保存した位置に戻るボタン
local ReturnButton = ReturnTab:CreateButton({
    Name = "保存した位置に戻る",
    Callback = function()
        local localPlayer = game.Players.LocalPlayer
        if SavedPosition then
            if localPlayer.Character then
                local humanoidRootPart = localPlayer.Character:FindFirstChild("HumanoidRootPart") or 
                                       localPlayer.Character:FindFirstChild("Torso") or
                                       localPlayer.Character:FindFirstChild("UpperTorso")
                if humanoidRootPart then
                    humanoidRootPart.CFrame = SavedPosition
                    Rayfield:Notify({
                        Title = "位置復帰",
                        Content = "保存した位置に戻りました",
                        Duration = 3,
                        Image = 4483362458,
                    })
                else
                    Rayfield:Notify({
                        Title = "エラー",
                        Content = "テレポート部位が見つかりません",
                        Duration = 3,
                        Image = 4483362458,
                    })
                end
            else
                Rayfield:Notify({
                    Title = "エラー",
                    Content = "キャラクターが存在しません",
                    Duration = 3,
                    Image = 4483362458,
                })
            end
        else
            Rayfield:Notify({
                Title = "エラー",
                Content = "保存された位置がありません",
                Duration = 3,
                Image = 4483362458,
            })
        end
    end,
})

-- 位置情報表示セクション
local InfoSection = ReturnTab:CreateSection("位置情報")
local PositionStatusLabel = ReturnTab:CreateLabel("保存された位置: なし")

-- 位置クリアボタン
local ClearPositionButton = ReturnTab:CreateButton({
    Name = "保存位置をクリア",
    Callback = function()
        SavedPosition = nil
        UpdatePositionStatus()
        Rayfield:Notify({
            Title = "位置クリア",
            Content = "保存された位置をクリアしました",
            Duration = 3,
            Image = 4483362458,
        })
    end,
})

-- 新規：プレイヤーTPタブを追加
local PlayerTPTab = Window:CreateTab("プレイヤーTP", 4483362458)

-- プレイヤーリストを取得する関数
local function getPlayerList()
    local players = {}
    for _, player in pairs(game.Players:GetPlayers()) do
        if player ~= game.Players.LocalPlayer then
            table.insert(players, player.Name)
        end
    end
    return players
end

-- 選択されたプレイヤー
local selectedPlayer = nil

-- プレイヤー選択セクション
local PlayerSelectSection = PlayerTPTab:CreateSection("プレイヤー選択")

-- プレイヤー選択ドロップダウン
local PlayerDropdown = PlayerTPTab:CreateDropdown({
    Name = "テレポート先プレイヤーを選択",
    Options = getPlayerList(),
    CurrentOption = "",
    Flag = "PlayerDropdown",
    Callback = function(Option)
        selectedPlayer = Option
        Rayfield:Notify({
            Title = "プレイヤー選択",
            Content = "選択: " .. selectedPlayer,
            Duration = 2,
            Image = 4483362458,
        })
    end,
})

-- プレイヤーリスト更新ボタン
PlayerTPTab:CreateButton({
    Name = "プレイヤーリストを更新",
    Callback = function()
        PlayerDropdown:SetOptions(getPlayerList())
        Rayfield:Notify({
            Title = "更新完了",
            Content = "プレイヤーリストを更新しました",
            Duration = 1.5,
            Image = 4483362458,
        })
    end,
})

-- テレポート機能セクション
local TeleportSection = PlayerTPTab:CreateSection("テレポート機能")

-- テレポート実行ボタン
PlayerTPTab:CreateButton({
    Name = "選択したプレイヤーにテレポート",
    Callback = function()
        if not selectedPlayer then
            Rayfield:Notify({
                Title = "エラー",
                Content = "プレイヤーが選択されていません",
                Duration = 3,
                Image = 4483362458,
            })
            return
        end
        
        local targetPlayer = game.Players:FindFirstChild(selectedPlayer)
        if not targetPlayer then
            Rayfield:Notify({
                Title = "エラー",
                Content = "プレイヤーが見つかりません",
                Duration = 3,
                Image = 4483362458,
            })
            return
        end
        
        local localPlayer = game.Players.LocalPlayer
        
        if targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") then
            if localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart") then
                -- 少し離れた位置にテレポート（重ならないように）
                local offset = CFrame.new(0, 0, 3)
                localPlayer.Character.HumanoidRootPart.CFrame = 
                   targetPlayer.Character.HumanoidRootPart.CFrame * offset
                Rayfield:Notify({
                   Title = "テレポート完了",
                   Content = targetPlayer.Name .. " の近くにテレポートしました",
                   Duration = 3,
                   Image = 4483362458,
                })
            else
                Rayfield:Notify({
                   Title = "エラー",
                   Content = "自分のキャラクターが見つかりません",
                   Duration = 3,
                   Image = 4483362458,
                })
            end
        else
            Rayfield:Notify({
               Title = "エラー",
               Content = "ターゲットのキャラクターが見つかりません",
               Duration = 3,
               Image = 4483362458,
            })
        end
    end,
})

-- 情報タブ
local InfoTab = Window:CreateTab("情報", 4483362458)

-- サーバー情報セクション
local ServerSection = InfoTab:CreateSection("サーバー情報")

-- サーバー情報表示ボタン
InfoTab:CreateButton({
    Name = "サーバー情報を表示",
    Callback = function()
        local players = game.Players:GetPlayers()
        Rayfield:Notify({
            Title = "サーバー情報",
            Content = "プレイヤー数: " .. #players .. "/" .. game.Players.MaxPlayers,
            Duration = 6,

      
