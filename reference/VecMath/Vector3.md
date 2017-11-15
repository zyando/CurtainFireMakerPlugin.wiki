三次元ベクトルの構造体

## 構文
```csharp
[Serializable]
public struct Vector3
```

## フィールド
名前 | 型 | 説明
-----|---|-----
x | float | 
y | float | 
z | float | 

## staticフィールド
名前 | 型 | 説明
-----|---|-----
Zero | Vector3 | ゼロベクトル
UnitX | Vector3 | (1, 0, 0)
UnitY | Vector3 | (0, 1, 0)
UnitZ | Vector3 | (0, 1, 0)

## コンストラクタ
* ### Vector3(float, flaot, flaot)
  xyzの各要素からベクトルを作成する

## メソッド
* ### float Length()
  ベクトルの長さを返す

* ### bool IsNaN()
  各要素のいずれかがNaNかを返す

## staticメソッド
* ### Vector3 Add(Vector3, Vector3)
  二つのベクトルの和を返す

* ### Vector3 Sub(Vector3, Vector3)
  二つのベクトルの差を返す

* ### Vector3 Scale(Vector3, float)
  スカラー倍されたベクトルを返す

* ### Vector3 Scale(Vector3, Vector3)
  二つのベクトルの各要素を掛け合わせたベクトルを返す

* ### float Dot(Vector3, Vector3)
  二つのベクトルの内積を返す

* ### Vector3 Cross(Vector3, Vector3)
  二つのベクトルの外積を返す

* ### Vector3 Interpolate(Vector3, Vector3, float)
  曲面線形補間されたベクトルを返す  
  第一、第二引数は単位ベクトル

* ### Vector3 Normalize(Vector3)
  正規化されたベクトルを返す

* ### bool EpsilonEquals(Vector3, Vector3, float)
  誤差を許容して二つのベクトルを比べる  
  第三引数が許容する誤差

## 演算子オーバーロード

 演算子 | シグネチャ | 説明
 :--:|---|---
== |  bool (Vector3, Vector3) | Equals
!= |  bool (Vector3, Vector3) | Not Equals
\+ | Vector3 (Vector3) | Normalize
\- | Vector3 (Vector3) | -1 Scale
\+ | Vector3 (Vector3, Vector3) | Add
\- | Vector3 (Vector3, Vector3) | Sub
\* | float (Vector3, Vector3) | Dot
\* | Vector3 (double, Vector3) | Scale
\* | Vector3 (Vector3, double) | Scale
^ | Vector3 (Vector3, Vector3) | Cross
  