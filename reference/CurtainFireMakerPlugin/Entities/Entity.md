## 構文
```csharp 
public class Entity
```
</br>

## プロパティ

| 型 | 名前 | get | set | 説明 |
| -- | ---- | :--: | :--: | --- |
| Vector3 | Pos | 〇 | 〇 | ローカル座標系の座標
| Quaternion | Rot | 〇 | 〇 | ローカル座標系の傾き
| Matrix4 | LocalMat | 〇 | 〇 | ローカル座標系の行列
| Vector3 | WorldPos | 〇 | | ワールド座標系の座標
| Quaternion | WorldRot | 〇 | | ワールド座標系の傾き
| Matrix4 | WorldMat | 〇 | | ワールド座標系の行列
| Entity | ParentEntity | 〇 | | 親エンティティ
| int | FrameCount | 〇 | | 配置されてから経過したフレーム数
| int | LivingLimit | 〇 | 〇 | 寿命
| int | SpawnFrameNo | 〇 | | 配置された時のフレーム
| int | DeathFrameNo | 〇 | | 削除された時のフレーム
| Func<Entity, bool> | DiedDecision  | 〇 | 〇 | 死亡判定 |
| bool | IsSpawned | 〇 | | 配置されたか否か
| bool | IsDeath | 〇 | | 削除されたか否か |
| World | World | 〇 | | 所属しているワールド |
| int | EntityId | 〇 | | 連番で割り当てられる整数 |

</br>

## メソッド

* ### void OnSpawn()
  ワールドに配置する

* ### void \_\_call__()
  Pythonの特殊メソッド。OnSpawnと同義

* ### void OnDeath()
  ワールドから削除する

* ### voidAddTask(PythonFunction, int, int, int, bool)
  一定間隔でPytho nFunctionを実行するタスクを追加する
  
  | 型 | デフォルト | 説明 |
  |---|---|---|
  | PythonFunction | | 実行する関数. Pythonから関数を渡すとこの型になる|
  | int | | 実行する間隔 |
  | int | | 実行する回数 |
  | int | |  待機時間 |
  | bool | false | PythonFunctionを実行する際にTaskを引数に渡すか否か | 

