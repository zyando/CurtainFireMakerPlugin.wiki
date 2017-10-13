三次元空間上に存在するオブジェクトの基幹クラス。

### プロパティ

名前 | 型 | 説明
-----|---|-----
LocalMat  | Matrix4  | ローカル座標系の変換行列を取得、設定する
Pos  | Vector3  | ローカル座標系の座標を取得、設定する
Rot  | Quaternion  |  ローカル座標系の回転を取得、設定する
Velocity  | Vector3  |  1フレームの移動量を設定、取得する
Upward  | Vector3  | 上方向を表すベクトルを設定、取得する
  |   |  
WorldMat  | Matrix4  | ワールド座標系の変換行列を取得する  
WorldPos  | Vector3  | ワールド座標系の座標を取得する  
WorldRot  | Quaternion  |  ワールド座標系の回転を取得する  
  |   |  
ParentEntity  | Entity  | 親エンティティを取得、設定する  
  |   |  
FrameCount  | int  | OnSpawnが呼ばれてから経過したフレームを取得する  
LivingLimit  | int  | 寿命フレームを取得、設定する  
SpawnFrameNo  | int  | OnSpawnが呼ばれたフレームを取得する  
DeathFrameNo  | int  | OnDeathが呼ばれたフレームを取得する  
  |   |  
DiedDecision  | Func  | 死亡判定を取得、設定する
  |   |  
IsDeath  | bool  | OnDeathが呼ばれたかを取得する  
IsSpawned  | bool  | OnSpawnが 呼ばれたかを取得する
  |   |  
MotionInterpolation  | MotionInterpolation  |  モーション補間曲線を取得する
  |   |  
World  | World  |  Worldを取得する
  |   |  
EntityId  | int  | 一意なIdを取得する  
