# From file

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

# From gltf in zip archive

```cs
var zipArchive = Zip.ZipArchive.Parse(bytes);
Debug.LogFormat("done {0}", zipArchive);

var gltf = zipArchive.Entries.FirstOrDefault(x => x.FileName.ToLower().EndsWith(".gltf"));
if (gltf == null)
{
    Debug.LogWarning("no gltf in archive");
    return;
}

var json = zipArchive.ExtractToString(gltf, Encoding.UTF8);
Debug.LogFormat("gltf json: {0}", json);

var context = new UniGLTF.ImporterContext();
context.ParseJson<glTF>(json, zipArchive);
gltfImporter.Import<glTF>(context);
context.ShowMeshes();
```
