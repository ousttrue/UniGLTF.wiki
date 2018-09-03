# Editor Import
Mark TextureImporter as normalMap 
* https://github.com/ousttrue/UniGLTF/issues/1

```cs
 public void MarkTextureAssetAsNormalMap()
        {
            if (string.IsNullOrEmpty(assetPath))
                return;

            TextureImporter textureImporter = AssetImporter.GetAtPath(assetPath) as TextureImporter;
            if (null == textureImporter) {
                return;
            }
            textureImporter.textureType = TextureImporterType.NormalMap;
            textureImporter.SaveAndReimport();
        }
```

# RunTime Import
Convert texture
* https://github.com/ousttrue/UniGLTF/issues/21

```cs
        static Color32 ConvertNormalMap(Color32 src)
        {
            return new Color32
            {
                r = 0,
                g = src.g,
                b = 0,
                a = src.r,
            };
        }
```

# Both export
Unpack DXT5nm
* https://github.com/ousttrue/UniGLTF/issues/14

```hlsl
fixed4 frag (v2f i) : SV_Target
{
    fixed4 col = tex2D(_MainTex, i.uv);
    col.xyz = (UnpackNormal(col) + 1) * 0.5;
    col.z = 1;
    return col;
}
```
