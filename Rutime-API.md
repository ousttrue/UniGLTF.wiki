# Import
```cs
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

            gltfImporter.Import(context);
            context.Root.name = Path.GetFileNameWithoutExtension(path);
            context.ShowMeshes();

            GameObject go = context.Root;
```
