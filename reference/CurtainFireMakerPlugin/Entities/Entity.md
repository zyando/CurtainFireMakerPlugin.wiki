三次元空間上に存在するオブジェクトの基幹クラス。

## 構文

```csharp
public　abstract class Entity
```

## プロパティ

名前 | 型 | 説明
-----|---|-----
LocalMat  | [Matrix4](Matrix4)  | ローカル座標系の変換行列を取得、設定する
Pos  | [Vector3](Vector3)  | ローカル座標系の座標を取得、設定する
Rot  | [Quaternion](Quaternion)  |  ローカル座標系の回転を取得、設定する
Velocity  | [Vector3](Vector3)  |  1フレームの移動量を設定、取得する
Upward  | [Vector3](Vector3)  | 上方向を表すベクトルを設定、取得する
WorldMat  | [Matrix4](Matrix4)  | ワールド座標系の変換行列を取得する  
WorldPos  | [Vector3](Vector3)  | ワールド座標系の座標を取得する  
WorldRot  | [Quaternion](Quaternion)  |  ワールド座標系の回転を取得する  
ParentEntity  | Entity  | 親エンティティを取得する  
FrameCount  | int  | ワールドに配置されてから経過したフレームを取得する  
LivingLimit  | int  | ワールドから取り除かれるまでのフレームを取得、設定する  
SpawnFrameNo  | int  | ワールドに配置されたフレームを取得する  
DeathFrameNo  | int  | ワールドから取り除かれたフレームを取得する  
DiedDecision  | Func<Entity, bool>  | 死亡判定を取得、設定する
IsDeath  | bool  | ワールドから取り除かれたかを取得する  
IsSpawned  | bool  | ワールドに配置されたかを取得する
World  | World  |  Worldを取得する
EntityId  | int  | 一意なIdを取得する  

## コンストラクタ

* ### Entity(World, Entity)

型 | 説明
-----|-----
World  | World
Entity  |  親エンティティ。デフォルト引数はnull

## メソッド

* ### OnSpawn()
Worldに配置する

* ### \__call__()
OnSpawnに同じ。Pythonの特殊メソッド用

* ### OnDeath()
Worldから取り除く

* ### SetMotionInterpolationCurve([Vector2](Vector2), [Vector2](Vector2), int)
モーション補間曲線を設定する

型 | 説明
-----|-----
[Vector2](Vector2)  | 三次ベジェ曲線の制御点
[Vector2](Vector2)  | 三次ベジェ曲線の制御点
int  | 補間するフレーム数  

* ### AddTask(PythonFunction, int, int, int)
タスクを追加する。  
Pythonから通常の関数を渡せばPythonFunctionに変換されるので特に気にしなくていい

型 | 説明
-----|-----
PythonFunction  | 実行するタスク  
int  | 実行する間隔  
int  | 実行する回数  
int  | 待機フレーム数  