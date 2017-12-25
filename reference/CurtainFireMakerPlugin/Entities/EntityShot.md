## 構文
```csharp 
public class EntityShot : EntityShotBase
```
</br>

## プロパティ

| 型 | 名前 | get | set | 説明 | 
|---|---|:--:|:--:|---|
| ShotProperty | Property | 〇 | | 弾のプロパティ |
| ShotModelData | ModelData | 〇 | | 弾のモデル情報 |
| IMotionRecorder | MotionRecorder | 〇 | 〇 | キーフレームの記録方法 |
| IRecording | Recording | 〇 | 〇 | キーフレームの記録方法 |
| int | RecordedFrameTime | 〇 | 〇 | 登録するキーフレームのフレーム番号
| Vector3 | Velocity | 〇 | 〇 | 移動量 |
| Vector3 | LookAtVec | 〇 | 〇 | 視線方向 |
| Vector3 | Upward | 〇 | 〇 | 上方向 |
| Vector3 | Pos | 〇 | 〇 | ローカル座標系の座標 |
| Quaternion | Rot | 〇 | 〇 | ローカル座標系の傾き |
| Matrix4 | LocalMat | 〇 | 〇 | ローカル座標系の行列 |
| Vector3 | WorldPos | 〇 | | ワールド座標系の座標 |
| Quaternion | WorldRot | 〇 | | ワールド座標系の傾き |
| Matrix4 | WorldMat | 〇 | | ワールド座標系の行列 |
| Entity | ParentEntity | 〇 | | 親エンティティ |
| int | FrameCount | 〇 | | 配置されてから経過したフレーム数 |
| int | LivingLimit | 〇 | 〇 | 寿命 |
| int | SpawnFrameNo | 〇 | | 配置された時のフレーム |
| int | DeathFrameNo | 〇 | | 削除された時のフレーム |
| Func<Entity, bool> | DiedDecision  | 〇 | 〇 | 死亡判定 |
| bool | IsSpawned | 〇 | | 配置されたか否か
| bool | IsDeath | 〇 | | 削除されたか否か |
| World | World | 〇 | | 所属しているワールド |
| int | EntityId | 〇 | | 連番で割り当てられる整数 |

</br>

## コンストラクタ

* ### EntityShot(World, ShotProperty, EntityShot)
  
| 型 | デフォルト | 説明 |
|:---:|---|---|
| World| | 所属するワールド |
| ShotProperty | | 弾のプロパティ |
| EntityShot | null | 親エンティティ

* ### EntityShot(World, ShotType, int, EntityShot)
  
| 型 | デフォルト | 説明 |
|:---:|---|---|
| World| | 所属するワールド |
| ShotType | | 弾の種類 |
| int | | 弾の色を24bitRGBで指定する
| EntityShot | null | 親エンティティ

* ### EntityShot(World, ShotType, int, short, EntityShot)
  
| 型 | デフォルト | 説明 |
|:---:|---|---|
| World| | 所属するワールド |
| ShotType | | 弾の種類 |
| int | | 弾の色を24bitRGBで指定する
| short | | 弾のグループのbitフラグ
| EntityShot | null | 親エンティティ

</br>

## メソッド

* ### void OnSpawn()
  ワールドに配置する

* ### void \_\_call__()
  Pythonの特殊メソッド。OnSpawnと同義
 
* ### void OnDeath()
  ワールドから削除する

* ### void AddTask(PythonFunction, int, int, int, bool)
  一定間隔でPythonFunctionを実行するタスクを追加する
  
  | 型 | デフォルト | 説明 |
  |---|---|---|
  | PythonFunction | | 実行する関数. Pythonから関数を渡すとこの型になる|
  | int | | 実行する間隔 |
  | int | | 実行する回数 |
  | int | |  待機時間 |
  | bool | false | PythonFunctionを実行する際にTaskを引数に渡すか否か | 

* ### void SetMotionInterpolationCurve(Vector2, Vector2, int, bool)
  モーション補間曲線を適用する  

  | 型 | デフォルト | 説明 |
  |---|---|---|
  | Vector2 | | ベジェ曲線の制御点１ |
  | Vector2 | | ベジェ曲線の制御点２ |
  | int | | モーション補間曲線を適用するフレーム数 |
  | bool | true | モーション補間曲線の終端と移動量を同期させるか否か |

* ### PmxMorphData CreateVertexMorph(Func<Vector3, Vector3>)
  頂点モーフを作成する

  | 型 | デフォルト | 説明 |
  |---|---|---|
  | Func<Vector3, Vector3> | | 頂点の座標を引数に取り、オフセット量を返す関数 |