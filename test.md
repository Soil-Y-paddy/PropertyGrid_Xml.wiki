
<pre>
class GridItem {
    [Description("あるファイルのパス")]
    [Editor(typeof(FileOpenEditor), typeof(UITypeEditor)),
     FileOpen("画像|*.bmp;*.png;*.jpg|すべてのファイル(*.*)|*.*") ]
     public string FilePath{ get; set; }
}

</pre>