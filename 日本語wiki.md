# このMODについて
このMODは**Regen_Ore**を1.21.1やNeoForgeへの対処のために１から作り直したリメイクMODです。<br>
主な機能は、資源を再生するようにして、アドベンチャーマップやRPサーバーなどで資源管理をやりやすくするための物です。<br>
プレイヤーが再生について細かく設定することができ、再生する資源が別MODのものでも指定することができます。
<br>
<br>
<br>
# 再生システム
jsonファイルで登録されたブロックが指定された設定で再生するようになります。（後述アリ）<br>
デフォルトではマイクラに実装されている各種鉱石と原木（条件アリ）が登録されています。<br>

例として、石系の鉱石ブロックの挙動を紹介します。<br>

<img width="320" height="240" alt="再生挙動" src="https://github.com/user-attachments/assets/4de4c3e6-3d4a-4f6a-b1e8-dc9a75c7892a" />

<br>
<br>
<br>

# 設定
## config

### -サバイバルでの再生-

`allowNaturalGenerationRegen = true`
 - trueの場合、自然生成されたブロックも再生対象になります。


### -コマンドなどの設置-

`commandLikePlacementEligible = true`
 - trueの場合エンティティに依存しない設置イベントが実行され、コマンドでの設置などでも再生するようになります。

### -古代の残骸のドロップ-

`changeAncientDebrisDrops = true`
 - 古代の残骸のドロップを古代の欠片４つに置き換えます。*1

### -OreHarvesterのバグに対する一時的な対応-

`massBreakBugWorkaround = true`

採掘中にスニークを外した場合でも一括破壊が実行されるバグがあるので、それに対する一時的な対応です。<br>
一括破壊が暴発した場合、再生が実行されません。<br>
trueにするとスニークを途中で解除した場合、一括破壊の挙動を上書きして強制的に停止します。<br>
バグ修正後はコンフィグを削除予定です。

　

## 再生の登録
### jsonの構成

再生の制御は **config/RegenResources/RegenPresets** 内にjsonファイルを配置することで機能します。<br>
読み込みに失敗したものはスルーされ、読み込めたものだけ実行されます。<br>
読み込みは、再起動 か /reload で読み込めます。<br>
デフォルトでは、バニラブロックを再生対象に指定したものが中心に生成されます。<br>

* stone_preset.json - 石系鉱石用
* deepslate_preset.json - 深層系鉱石用
* nether_preset.json - ネザー系鉱石用
* debris_preset.json - 古代の残骸用
* end_preset.json - エンド鉱石用（現在未使用）
* stripped_log_preset.json - 原木用（#minecraft:logsのタグが付与されたブロック全般が対象）

<br>

### 描き方

描き方は主に２つあります。

* フラット形式 - 単一ルール
* グループ形式 - 共通プリセット + リスト

１つのルールを適応するならフラット。同じプリセットで、複数のルールを追加するならグループを選択しましょう。

<br>
<br>

***

<br>

### フィールド

