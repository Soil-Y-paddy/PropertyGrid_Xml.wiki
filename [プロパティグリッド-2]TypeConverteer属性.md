
## TypeConverter属性
TypeConverter属性は、主にプロパティグリッド表面での文字列やコンボボックスと言った基底の編集方法への変換規則を設定する。

### 例１ 自作クラスの展開

.net標準のクラス(例えば、`Size`や`Location`クラス)は、プロパティグリッドに配置すると、
内部の項目（例えば、`Size`なら`Width`や`Height`）を展開してくれる。

![ダイアログ呼び出し](image/TypeConverter1.png)