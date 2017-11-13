## 構文

```csharp
public class EntityShot : Entity
```
<br/>

## プロパティ

* ### Entityから継承されたプロパティ
  
名前 | 型 | 説明
-----|---|--------------
LocalMat  | Matrix4  | ローカル座標系の変換行列を取得、設定する
WorldMat  | Matrix4  | ワールド座標系の変換行列を取得する  
WorldPos  | Vector3  | ワールド座標系の座標を取得する  
WorldRot  | Quaternion  |  ワールド座標系の回転を取得する  
ParentEntity  | Entity  | 親エンティティを取得する  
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

* ### Entityからオーバーライドされたプロパティ

名前 | 型 | 説明
-----|---|------------
Pos  | Vector3  | ローカル座標系の座標を取得、設定する。<br/>値の更新を監視する。
Rot  | Quaternion  |  ローカル座標系の回転を取得、設定する。<br/>値の更新を監視する。
Velocity  | Vector3  |  1フレームの移動量を設定、取得する。<br/>値の更新を監視する。
Upward  | Vector3  | 上方向を表すベクトルを設定、取得する。<br/>値の更新を監視する。

* ### 新たに実装されたプロパティ
  
名前 | 型 | 説明
-----|---|-----------------
ModelData | ShotModelData | モデルデータを取得する。
RootBone | PmxBoneData | ルートボーンを取得する。
MaterialMorph | PmxMorphData | マテリアルモーフを取得する。
ShouldRecord | Func<EntityShot, bool> | ボーンキーフレームを登録する条件を設定、取得する。<br/>初期値はEntityShot.RecordType.Velocity
GetRecordedPos | Func<EntityShot, Vector3> | ボーンキーフレームに登録する座標を返す関数。<br/>初期値はPosをそのまま返す。
GetRecordedRot | Func<EntityShot, Quaternion> | ボーンキーフレームに登録する傾きを返す関数。<br/>初期値は`Rot * (Quaternion)Matrix3.LookAt(Velocity, Upward)`
## コンストラクタ

* ### EntityShot(World, string, int, EntityShot)
  
型 | 説明
---|-----
World | ワールド
string | 弾の種類の名前。[ShotType](ShotType)参照。
int | 24bitのRGB
EntityShot | 親エンティティ、デフォルト引数はnull

* ### EntityShot(World, ShotProperty, EntityShot)
  
型 | 説明
---|----------
World | ワールド
ShotProperty | 弾のプロパティ
EntityShot | 親エンティティ、デフォルト引数はnull

## メソッド

* ### AddBoneKeyFrame()
  RootBoneにキーフレームを登録する。

* ### AddBoneKeyFrame(PmxBoneData, Vector3, Quaternion, CubicBezierCurve)
  引数のボーンにキーフレームを登録する。

型 | 説明
---|----------
PmxBoneData | キーフレームを登録するボーン
Vector3 | キーフレームに登録する座標
Quaternion | キーフレームに登録する傾き
CubicBezierCurve | モーション補間曲線

* ### AddMorphKeyFrame(PmxMorphData, int, float)
  引数のモーフにキーフレームを登録する

型 | 説明
---|-------------
PmxMorphData | キーフレームを登録するモーフ
int | 現在のフレーム数からのオフセット
float | モーフウェイト。0 ~ 1の範囲。

* ### PmxMorphData CreateVertexMorph(string, Func<Vector3, Vector3>)
  頂点モーフを作成する

型 | 説明
---|------------
string | 生成する頂点モーフ名。適当に`"MO_" + MaterialMorph.MorphName`とか
Func<Vector3, Vector3> | 頂点の座標が渡され、頂点モーフのオフセット量を返す。<br/>`lambda v: v * 2`なら三倍の大きさになる（1 + 2なので）