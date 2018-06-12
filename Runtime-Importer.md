```cs
var path = UnityEditor.EditorUtility.OpenFilePanel("open gltf", "", "gltf,glb");
if (string.IsNullOrEmpty(path))
{
    return;
}

var bytes = File.ReadAllBytes(path);

Debug.LogFormat("[OnClick] {0}", path);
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
context.Root.name = Path.GetFileNameWithoutExtension(path);
context.ShowMeshes();
```
