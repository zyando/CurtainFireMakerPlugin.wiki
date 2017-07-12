※internalは割愛

### CurtainFireMakerPlugin.EntityShot
---
#### コンストラクタ－
* EntityShot(string typeName, int color)<br>
弾の種類の名前と24bitのカラーコードからインスタンスを生成する。

* EntityShot(ShotProperty property)<br>
ShotPropertyからインスタンスを生成する。

#### プロパティ
* #### Vector3 Pos<br>
ローカル座標

* #### Quaternion Rot<br>
ローカル姿勢

* #### Vector3 Velocity<br>
フレーム単位の移動量

* #### Vector3 Upward<br>
上方向を表すベクトル、主に姿勢制御に使われる

* #### Vector3 SpawnPos<br>
配置された時のローカル座標

* #### int FrameCount<br>
配置されてから経過したフレーム

* #### int LivingLimit<br>
寿命、FrameCountがこれを超えると弾が削除される

* #### Func<EntityShot, bool> CheckWorldOut<br>
削除するかの判定。毎フレーム実行される。<br>
<br>
デフォルト
```cs
entity => (entity.Pos - entity.SpawnPos).Length() > 400.0;
```

#### メソッド