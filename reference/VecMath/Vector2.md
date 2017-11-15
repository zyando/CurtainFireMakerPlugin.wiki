二次元ベクトルの構造体

## 構文
```csharp
[Serializable]
public struct Vector2
```

## フィールド
名前 | 型 | 説明
-----|---|-----
x | float | 
y | float | 

## コンストラクタ
* ### Vector2(float, flaot)
  xyの各要素からベクトルを作成する

## メソッド
* ### float Length()
  ベクトルの長さを返す

## staticメソッド
* ### Vector2 Add(Vector2, Vector2)
  二つのベクトルの和を返す

* ### Vector2 Sub(Vector2, Vector2)
  二つのベクトルの差を返す

* ### Vector2 Scale(Vector2, float)
  スカラー倍されたベクトルを返す

* ### Vector2 Scale(Vector2, Vector2)
  二つのベクトルの各要素を掛け合わせたベクトルを返す

* ### float Dot(Vector2, Vector2)
  二つのベクトルの内積を返す

* ### Vector2 Normalize(Vector2)
  正規化されたベクトルを返す

* ### bool EpsilonEquals(Vector2, Vector2, float)
  誤差を許容して二つのベクトルを比べる  
  第三引数が許容する誤差

## 演算子オーバーロード

 演算子 | シグネチャ | 説明
 :--:|---|---
== |  bool (Vector2, Vector2) | Equals
!= |  bool (Vector2, Vector2) | Not Equals
\+ | Vector2 (Vector2) | Normalize
\- | Vector2 (Vector2) | -1 Scale
\+ | Vector2 (Vector2, Vector2) | Add
\- | Vector2 (Vector2, Vector2) | Sub
\* | float (Vector2, Vector2) | Dot
\* | Vector2 (double, Vector2) | Scale
\* | Vector2 (Vector2, double) | Scale
