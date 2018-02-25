目次
* [プロパティグリッドのエディタ属性](#c1)
* [ドロップダウンでコントロールを表示させる](#c2)

## <a id="c1">プロパティグリッドのエディタ属性</a>

プロパティグリッドは基本的に、文字列や数値などの値をキーボードで入力する機能しか備わっていない。
様々な入力方法を実現さセルには、`Editor`属性を追加する。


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
`Editor`属性は以下のフローとボタンが準備される。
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
         OpenFileDialog dlgFileOpen = new OpenFileDialog();
         dlgFileOpen.FileName = value.ToString();
         if (dlgFileOpen.ShowDialog() == DialogResult.OK)
         {
             value = dlgFileOpen.FileName;
         }
         return value;
    }
}
````
3. `EditValue()` 内でダイアログを生成する
4. 引数 `value`に変更前の値が入っているので、ダイアログに渡す
5. `ShowDialog();`を呼び出す
6. 問題がなければ、変更結果を `return`する。


## <a id="c2">ドロップダウンでコントロールを表示させる</a>

プロパティグリッド内に、ドロップダウンでコントロールを表示させるには以下の手順を取る。
1. `EditValue()` の引数 `provider` からエディタ　`IWindowsFormsEditorService` を取得
2. コントロールを生成する。
3. 引数 `value`に変更前の値が入っているので、コントロールに渡す
4. コントロールの操作完了イベント( 例えばラジオボタンなら`CheckedChanged` )
 で、1.で取得したオブジェクトにメソッド `IWindowsFormsEditorService.CloseDropDown()`　を呼び出す。
5. IWindowsFormsEditorService.DropDownControl()にコントロールを渡し、表示する。
6. コントロール先で`CloseDropDown()`が呼ばれると、処理が戻ってくる
7. 変更結果を `return`する。

```C#
public override UITypeEditorEditStyle GetEditStyle(ITypeDescriptorContext context)
{
    // エディタスタイルとしてドロップダウンを通知する
    return UITypeEditorEditStyle.DropDown;
}
public override object EditValue(ITypeDescriptorContext context, IServiceProvider provider, object value)
{
    // エディタ サービスを取得する
    IWindowsFormsEditorService service = ( IWindowsFormsEditorService ) provider.GetService( typeof( IWindowsFormsEditorService ) );
    // コントロールを生成
    Control objControl = new SomeControl();
    // コントロールに付加情報とvalueを設定する
    //  

    // クリックで閉じるようにする
    EventHandler onclick = (sender, e) =>
    {
        service.CloseDropDown();
    };

    objControl.Click += onclick;

    // ドロップダウンリストの表示
    s.DropDownControl(objControl);

    objControl.Click -= onclick;

    // valueを取得する
    
    return value;
}
```
