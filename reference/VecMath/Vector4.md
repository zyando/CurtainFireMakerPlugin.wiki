四次元ベクトルの構造体

## 構文
```csharp
[Serializable]
public struct Vector4
```

## フィールド
名前 | 型 | 説明
-----|---|-----
x | float | 
y | float | 
z | float | 
w | float | 

## コンストラクタ
* ### Vector4(float, flaot, float, float)
  xyzwの各要素からベクトルを作成する

## メソッド
* ### float Length()
  ベクトルの長さを返す

## staticメソッド
* ### Vector4 Add(Vector4, Vector4)
  二つのベクトルの和を返す

* ### Vector4 Sub(Vector4, Vector4)
  二つのベクトルの差を返す

* ### Vector4 Scale(Vector4, float)
  スカラー倍されたベクトルを返す

* ### float Dot(Vector4, Vector4)
  二つのベクトルの内積を返す

* ### Vector4 Normalize(Vector4)
  正規化されたベクトルを返す

* ### bool EpsilonEquals(Vector4, Vector4, float)
  誤差を許容して二つのベクトルを比べる  
  第三引数が許容する誤差

## 演算子オーバーロード

 演算子 | シグネチャ | 説明
 :--:|---|---
== |  bool (Vector4, Vector4) | Equals
!= |  bool (Vector4, Vector4) | Not Equals
\+ | Vector4 (Vector4) | Normalize
\- | Vector4 (Vector4) | -1 Scale
\+ | Vector4 (Vector4, Vector4) | Add
\- | Vector4 (Vector4, Vector4) | Sub
\* | float (Vector4, Vector4) | Dot
\* | Vector4 (double, Vector4) | Scale
\* | Vector4 (Vector4, double) | Scale
