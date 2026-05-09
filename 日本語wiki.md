# このMODについて
このMODは**Regen_Ore**を1.21.1やNeoForgeへの対処のために１から作り直したリメイクMODです。

主な機能は、資源を再生するようにして、アドベンチャーマップやRPサーバーなどで資源管理をやりやすくするための物です。

プレイヤーが再生について細かく設定することができ、再生する資源が別MODのものでも指定することができます。

<br>

# 再生システム
jsonファイルで登録されたブロックが指定された設定で再生するようになります。（後述アリ）

デフォルトではマイクラに実装されている各種鉱石と原木（条件アリ）が登録されています。

例として、石系の鉱石ブロックの挙動を紹介します。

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

再生の制御は **config/RegenResources/RegenPresets** 内にjsonファイルを配置することで機能します。

読み込みに失敗したものはスルーされ、読み込めたものだけ実行されます。

読み込みは、再起動 か /reload で読み込めます。

デフォルトでは、バニラブロックを再生対象に指定したものが中心に生成されます。

* stone_preset.json - 石系鉱石用
* deepslate_preset.json - 深層系鉱石用
* nether_preset.json - ネザー系鉱石用
* debris_preset.json - 古代の残骸用
* end_preset.json - エンド鉱石用（現在未使用）
* stripped_log_preset.json - 原木用（#minecraft:logのタグが付与されたブロック全般が対象）

<br>

### 描き方

描き方は主に２つあります。

* フラット形式 - 単一ルール
* グループ形式 - 共通プリセット + リスト

１つのルールを適応するならフラット。同じプリセットで、複数のルールを追加するならグループを選択しましょう。

***

### フィールド

設定用に用意されているフィールド一覧
| キー | 型 | 必須 | デフォルト | 説明 |
| :---: | :---: | :---: | :---: | :---: |
| preset | string | ○ | - | visual名。下記「visual 一覧参照」 |
| entries | array | ○ | - | エントリ配列。空でも可。<br>※グループ形式用 |
| delay_tick | long | `tick`と どちらかが必須 | - | tickと性能は同じ。詳細<br>※グループ形式用 |
| tick | long | `delay_tick`と どちらかが必須 | - | 再生までの遅延<br> 20tick = 1s |
| targets | string[] | ○ | 対象ブロックID<br>タグでも可 |  |
| dimensions | string[] | × | 制限なし | ディメンションID |
| dimension_exclusion | bool | × | false | `dimensions`を除外リストとして扱う |