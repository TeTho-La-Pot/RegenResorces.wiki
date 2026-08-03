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

<img width="512" height="360" alt="再生挙動" src="https://github.com/user-attachments/assets/fc33dc5d-1ba1-4c03-a5c4-56b6ea7d4ac7" />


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

再生の制御は **config/RegenResources/RegenPresets** 内にjsonファイルを配置することで機能します。<br><br>
Ver.2.0以降は仕様が変更されており、上記のロケーションに保存された場合は、新規作成や既存ワールドすべてにに設定がコピーされます。<br>
ワールドデータ内の **serverconfig/RegenResources/RegenPresets** に保存することでそのワールドにのみ適応できます。<br>
また、ゲーム内UIを利用して、再生の登録、編集が行えます。<br>
UIを開くには、`/rr settings` `/regenresources settings` のコマンドを実行するか、登録のオーブというクリエイティブ専用アイテムを利用してください。<br>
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

### ゲーム内での編集

コマンドか登録のオーブを使用して編集用UIを開きます。<br>
新規追加で設定を追加するか、設定を選択し編集できます。<br>
編集内容は、手動と変わらないので下記の[書き方](###書き方)を参照して下さい。<br><br>
<img width="512" height="360" alt="UI" src="https://github.com/user-attachments/assets/0c278f20-d593-42b9-bfd1-04f29f4af2dc" />


### 書き方

書き方は主に２つあります。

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
| preset | string | ○ | - | visual名<br> [「visual 一覧」](#visual-一覧)  |
| entries | array | ○ | - | エントリ配列。空でも可。<br>※グループ形式用 |
| delay_tick | long | `tick`と どちらかが必須 | - | tickと性能は同じ。<br>※グループ形式用<br>使用方法 要確認 |
| tick | long | `delay_tick`と どちらかが必須 | - | 再生までの遅延<br> 20tick = 1s |
| targets | string[] | ○ | - | 対象ブロックID / タグ |
| dimensions | string[] | × | 制限なし | ディメンションID |
| dimension_exclusion | bool | × | false | `dimensions`を除外リストとして扱う |
| natural_regen | bool | × | mod config | 自然生成を再生対象にするか<br>configより優先度が高いため、個別で設定可能 |
| template | string | `preset:"custom_preset"`の時のみ必須 | - | template名<br>[「template 一覧」](#template-一覧) |
| textures | object | `preset:"custom_preset"`の時のみ必須 | - | スロット名: スプライトID<br>[「custom_presetの実用例」](#custom_presetの実用例) |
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
<br>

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
<br>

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

<br>
<br>

***

<br>

### ディメンション制御

| **dimensions** | **dimension_exclusion** | **結果** |
| :---: | :---: | :---: |
| 未指定 | - | 全ディメンションで再生 |
| 配列 | false | 配列内のディメンションで再生 |
| 配列 | true | 配列内のディメンション以外で再生 |
| 空配列 | - | 制限なし |
<br>
**例**
```
"dimensions": ["minecraft:the_nether", "minecraft:the_end"],
"dimension_exclusion": true
```
→ ネザーとエンドを除外

<br>
<br>

## その他
### 再生対象判定の仕組み

| **対象** | **デフォルト挙動** | **natural_regen: false** |
| :---: | :---: | :---: |
| 自然生成チャンクのブロック | 再生する（config依存） | 再生しない |
| クリエイティブでプレイヤーが設置 | 常に再生 | 常に再生 |
| 一度再生したブロック | 常に再生 | 常に再生 |
| ピストンやCreateで移動させたブロック | 再生しない | 再生しない |
| クリエイティブ以外で成長させた木<br>（自然成長やサバイバルでの骨粉使用） | 再生しない | 再生しない |
| クリエイティブで成長させた木 | 常に再生 | 常に再生 |
| バージョン変更後の再生可能なブロック | 破壊前なら再生する<br>再生中なら失敗 | 破壊前なら再生する<br>再生中なら失敗 |

<br>

基本的に、クリエイティブ、コマンドで設置したもの以外は再生対象になりません。<br>
configやjsonで自然生成での再生を許可すれば、自然生成したものや育てたものが再生対象になります。<br>
また、ピストンやCreateの絡繰り等で "**動かした場合も再生が無効**" になります。

<br>
<br>

***

<br>

### 再生中のブロックの破壊について

クリエイティブでは再生の可否、再生中にかかわらず撤去することが可能です。<br>
サバイバルでの再生可能ブロックの撤去には専用のツールを使います。<br>
オフハンドに持つことで機能し、スニーク + 右クリックでモードを切り替えられます。<br>

<img width="512" height="360" alt="2026-05-09_09 07 26" src="https://github.com/user-attachments/assets/2e10614e-194f-4c7d-812f-daf9e76b8af8" />

<br>

<img width="512" height="360" alt="撤去ツール" src="https://github.com/user-attachments/assets/08c5add4-818c-4dbb-98ef-cfa5649abc3a" />

<br>
<br>

***

<br>

### エンチャント

バニラに存在するエンチャントでの挙動は確認済みです。<br>
シルクタッチや幸運も問題なく機能します。<br>

<img width="512" height="360" alt="シルクタッチ" src="https://github.com/user-attachments/assets/13fce3ed-4b42-425d-aab4-e5b15cbe6609" />   <img width="512" height="360" alt="幸運" src="https://github.com/user-attachments/assets/f00a69e3-0f0a-4b1d-9c6d-00ee2851c77c" />

<br>
<br>

***

<br>

### 古代の残骸の変更

古代の残骸のプリセットの見た目の都合で、ブロックのまま落ちるのが気になるので古代の欠片を追加して、<br>デフォルトでは獲得量が同数になるようにドロップを置き換えました。<br>
この変更に際して、幸運やシルクタッチが反映されるように変更しました。<br>

もし、この調整が気に入らなければ、configでオフにすることもできます。<br>

<img width="512" height="360" alt="2026-05-09_11 48 59" src="https://github.com/user-attachments/assets/4de06146-16c8-4745-bfd2-5415f79b6e4b" />


<br>
<br>

***

<br>

### 一括破壊について

FTBUlutimineやOreHarvester、VeinMiningに対応しています。<br>

※OreHarvesterに関しては、バグで意図しないタイミングでの一括破壊が行われるため、<br>
　一部挙動を上書きしています。（configで切り替え可）　2026/5/10 現在
<br>

<img width="512" height="360" alt="一括破壊" src="https://github.com/user-attachments/assets/b98b37dc-e766-4eb9-a8ea-da34c7dad9a9" />

<br>
<br>

***

<br>

### その他連携MOD

現状で、マルチブロックや特殊な処理を行っているブロック以外は、全て再生対象に指定可能です。<br>

<br>
<br>
