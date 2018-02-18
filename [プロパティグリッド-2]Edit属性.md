
## プロパティグリッドのエディタ属性

プロパティグリッドは基本的に、文字列や数値などの値をキーボードで入力する機能しか備わっていない。
様々な入力方法を実現さセルには、`Editor`属性を追加する。
`Editor`属性は以下のフローとボタンが準備される。

```C#
/// <summary>
/// ファイルを開くダイアログエディタのサンプル
/// </summary>
[XmlElement("ファイル")]
[Description("あるファイルのパス"),
Category("エディタサンプル"), DisplayName("ファイル"),
 Editor(typeof(FileOpenEditor), typeof(UITypeEditor)),
 FileOpen("テキスト|*.txt;...")
]
public string File { get; set; }
```


1. プロパティグリッドの該当する項目が選択すると右端にボタンが出現する<br>
![ダイアログ](image/daialog.png)
2. ボタンを押すと、型指定されているクラス(例では FileOpenEditor )が生成され、`EditValue()`　が呼び出される。
![ダイアログ呼び出し](image/dialog2.png)

```C#
public class FileOpenEditor : UITypeEditor
{

    #region コンストラクタ
    public FileOpenEditor() : base()
    { }
   #endregion

    #region    メソッド

    public override object EditValue(ITypeDescriptorContext context, IServiceProvider provider, object value)
    {
        // ダイアログを生成
        // .ShowDialog();
    }
}
````
3. `EditValue()` 内でダイアログを生成する
4. 引数 `value`に変更前の値が入っているので、ダイアログに渡す
5. `ShowDialog();`を呼び出す
6. 問題がなければ、変更結果を `return`する。
