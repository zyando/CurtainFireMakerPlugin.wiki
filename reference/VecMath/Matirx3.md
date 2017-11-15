3x3平方行列の構造体  
正規直行行列を想定している

## 構文
```csharp
[Serializable]
public struct Matrix3
```

## フィールド
名前 | 型 | 説明
-----|---|-----
m00 | float | 
m01 | float | 
m02 | float | 
m10 | float | 
m11 | float | 
m12 | float | 
m20 | float | 
m21 | float | 
m22 | float | 

## staticフィールド
名前 | 型 | 説明
-----|---|-----
Identity | Matrix3 | 単位行列

## コンストラクタ

* ### Matrix3(float, float, float, float, float, float, float, float, float)
  m00 ~ m22の各要素から行列を作成する

* ### Matrix3([Vector3](Vector3), [Vector3](Vector3), [Vector3](Vector3))
  各行ベクトルから行列を作成する

* ### Matrix3([Matrix4](Matrix4))
  m00 ~ m22の各要素から行列を作成する

* ### Matrix3([Quaternion](Quaternion))
  クォータニオンから回転を表す行列を作成する

## メソッド
* ### float Det()
  行列式を返す

## staticメソッド
* ### Matrix3 RotationAxis([Vector3](Vector3), float)
  三次元ベクトルを軸に回転する行列を作成する  

* ### Matrix3 LookAt([Vector3](Vector3), [Vector3](Vector3))

型 | 説明
--- | ---
[Vector3](Vector3) | 前方向を表す三次元ベクトル
[Vector3](Vector3) | 上方向を表す三次元ベクトル

* ### Matrix3 Mul(Matrix3, Matrix3)
  二つの行列の積を返す

* ### Matrix3 Pow(Matrix3, float)
  行列の累乗を返す

* ### Matrix3 Inverse(Matrix3)
  逆行列を返す

* ### Matrix3 Transpose(Matrix3)
  転置行列を返す

* ### [Vector3](Vector3) Transform([Vector3](Vector3), Matrix3)
  三次元の行ベクトルと行列の積を返す
 
* ### bool EpsilonEquals(Matrix3, Matrix3, float)
  誤差を許容し二つの行列を比べる

## 演算子オーバーロード

 演算子 | シグネチャ | 説明
 :--:|---|---
~ | Matrix3 (Matrix3) | Invert
\* | Matrix3 (Matrix3, Matrix3) | Mul
\* | [Vector3](Vector3) ([Vector3](Vector3), Matrix3) | Mul
\^ | Matrix3 (Matrix3, float) | Pow