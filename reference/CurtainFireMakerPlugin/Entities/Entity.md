三次元空間上に存在するオブジェクトの基幹クラス。

## プロパティ

名前 | 型 | 説明
-----|---|-----
LocalMat  | Matrix4  | ローカル座標系の変換行列を取得、設定する
Pos  | Vector3  | ローカル座標系の座標を取得、設定する
Rot  | Quaternion  |  ローカル座標系の回転を取得、設定する
Velocity  | Vector3  |  1フレームの移動量を設定、取得する
Upward  | Vector3  | 上方向を表すベクトルを設定、取得する
WorldMat  | Matrix4  | ワールド座標系の変換行列を取得する  
WorldPos  | Vector3  | ワールド座標系の座標を取得する  
WorldRot  | Quaternion  |  ワールド座標系の回転を取得する  
ParentEntity  | Entity  | 親エンティティを取得、設定する  
FrameCount  | int  | OnSpawnが呼ばれてから経過したフレームを取得する  
LivingLimit  | int  | 寿命フレームを取得、設定する  
SpawnFrameNo  | int  | OnSpawnが呼ばれたフレームを取得する  
DeathFrameNo  | int  | OnDeathが呼ばれたフレームを取得する  
DiedDecision  | Func  | 死亡判定を取得、設定する
IsDeath  | bool  | OnDeathが呼ばれたかを取得する  
IsSpawned  | bool  | OnSpawnが 呼ばれたかを取得する
MotionInterpolation  | MotionInterpolation  |  モーション補間曲線を取得する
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

* ### SetMotionInterpolationCurve(Vector2, Vector2, int)
モーション補間曲線を設定する

型 | 説明
-----|-----
Vector2  | 三次ベジェ曲線の制御点
Vector2  | 三次ベジェ曲線の制御点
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

## 使用例
正直あまり使わない。  
この例ではスコープ外の変数を変更するために使ってるが、  Python3ののlocalがあればこんなことはしていない。
```python
entity = Entity(world)
entity.Pos = Vector3.UnitZ
entity.Rot = Quaternion.RotationAxis(Vector3.UnitY, RAD * 10)

def shot_func():
	shot = EntityShot(world, "S", 0xA00000)
	shot.Velocity = entity.Pos * 2.0
	shot()

	entity.Pos = entity.Pos * entity.Rot
entity.AddTask(shot_func, 30, 10, 0)
entity()
```
<br></br>
おまけPython3だった場合  （これで合ってる？）

```python
pos = Vector3.UnitZ

def shot_func(rot = Quaternion.RotationAxis(Vector3.UnitY, RAD * 10)):
	local pos
	shot = EntityShot(world, "S", 0xA00000)
	shot.Velocity = pos * 2.0
	shot()
	pos = pos * entity.Rot
world.AddTask(shot_func, 30, 10, 0)
```