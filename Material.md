* https://github.com/ousttrue/UniGLTF/issues/12
* https://github.com/KhronosGroup/glTF/tree/master/specification/2.0#reference-material
* https://github.com/KhronosGroup/glTF/blob/master/extensions/2.0/Khronos/KHR_materials_unlit/README.md

# ✅ Color

|GLTF|Unity| |
|----|-----|-|
|`/materials/*/pbrMetallicRoughness/baseColorFactor`| `material.color` | shorthand of ``material.SetColor("_Color", color)`` |
|`/materials/*/pbrMetallicRoughness/baseColorTexture`| `material.mainTexture` | shorthand of ``material.SetTexture("_MainTex", texture)`` |

# Metallic Roughness & Occlusion

* Incompatible texture format

## ✅ Import

```cs
        // gltf to unity
        static Color32 ConvertMetallicRoughnessOcclusion(Color32 src)
        {
            return new Color32
            {
                r = src.b, // metallic
                g = src.r, // occlusion
                b = 0,
                a = (byte)(255 - src.g), // smoothness
            };
        }
```

## [ ] Export


# NormalMap

## ✅ Import
## ✅ Export

* Unpack DXT5 Texture

# Emission
## ✅ Import
## [ ] Export

# Alpha

|Unity RenderType Tag|	glTFのmaterial.alphaModeプロパティ|
|--------------------|-----------------------------------|
|Opaque	             |OPAQUE (デフォルトなので出力は不要)|
|Transparent	     |BLEND                            |
|TransparentCutout   |MASK                              |

## [ ] Import
## ✅ Export

# [ ] DoubleSided=true
Require custom shader

# [ ] VertexColor
Require custom shader

# ✅ Shader selector for KHR_material_unlit 

|baseColorFactor|baseColorTexture|alpha mode|Unity shader|
|-----------|--------------------|----------|------------|
|o          |                    |OPAQUE    |`Unlit/Color`|
|           |o                   |OPAQUE    |`Unlit/Texture`|
|o          |o                   |OPAQUE    |*require custom shader*|
|o          |                    |BLEND     |*require custom shader*|
|           |o                   |BLEND     |`Unlit/Transparent`|
|o          |o                   |BLEND     |*require custom shader*|
|o          |                    |CUTOUT    |----|
|           |o                   |CUTOUT    |`Unlit/Transparent Cutout`|
|o          |o                   |CUTOUT    |*require custom shader*|

## [ ] Import

## ✅ Export

# ✅ Default params of KHR_material_unlit
* https://github.com/KhronosGroup/glTF/blob/master/extensions/2.0/Khronos/KHR_materials_unlit/README.md#extension-compatibility-and-fallback-materials

* https://github.com/ousttrue/UniGLTF/blob/8516dab5532d72d43a2d61995363814c63a83c17/Core/Scripts/Format/ExtensionsAndExtras/KHR_materials_unlit.cs#L14
