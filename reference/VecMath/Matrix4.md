4x4平方行列の構造体  
m00 ~ m22が回転を表す正規直行行列、m30 ~ m32が平行移動を想定している

## 構文
```csharp
[Serializable]
public struct Matrix4
```

## フィールド
名前 | 型 | 説明
-----|---|-----
m00 | float | 
m01 | float | 
m02 | float | 
m03 | float | 
m10 | float | 
m11 | float | 
m12 | float | 
m13 | float | 
m20 | float | 
m21 | float | 
m22 | float | 
m23 | float | 
m30 | float | 
m31 | float | 
m32 | float | 
m33 | float | 

## staticフィールド
名前 | 型 | 説明
-----|---|-----
Identity | Matrix4 | 単位行列

## プロパティ
名前 | 型 | 説明
-----|---|-----
Rotation | [Matrix3](Matrix3) | m00 ~ m22を[Matrix3](Matrix3)として取得、設定する
Translation | [Vector3](Vector3) | m30 ~ m32を[Vector3](Vector3)として取得、設定する

## コンストラクタ

* ### Matrix4(float, float, float, float, float, float, float, float, float, float, float, float, float, float, float, float)
  m00 ~ m33の各要素から行列を作成する

* ### Matrix4([Vector3](Vector3), [Vector3](Vector3), [Vector3](Vector3), [Vector3](Vector3))
  各行ベクトルから行列を作成する

* ### Matrix4([Vector3](Vector3), [Vector3](Vector3), [Vector3](Vector3))
  平行移動をゼロベクトルとして各行ベクトルから行列を作成する

* ### Matrix4([Matrix3](Matrix3), [Vector3](Vector3))
  回転を表す3x3行列と平行移動を表す三次元ベクトルから行列を作成する

* ### Matrix4([Matrix3](Matrix3))
  平行移動をゼロベクトルとして回転を表す3x3行列から行列を作成する

* ### Matrix4([Quaternion](Quaternion), [Vector3](Vector3))
  回転を表すクォータニオンと平行移動を表す三次元ベクトルから行列を作成する

* ### Matrix4([Quaternion](Quaternion))
  平行移動をゼロベクトルとして回転を表すクォータニオンから行列を作成する

## staticメソッド
* ### Matrix4 SetTranslation(Matrix4, [Vector3](Vector3))
  平行移動を設定する

* ### Matrix4 SetRotation(Matrix4, [Matrix3](Matrix3))
  回転を設定する

* ### Matrix4 RotationAxis([Vector3](Vector3), float)
  三次元ベクトルを軸に回転する行列を作成する  

* ### Matrix4 RotationAxis([Vector3](Vector3), float, [Vector3](Vector3))
  平行移動をし三次元ベクトルを軸に回転する行列を作成する  

* ### Matrix4 LookAt([Vector3](Vector3), [Vector3](Vector3))

型 | 説明
--- | ---
[Vector3](Vector3) | 前方向を表す三次元ベクトル
[Vector3](Vector3) | 上方向を表す三次元ベクトル

* ### Matrix4 LookAt([Vector3](Vector3), [Vector3](Vector3), [Vector3](Vector3))

型 | 説明
--- | ---
[Vector3](Vector3) | 前方向を表す三次元ベクトル
[Vector3](Vector3) | 上方向を表す三次元ベクトル
[Vector3](Vector3) | 平行移動を表す三次元ベクトル

* ### Matrix4 Mul(Matrix4, Matrix4)
  二つの行列の積を返す

* ### Matrix4 Inverse(Matrix4)
  逆行列を返す

* ### Matrix4 Transpose(Matrix4)
  転置行列を返す

* ### [Vector4](Vector4) Transform([Vector4](Vector4), Matrix4)
  四次元の行ベクトルと行列の積を返す

* ### [Vector3](Vector3) Transform([Vector3](Vector3), Matrix4)
  三次元の行ベクトルと行列の積を返す
 
* ### bool EpsilonEquals(Matrix4, Matrix4, float)
  誤差を許容し二つの行列を比べる

## 演算子オーバーロード

 演算子 | シグネチャ | 説明
 :--:|---|---
~ | Matirx4 (Matrix4) | Invert
\* | Matirx4 (Matrix4, Matrix4) | Mul
\* | [Vector4](Vector4) ([Vector4](Vector4), Matrix4) | Mul
\* | [Vector3](Vector3) ([Vector3](Vector3), Matrix4) | Mul
