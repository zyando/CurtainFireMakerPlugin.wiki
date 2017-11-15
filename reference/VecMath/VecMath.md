ベクトル演算ライブラリ

## 仕様
[Matrix3](Matrix3)及び[Matrix4](Matrix4)は右手座標系で設計されている（つまり行優先）。 
<br></br>  
一般的な[Quaternion](Quaternion)の積の定義は  
<img src="https://latex.codecogs.com/gif.latex?\begin{bmatrix}&space;w_{1}\&space;v_{1}\&space;\end{bmatrix}&space;\begin{bmatrix}&space;w_{2}\&space;v_{2}\&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;w_{1}w_{2}&space;-&space;v_{1}\cdot&space;v_{2}\&space;\&space;\&space;w_{1}v_{2}&space;&plus;&space;w_{2}v_{1}&space;&plus;v_{1}\times&space;v_{2}&space;\end{bmatrix}"/>  
だが、ここでは  
<img src="https://latex.codecogs.com/gif.latex?\begin{bmatrix}&space;w_{1}\&space;v_{1}\&space;\end{bmatrix}&space;\begin{bmatrix}&space;w_{2}\&space;v_{2}\&space;\end{bmatrix}&space;=&space;\begin{bmatrix}&space;w_{1}w_{2}&space;-&space;v_{1}\cdot&space;v_{2}\&space;\&space;\&space;w_{1}v_{2}&space;&plus;&space;w_{2}v_{1}&space;&plus;v_{2}\times&space;v_{1}&space;\end{bmatrix}"/>  
とする。  
一般的な積では右から左の順で起こっていた回転を、左から右への順にすることができる。  
要するに行優先行列の積の順と同じようにクォータニオンを掛けることができる。  

## クラス
名前 | 説明
--- | ---
[EquationUtil](EquationUtil) | 2, 3, 4次方程式ソルバ―

## 構造体
名前 | 説明
--- | ---
[[Vector2](Vector2)]([Vector2](Vector2)) | 二次元ベクトル
[[Vector3](Vector3)]([Vector3](Vector3)) | 三次元ベクトル
[[Vector4](Vector4)]([Vector4](Vector4)) | 四次元ベクトル
[[Quaternion](Quaternion)]([Quaternion](Quaternion)) | クォータニオン
[[Matrix3](Matrix3)]([Matrix3](Matrix3)) | 3x3平方行列
[[Matrix3](Matrix3)]([Matrix4](Matrix4)) | 4x4平方行列
