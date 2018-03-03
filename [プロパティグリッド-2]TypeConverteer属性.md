
## TypeConverter属性
TypeConverter属性は、主にプロパティグリッド表面での文字列やコンボボックスと言った基底の編集方法への変換規則を設定する。

### 例１ 自作クラスの展開

.net標準のクラス(例えば、`Size`や`Location`クラス)は、プロパティグリッドに配置すると、
内部の項目（例えば、`Size`なら`Width`や`Height`）を展開してくれる。
```C#
public class SampleClass
{

    /// <summary>
    /// 矩形（左上の座標と、サイズ）を設定、取得します。
    /// </summary>
    [XmlElement( "Rectangle" )]
    [Description( "Enum(Bounds)" ),
     Category( "タイプコンバータ" ), DisplayName( "位置とサイズ" )]
    public System.Drawing.Rectangle Rect{ get; set; }

    /// <summary>
    /// 左上の位置を設定、取得します。
    /// </summary>
    [Description( "Location" ),
     Category( "タイプコンバータ" ), DisplayName( "位置" )]
    public System.Drawing.Point Pos {
        get
        {
            return Rect.Location;
        }
        set {
            Rect = new System.Drawing.Rectangle( value, Rect.Size);
        }
    }
    /// <summary>
    /// サイズを設定、取得します。
    /// </summary>
    [Description( "Size" ),
     Category( "タイプコンバータ" ), DisplayName( "サイズ" )]
    public System.Drawing.Size Size
    {
        get
        {
            return Rect.Size;
        }
        set
        {
            Rect = new System.Drawing.Rectangle( Rect.Location, value );
        }
    }
}
```

![タイプコンバータ](image/TypeConverter1.png)

しかし、自作のクラスや構造体はそのままでは、展開してくれない。
```C#
public class SampleClass
{
    /**  前略 **/
    /// <summary>
    /// 自作の構造体でサイズを設定、取得します。
    /// </summary>
    [Description( "Size2" ),
     Category( "タイプコンバータ" ), DisplayName( "自作サイズ" )]
    public Size Size2
    {get;set;}
}

/// <summary>
/// 自前の構造体を準備する
/// </summary>
public struct Size{
    public int Width;
    public int Height;
    public Size( int p_nWidth, int p_nHeight )
    {
        Width = p_nWidth;
        Height = p_nHeight;
    }
}
```
![自作クラスは展開出来ない](image/TypeConverter2.png)

# 1