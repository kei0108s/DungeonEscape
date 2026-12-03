# Dungeon Escape

## 01. 作品概要

『Dungeon Escape』は、ダンジョン内に設置されたギミックを解きながら出口を目指す、3D脱出ゲームです。

Unreal EngineにおけるC++の学習を目的として、C++の講座を参考に個人で制作しました。

アイテムの取得・設置・回収、踏みスイッチの判定、オブジェクトの移動制御など、ゲーム進行に必要な処理をC++で実装しました。

### ゲームのダウンロード

[Windows版をダウンロード（GitHub Releases）](https://github.com/kei0108s/DungeonEscape/releases/latest)

### ゲームプレイ動画

以下の画像をクリックすると、YouTubeでプレイ動画をご覧いただけます。

<a href="https://www.youtube.com/watch?v=T68WnlSKDto">
  <img src="https://img.youtube.com/vi/T68WnlSKDto/hqdefault.jpg" width="480" alt="Dungeon Escape プレイ動画">
</a>

## 02. 開発環境

| 項目 | 内容 |
|---|---|
| 作品名 | Dungeon Escape |
| ジャンル | 3D脱出ゲーム |
| 制作時間 | 約24時間 |
| 制作人数 | 1名（個人制作） |
| 使用エンジン | Unreal Engine 5.5.4（制作開始時）／5.6（現在） |
| 使用言語 | C++ |
| 制作目的 | C++によるゲームロジックの実装と学習 |

## 03. 主な実装機能

### プレイヤー・アイテム制御

- Actor Tagによる操作対象の識別
- 配列による所持アイテムの管理
- アイテムの取得・設置・回収
- アイテム名による設置可否の判定

### ギミック制御

- アイテムの設置状態とギミックの連動
- 踏みスイッチのOverlap判定
- 複数の発動対象を考慮したスイッチの状態管理
- オブジェクトの移動・初期位置への復帰

### 設計・開発支援

- クラス・コンポーネントによる役割分担
- ギミック処理の再利用
- エディタ上でのパラメータ設定
- デバッグ描画・ログによる動作確認

## 04. 主な実装内容・設計意図・課題と解決方法

### 04-1. コンポーネントの役割分担と再利用

#### ギミック制御の構成図

```mermaid
flowchart TD
    A["アイテムの設置・回収"]
    B["踏みスイッチ"]
    C["ALock<br/>設置状態・メッシュの表示管理"]
    D["UTriggerComponent<br/>発動・解除判定と動作指示"]
    E["UMover<br/>アクターの移動制御"]
    F["鉄格子・壁の移動／復帰"]

    A -->|"SetIsKeyPlaced()"| C
    B -->|"Overlapイベント"| D
    C -->|"Trigger()"| D
    D -->|"SetShouldMove()"| E
    E --> F
```

#### 各クラス・コンポーネントの役割

| クラス・コンポーネント | 主な役割 |
|---|---|
| ALock | アイテムの設置状態の管理とトリガーの呼び出し |
| UTriggerComponent | 発動・解除判定とMoverへの動作指示 |
| UMover | アクターの移動・初期位置への復帰 |

#### 各クラス・コンポーネントの連携

TriggerComponentでは、エディタ上で指定したMoverActorからFindComponentByClassを使用してMoverを取得します。

アイテムの設置・回収時にはLockからTrigger関数を呼び出し、踏みスイッチではOverlapイベントによる判定結果をもとにTrigger関数を呼び出します。

TriggerComponentからMoverへ動作状態を伝え、鉄格子や壁の移動・復帰を制御します。

#### 設計上の課題

アイテムの設置や踏みスイッチなど、異なる発動条件を持つギミックごとにオブジェクトの移動処理を実装すると、共通する処理が重複してしまいます。

#### 対応方法・設計意図

ギミックの発動条件と動作処理を分離し、Lock・TriggerComponent・Moverに役割を分けて実装しました。

発動条件と移動処理を分離することで、処理の重複を抑え、異なるギミックにも共通の移動処理を利用できる構成にしました。

また、各クラス・コンポーネントの役割を明確にすることで、個別の処理を修正する際に、ほかの処理への影響を抑えられる構成にしました。

#### 実装箇所

| 項目 | 内容 |
|---|---|
| 使用技術 | C++、Actor Component、FindComponentByClass |
| 関連ファイル | [Lock.cpp](./Source/DungeonEscape/Lock.cpp)、[TriggerComponent.cpp](./Source/DungeonEscape/TriggerComponent.cpp)、[Mover.cpp](./Source/DungeonEscape/Mover.cpp) |
| 関数名 | `SetIsKeyPlaced`、`Trigger`、`SetShouldMove` |

### 04-2. アイテムの取得・設置・回収

#### 実装内容

取得可能なアイテムをACollectableItemクラスで管理し、アイテム名をItemNameとして保持する構成にしました。

アイテム取得時には、ItemNameをプレイヤーの`TArray<FString>` 型の配列に追加し、取得したアクターを削除します。

アイテム設置時には、台座が要求するKeyItemNameと所持アイテムを照合し、一致するアイテムが存在する場合のみ設置処理を実行します。

設置したアイテムを回収する際には、アイテム名を配列に戻し、台座の設置状態を解除します。

#### 設計意図

所持アイテムをアイテム名で管理し、台座が要求するアイテム名と照合することで、同じ取得・設置処理を異なるアイテムに利用できる構成にしました。

また、アイテム名と台座が要求するアイテム名をエディタ上で設定できるようにすることで、アイテムごとに判定処理を作り直す必要がない構成にしました。

#### 実装箇所

| 項目 | 内容 |
|---|---|
| 使用技術 | C++、TArray、FString |
| ファイル | [DungeonEscapeCharacter.cpp](./Source/DungeonEscape/DungeonEscapeCharacter.cpp) |
| 関連ファイル | [CollectableItem.h](./Source/DungeonEscape/CollectableItem.h)、[CollectableItem.cpp](./Source/DungeonEscape/CollectableItem.cpp)、[Lock.h](./Source/DungeonEscape/Lock.h) |
| 関数名 | `Interact` |
| 管理変数 | `ItemList`、`ItemName`、`KeyItemName` |

### 04-3. アイテムの設置状態とギミックの連動

#### 実装内容

ALockクラスでアイテムの設置状態を管理し、SetIsKeyPlaced関数を通して設置状態を更新する処理を実装しました。

設置状態の更新に合わせて、TriggerComponentに動作を指示し、設置されたアイテムのStatic Meshの表示・非表示を切り替えています。

アイテムを設置するとギミックが動作し、回収するとギミックの解除処理が実行される構成にしました。

#### 設計意図

アイテムの設置状態、見た目の更新、ギミックへの動作指示を一つの関数で管理することで、それぞれの状態をまとめて更新できる構成にしました。

プレイヤー側では設置可否を判定し、台座側では設置後の状態を管理するように役割を分離しています。

#### 実装箇所

| 項目 | 内容 |
|---|---|
| 使用技術 | C++、Static Mesh Component |
| ファイル | [Lock.cpp](./Source/DungeonEscape/Lock.cpp) |
| 関連ファイル | [Lock.h](./Source/DungeonEscape/Lock.h) |
| 関数名 | `SetIsKeyPlaced`、`GetIsKeyPlaced` |
| 管理変数 | `IsKeyPlaced` |

### 04-4. 踏みスイッチの発動・解除判定

#### 実装内容

UBoxComponentを継承したUTriggerComponentを作成し、Overlapイベントによる踏みスイッチの発動・解除判定を実装しました。

PressurePlateActivatorタグを持つアクターが判定範囲に入った場合に、ギミックを発動します。

#### 設計上の課題

複数の発動対象がスイッチの判定範囲に存在する場合、いずれか一つの対象が離れただけでスイッチを解除すると、ほかの対象が残っていてもギミックが停止してしまいます。

#### 対応方法

判定範囲内に存在する発動対象の数をカウントし、Overlapの開始時に加算、終了時に減算する処理を実装しました。

発動対象のカウントが0になった場合のみギミックを解除することで、複数の発動対象が存在する場合にも対応できる構成にしました。

#### 実装箇所

| 項目 | 内容 |
|---|---|
| 使用技術 | C++、Box Component、Overlapイベント |
| ファイル | [TriggerComponent.cpp](./Source/DungeonEscape/TriggerComponent.cpp) |
| 関連ファイル | [TriggerComponent.h](./Source/DungeonEscape/TriggerComponent.h) |
| 関数名 | `OnOverlapBegin`、`OnOverlapEnd`、`Trigger` |
| 管理変数 | `ActiovatorCount`、`IsTriggered` |

### 04-5. オブジェクトの移動制御

#### 実装内容

UActorComponentを継承したUMoverを作成し、アクターの移動を制御する処理を実装しました。

ゲーム開始時にアクターの初期位置を保存し、SetShouldMove関数で動作状態を切り替えます。

移動距離と移動時間から移動速度を算出し、VInterpConstantToを使用して、毎フレーム一定速度で目標位置に近づけています。

ギミックの解除時には、初期位置を目標位置とすることで、元の位置に戻る処理を実装しました。

#### 設計意図

オブジェクトの移動処理をActor Componentとして独立させることで、壁や鉄格子など、異なるアクターに共通の移動処理を利用できる構成にしました。

また、移動方向・距離・時間をエディタ上で設定できるようにすることで、ギミックごとの動作を個別に調整できるようにしました。

#### 実装箇所

| 項目 | 内容 |
|---|---|
| 使用技術 | C++、Actor Component、VInterpConstantTo |
| ファイル | [Mover.cpp](./Source/DungeonEscape/Mover.cpp) |
| 関連ファイル | [Mover.h](./Source/DungeonEscape/Mover.h) |
| 関数名 | `BeginPlay`、`TickComponent`、`SetShouldMove` |
| 設定変数 | `MoveOffset`、`MoveTime` |

### 04-6. デバッグ描画とログによる動作確認

#### 実装内容

開発中はDrawDebugLineとDrawDebugSphereを使用し、インタラクションの判定方向と判定範囲を可視化して動作確認を行いました。

また、UE_LOGを使用して、アイテムの所持状況やMoverの取得結果、インタラクション対象が検出されなかった場合の状態を確認できるようにしました。

提出版では、ゲームプレイ中に不要なデバッグ描画が表示されないように、描画処理を無効化しています。

#### 設計意図

画面上からは確認しにくい判定処理やクラス間の連携状況を、デバッグ描画とログによって確認できる構成にしました。

#### 実装箇所

| 項目 | 内容 |
|---|---|
| 使用技術 | C++、DrawDebugLine、DrawDebugSphere、UE_LOG |
| ファイル | [DungeonEscapeCharacter.cpp](./Source/DungeonEscape/DungeonEscapeCharacter.cpp) |
| 関連ファイル | [TriggerComponent.cpp](./Source/DungeonEscape/TriggerComponent.cpp) |
| 関数名 | `Interact`、`BeginPlay`、`Trigger` |

## 05. ソースコード

[C++ソースコード一覧](./Source/DungeonEscape)

### 主な実装ファイル

| ファイル | 実装内容 |
|---|---|
| [DungeonEscapeCharacter.cpp](./Source/DungeonEscape/DungeonEscapeCharacter.cpp) | アイテムの取得・設置・回収 |
| [CollectableItem.cpp](./Source/DungeonEscape/CollectableItem.cpp) | 取得可能なアイテムの管理 |
| [Lock.cpp](./Source/DungeonEscape/Lock.cpp) | アイテムの設置状態とギミックの連動 |
| [TriggerComponent.cpp](./Source/DungeonEscape/TriggerComponent.cpp) | ギミックの発動・解除判定 |
| [Mover.cpp](./Source/DungeonEscape/Mover.cpp) | オブジェクトの移動・初期位置への復帰 |

## 06. ゲームの起動方法

1. [GitHub Releases](https://github.com/kei0108s/DungeonEscape/releases/latest)からWindows版のZIPファイルをダウンロードしてください。
2. ZIPファイルを展開してください。
3. 展開したフォルダ内のDungeonEscape.exeを起動してください。

## 07. 操作方法

| 操作 | キー |
|---|---|
| 移動 | W / A / S / D |
| ジャンプ | Space |
| アイテムの取得・設置・回収 | 左クリック |

## 08. クリアまでのルート

ダンジョン内を探索し、アイテムやギミックを利用して進行に必要な仕掛けを解除しながら出口を目指します。

### 具体的な攻略手順

1. スタート地点から正面にある、白くライトアップされたスイッチを踏み続ける。
2. 左側の鉄格子が下りるので、急いで白くライトアップされた銅像を取得する。
3. 最初の部屋を出て、左側にある白くライトアップされた台座に銅像を設置する。
4. 奥へ進み、黄色くライトアップされた銅像を取得する。
5. 一つ前の部屋に戻り、黄色くライトアップされた台座に銅像を設置する。
6. 奥の壁が移動するので、外に出るとクリア。

## 09. ポートフォリオ

その他の制作作品や技術検証については、以下のポートフォリオに掲載しています。

https://2350sg0031.weebly.com/