設定用に用意されているフィールド一覧
| **キー** | **型** | **必須** | **デフォルト** | **説明** |
| :---: | :---: | :---: | :---: | :---: |
| preset | string | ○ | - | visual名<br>下記 [「visual 一覧」](#visual-一覧) 参照 |
| entries | array | ○ | - | エントリ配列。空でも可。<br>※グループ形式用 |
| delay_tick | long | `tick`と どちらかが必須 | - | tickと性能は同じ。<br>※グループ形式用<br>使用方法 要確認 |
| tick | long | `delay_tick`と どちらかが必須 | - | 再生までの遅延<br> 20tick = 1s |
| targets | string[] | ○ | - | 対象ブロックID / タグ |
| dimensions | string[] | × | 制限なし | ディメンションID |
| dimension_exclusion | bool | × | false | `dimensions`を除外リストとして扱う |
| natural_regen | bool | × | mod config | 自然生成を再生対象にするか<br>configより優先度が高いため、個別で設定可能 |
| template | string | `preset:"custom_preset"`の時のみ必須 | - | template名<br>下記[「template 一覧」](#template 一覧)参照 |
| textures | object | `preset:"custom_preset"`の時のみ必須 | - | スロット名: スプライトID<br>下記「custom_presetについて」参照 |
| mining_sample | string | × | minecraft:stone | 採掘判定ブロック<br>再生中の資源が指定したブロックの<br>適正ツール、採掘速度を参照します。 |

<br>

**グループ形式の例**
```
{
  "preset": "stone_preset",
  "entries": [
    {
      "tick": 200,
      "targets": ["minecraft:coal_ore", "minecraft:iron_ore"]
    },
    {
      "tick": 6000,
      "targets": ["minecraft:diamond_ore"],
      "dimensions": ["minecraft:overworld"]
    }
  ]
}
```
石系プリセットを使い石炭鉱石と鉄鉱石を10秒で再生。<br>
ダイヤモンド鉱石をオーバーワールド限定の300秒で再生させようとしている物です。
<br>
<br>

**フラット形式の例**
```
{
  "visual": "stone_preset",
  "delay_ticks": 200,
  "targets": ["minecraft:coal_ore", "minecraft:iron_ore"],
  "dimensions": ["minecraft:overworld"]
}
```
石系プリセットを使い石炭鉱石と鉄鉱石をオーバーワールド限定の10秒で再生させようとしている物です。

<br>
<br>

***

<br>

### `tick`と`delay_tick`の使用方法

jsonを編集する際は`tick`と`delay_tick`の使用方法に注意してください。

まず、`delay_tick`ですが、グループ形式専用のフィールドです。<br>
`entries`の外に記入します。`entries`内に`tick`がない場合に適応されます。<br>
`tick`がある場合そちらが優先されます。<br>
<br>

**使用例**
```
{
  "preset": "stone_preset",
  "delay_ticks": 200,
  "entries": [
    {
      "tick": 400,
      "targets": ["minecraft:sandstone"]
    },
    {
      "targets": ["minecraft:red_sandstone"]
    }
  ]
}
```
この場合、砂岩は`entries`内に`tick`の表記があるため、`"tick": 400`が適応されます。<br>
赤い砂岩は表記がないため、`"delay_tick": 200`が適応されます。

<br>
<br>


***

<br>

### visual 一覧

| **preset値** | **見た目** | **採掘判定** | **用途・備考** |
| :---: | :---: | :---: | :---: |
| stone_preset | 石ベース | 石 | 石鉱石プリセット |
| deepslate_preset | 深層ベース | 深層岩 | 深層鉱石プリセット |
| nether_preset | ネザーラックベース | ネザーラック | ネザー鉱石プリセット |
| debris_preset | 古代の残骸ベース | 古代の残骸 | 古代の残骸プリセット |
| stripped_log_preset | 対象の原木の樹皮をはいだ見た目 + 傷<br>原木のテクスチャは自動適応 | 対象原木 | 原木プリセット(#minecraft:logs) |
| custom_preset | `template` + `textures` | `mining_sample`で指定 | プレイヤー定義の自由プリセット |
| mimic | 元のブロックのテクスチャを擬態 | - | 高度な用途 |

推奨　:　`_preset`を抜いて記入しても動きますが、安全性のためつけてご利用ください。

<br>
<br>


***

<br>

### template 一覧

| **template値** | **見た目** | **スロット名(`texture`のキー)** |
| :---: | :---: | :---: |
| cube_all | 全６面同じ | `all` |
| cube_column | 上下１種、側面１種<br>（縦置き原木型） | `end` , `side` |
| cube_bottom_top | 上、側面、下の３面別<br>（古代の残骸型） | `top` , `side` , `bottom` |
| cube | ６面個別指定 | `up` , `down` , `north` , `south` , `east` , `west` |

※ 原則、各テンプレートのスロットは全て埋めてください。

<br>
<br>

***

<br>

### custom_presetの実用例

**例１ : 鉄ブロック見た目で土が再生**
```
{
  "preset": "custom_preset",
  "entries": [
    {
      "tick": 60,
      "natural_regen": false,
      "targets": ["minecraft:dirt"],
      "template": "cube_all",
      "textures": { "all": "minecraft:block/iron_block" },
      "mining_sample": "minecraft:iron_block"
    }
  ]
}
```

**例２ : 原木型（縦置き）で丸石が再生**
```
{
  "preset": "custom_preset",
  "entries": [
    {
      "tick": 200,
      "targets": ["minecraft:cobblestone"],
      "template": "cube_column",
      "textures": {
        "end": "minecraft:block/oak_log_top",
        "side": "minecraft:block/oak_log"
      },
      "mining_sample": "minecraft:oak_log"
    }
  ]
}
```

**例３ : ６面個別指定**
```
{
  "preset": "custom_preset",
  "entries": [
    {
      "tick": 100,
      "targets": ["minecraft:gravel"],
      "template": "cube",
      "textures": {
        "up":    "minecraft:block/jukebox_top",
        "down":  "minecraft:block/note_block",
        "north": "minecraft:block/jukebox_side",
        "south": "minecraft:block/jukebox_side",
        "east":  "minecraft:block/jukebox_side",
        "west":  "minecraft:block/jukebox_side"
      },
      "mining_sample": "minecraft:gravel"
    }
  ]
}
```