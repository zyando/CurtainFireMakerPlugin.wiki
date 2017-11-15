四元数の構造体

## 構文
```csharp
[Serializable]
public struct Quaternion
```

## フィールド
名前 | 型 | 説明
-----|---|-----
x | float | 
y | float | 
z | float | 
w | float | 

## staticフィールド
名前 | 型 | 説明
-----|---|-----
Identity | Quaternion | (0, 0, 0, 1)

## コンストラクタ

* ### Quaternion(float, float, float, float)
  xyzwの各要素からクォータニオンを作成する

* ### Quaternion([Matrix3](Matrix3))
  [Matrix3](Matrix3)からクォータニオンを作成する  
  正規直行行列であることを想定している

* ### Quaternion([Matrix4](Matrix4))
  [Matrix4](Matrix4)からクォータニオンを作成する  
  m00~m22部分が正規直行行列であることを想定している

## メソッド
* ### float Length()
  クォータニオンの長さを返す

* ### bool IsNaN()
  いずれかの要素がNaNかを返す

## staticメソッド
* ### Quaternion RotationAxis(Vecotr3, float)
  三次元ベクトルを軸に回転するクォータニオンを作成する  

* ### Quaternion Normalize(Quaternion)
  正規化されたクォータニオンを返す

* ### Quaternion Mul(Quaternion, Quaternion)
  二つのクォータニオンの積を返す

* ### Quaternion Conjugate(Quaternion)
  共役なクォータニオンを返す

* ### Quaternion Invert(Quaternion)
  共役なクォータニオンを返す  
  Conjugateと違い、こちらは正規化して返す

* ### Quaternion Pow(Quaternion, float)
  累乗されたクォータニオンを返す

* ### Quaternion Interpolate(Quaternion, Quaternion, float)
  球面線形補間されたクォータニオンを返す  
  第三引数は0~1の範囲

* ### float Dot(Quaternion, Quaternion)
  二つのクォータニオンの内積を返す

* ### [Vector3](Vector3) RotateVector([Vector3](Vector3), Quaternion)
	クォータニオンで回転されたベクトルを返す

* ### bool EpsilonEquals(Quaternion, Quaternion, float)
  誤差を許容して二つのクォータニオンを比べる  
  第三引数が許容する誤差

## 演算子オーバーロード

 演算子 | シグネチャ | 説明
 :--:|---|---
== |  bool (Quaternion, Quaternion) | Equals
!= |  bool (Quaternion, Quaternion) | Not Equals
\+ | Quaternion (Quaternion) | Normalize
\- | Quaternion (Quaternion) | Conjugate
~ | Quaternion (Quaternion) | Invert
\* | Quaternion (Quaternion, Quaternion) | Mul
\* | [Vector3](Vector3) ([Vector3](Vector3), Quaternion) | RotateVector
^ | Quaternion (Quaternion, float) | Pow


