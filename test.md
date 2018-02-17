
```C#
using PropertyGridEx;
class GridItem {
    [Description("あるファイルのパス")]
    [Editor(typeof(FileOpenEditor), typeof(UITypeEditor)),
     FileOpen("画像|*.bmp;*.png;*.jpg|すべてのファイル(*.*)|*.*") ]
     public string FilePath{ get; set; }
}

```

```C#
// フォーム
class Form {
     private void Form_Load(){
         propertyGrid1.SelectedObject = new GridItem();
     }
}
```