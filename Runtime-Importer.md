# From file

```cs
//
// UniGLTF-1.22
//
var path = UnityEditor.EditorUtility.OpenFilePanel("open gltf", "", "gltf,glb,zip");
if (string.IsNullOrEmpty(path))
{
    return;
}
Debug.LogFormat("[OnClick] {0}", path);

var context = new ImporterContext();
context.Parse(path, bytes);
context.Load();
context.ShowMeshes();
context.EnableUpdateWhenOffscreen();
context.Root.name = Path.GetFileNameWithoutExtension(path);
```
