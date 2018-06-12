```cs
var path = UnityEditor.EditorUtility.OpenFilePanel("open gltf", "", "gltf,glb");
if (string.IsNullOrEmpty(path))
{
    return;
}
Debug.LogFormat("[OnClick] {0}", path);

var bytes = File.ReadAllBytes(path);
var context = new ImporterContext();
var ext = Path.GetExtension(path).ToLower();
if (ext == ".glb")
{
    context.ParseGlb(bytes);
}
else
{
    context.ParseJson(Encoding.UTF8.GetString(bytes), new FileSystemStorage(Path.GetDirectoryName(path)));
}
gltfImporter.Import<glTF>(context);
context.ShowMeshes();

context.Root.name = Path.GetFileNameWithoutExtension(path);
```
