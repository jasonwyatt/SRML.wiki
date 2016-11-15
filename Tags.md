SRML comes with several pre-defined tags. Learn how to use them here!

### Bold

```xml
<string name="bolded">Here's some {{b}}bold text{{/b}}!</string>
```

### Italic

```xml
<string name="italic">Here's some {{i}}italic text{{/i}}!</string>
```

### Underline

```xml
<string name="underlined">Here's some {{u}}underlined text{{/u}}!</string>
```

### Strikethrough

```xml
<string name="struck_through">Here's some {{strike}}struck-through text{{/strike}}!</string>
```

### Color

#### Parameters

At least one of the following is required:

<dl>
    <dt><code>fg</code></dt>
    <dd>
        The foreground color of the text. One of the supported <a href="./Parameters#Color Values">color value formats</a>
    </dd>
    <dt><code>bg</code></dt>
    <dd>
        The background color of the text. One of the supported <a href="./Parameters#Color Values">color value formats</a>
    </dd>
</dl>

#### Examples

```xml
<string name="fg_color">
    Here's some {{color fg=#F00}}red text{{/color}}!
</string>
<string name="bg_color">
    Here's some {{color bg=#000}}gray-highlighted text{{/color}}!
</string>
<string name="fgbg_color">
    Here's some {{color fg=#0000FF bg=#AAFFFF00}}ugly blue text on a transparent yellow background{{/color}}!
</string>
```
