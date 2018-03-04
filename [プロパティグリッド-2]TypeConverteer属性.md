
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
    public Size Size2{get;set;}
}

/// <summary>
/// 自前の構造体を準備する
/// </summary>
public struct Size{
    public int Width{get;set;}
    public int Height{get;set;}
    public Size( int p_nWidth, int p_nHeight )
    {
        Width = p_nWidth;
        Height = p_nHeight;
    }
}
```
![自作クラスは展開出来ない](image/TypeConverter2.png)

#### 方法
　自作のクラス(以下、オブジェクト)に対し、プロパティグリッドで内部のプロパティを展開するには、コンバータを実装します。


![タイプコンバータの流れ](image/TypeConverter３.png)

1. ExpandableObjectConverter を継承したクラス(以下、コンバータ)を作成する。
2. 1.のクラスには、以下のメソッドをオーバーライドする。
    1. CanConvertTo
        * コンバータがオブジェクトを指定した型に変換できるか
    2. ConvertTo
        * 指定した値を指定した型に変換する
    3. CanConvertFrom
        * コンバータが特定の型をオブジェクトの型に変換できるか
    4. ConvertFrom 
        * 指定した値をコンバータの型に変換する
 3. オブジェクトに、TypeConverter属性で、コンバータの型を指定する。

```C#

public class SampleClass
{
    /**  前略 **/
    /// <summary>
    /// 自作の構造体でサイズを設定、取得します。
    /// </summary>
    [Description( "Size2" ),
     Category( "タイプコンバータ" ), DisplayName( "自作サイズ" )]
    [TypeConverter( typeof( SizeConverter ) )]
    public Size Size2{get;set;}
}

    public class SizeConverter :  ExpandableObjectConverter
    {
        //コンバータがオブジェクトを指定した型に変換できるか
        public override bool CanConvertTo( ITypeDescriptorContext context, Type destinationType )
        {
            // Size型のオブジェクトは変換可能
            return　( destinationType == typeof( Size ) ) ? true
                  : base.CanConvertTo( context, destinationType );
        }

        //指定した値オブジェクトを、指定した型に変換する
        public override object ConvertTo( ITypeDescriptorContext context, CultureInfo culture, object value, Type destinationType )
        {
            if( destinationType == typeof( string ) && value is Size )
            {
                // プロパティグリッドの表示する方法を提供する
                Size objSize = ( Size ) value;
                return objSize.Width + "," + objSize.Height;
            }
            return base.ConvertTo( context, culture, value, destinationType );
        }

        //コンバータが特定の型のオブジェクトをコンバータの型に変換できるか
        public override bool CanConvertFrom(ITypeDescriptorContext context, Type sourceType )
        {
            // string 型なら変換可能とする
            return ( sourceType == typeof( string ) ) ? true
                  : base.CanConvertFrom( context, sourceType );
        }

        //指定した値をコンバータの型に変換する
        public override object ConvertFrom( ITypeDescriptorContext context, CultureInfo culture, object value )
        {
            if( value is string )
            {
                // プロパティグリッドに入力された文字列を変換する方法を提供する
                string[] aryStr = value.ToString( ).Split( new char[] { ',' }, 2 );
                return new Size( int.Parse(aryStr[0]) , int.Parse( aryStr[1] ) );
            }
            return base.ConvertFrom( context, culture, value );
        }
    }


```