SRML comes with several pre-defined tags. Learn how to use them here!

## Bold

```xml
<string name="bolded">Here's some {{b}}bold text{{/b}}!</string>
```

## Italic

```xml
<string name="italic">Here's some {{i}}italic text{{/i}}!</string>
```

## Underline

```xml
<string name="underlined">Here's some {{u}}underlined text{{/u}}!</string>
```

## Strikethrough

```xml
<string name="struck_through">Here's some {{strike}}struck-through text{{/strike}}!</string>
```

## Superscript

```xml
<string name="superscript">Superscript is when text{{sup}}rises above{{/sup}}...</string>
```

## Subscript

```xml
<string name="subscript">Subscript is when text{{sub}}gets deeper{{/sub}}...</string>
```

## Code

```xml
<string name="code">Say hello, code: {{code}}Hello World!{{/code}}</string>
```

## Color

### Parameters

At least one of the following is required:

<dl>
    <dt><code>fg</code> - <a href="./Parameters#color-values">color</a> or <a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>
        The foreground color of the text.
    </dd>
    <dt><code>bg</code> - <a href="./Parameters#color-values">color</a> or <a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>
        The background color of the text.
    </dd>
</dl>

### Examples

```xml
<string name="fg_color">
    Here's some {{color fg=#F00}}red text{{/color}}!
</string>
<string name="bg_color">
    Here's some {{color bg=#000}}gray-highlighted text{{/color}}!
</string>
<string name="fgbg_color">
    Here's some {{color fg=#0000FF bg=#AAFFFF00}}ugly blue text on a transparent
    yellow background{{/color}}!
</string>
<string name="fg_color_res">
    Here's some {{color fg=R.color.red}}red text{{/color}}!
</string>
```

## Font (since 0.6.0)

### Parameters

<dl>
    <dt><code>fg</code> (optional) - <a href="./Parameters#color-values">color</a> or <a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>
        The foreground color of the text.
    </dd>
    <dt><code>bg</code> (optional) - <a href="./Parameters#color-values">color</a> or <a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>
        The background color of the text.
    </dd>
    <dt><code>style</code> (optional) - flags</dt>
    <dd>
        One or more of the following, separated by <code>|</code>'s:
        <ul>
            <li><code>bold</code></li>
            <li><code>italic</code></li>
            <li><code>underline</code></li>
            <li><code>strike</code> - strikethrough text</li>
            <li><code>super</code> - superscript</li>
            <li><code>sub</code> - subscript</li>
        </ul>
    </dd>
    <dt><code>size</code> (optional) - <a href="./Parameters#dimensions">dimension</a></dt>
    <dd>The text size.</dd>
    <dt><code>line_height</code> (optional) - <a href="./Parameters#dimensions">dimension</a></dt>
    <dd>The line height for the text.</dd>
    <dt><code>letter_spacing</code> (optional) - non-negative float</dt>
    <dd>The the spacing between the characters. (in fractions of ems)</dd>
    <dt><code>typeface</code> (optional) - string</dt>
    <dd>The typeface of the text, should be accessible via <code>Typeface.create()</code>. Examples include: "sans-serif", "serif", and "monospace".</dd>
    <dt><code>text_appearance</code> (optional) -
<a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>A <code>style</code> resource identifier for the TextAppearance to use.</dd>
</dl>

### Examples

```xml
<string name="font_params">
    {{font fg=#CCC size=25sp letter_spacing=0.5}}Some large, spaced, gray text{{/font}}
</string>
<string name="font_textApp">
    {{font text_appearance=R.style.myTextAppearance}}Text with myTextAppearance styling{{/font}}
</string>
```

## Link

### Parameters

<dl>
    <dt><code>url</code> - <a href="./Parameters#strings">string</a></dt>
    <dd>The URL for the Link.. clearly.</dd>
    <dt><code>color</code> (optional) - <a href="./Parameters#color-values">color</a> or <a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>
        The foreground color of the link text, defaults to the TextView's <code>android:linkTextColor</code> value.
    </dd>
    <dt><code>underline</code> (optional) - <a href="./Parameters#primitives">boolean</a></dt>
    <dd>
        When true, the link text will be underlined.  Defaults to <code>true</code>.
    </dd>
</dl>

### Example

```xml
<string name="link">Click {{link url=http://srml.jasonwyatt.co}}here{{/link}} for more...</string>
```

## Intent

### Parameters

<dl>
    <dt><code>class</code> - <a href="./Parameters#strings">string</a></dt>
    <dd>
        The fully-qualified name of the activity or service to start.
    </dd>
    <dt><code>action</code> (optional) - <a href="./Parameters#strings">string</a></dt>
    <dd>
        The intent action to use; what you'd pass to <code>intent.setAction(...)</code>. When not provided, no call to <code>intent.setAction(...)</code> will be made.
    </dd>
    <dt><code>for_service</code> (optional) - <a href="./Parameters#primitives">boolean</a></dt>
    <dd>
        Whether or not to call <code>context.startService(intent)</code> instead of <code>context.startActivity(intent)</code> when the enclosed text is clicked.  Defaults to <code>false</code>.
    </dd>
    <dt><code>color</code> (optional) - <a href="./Parameters#color-values">color</a> or <a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>
        The foreground color of the intent text, defaults to the TextView's <code>android:linkTextColor</code> value.
    </dd>
    <dt><code>underline</code> (optional) - <a href="./Parameters#primitives">boolean</a></dt>
    <dd>
        When true, the intent text will be underlined.  Defaults to <code>true</code>.
    </dd>
    <dt><code>x_[extraKey]</code> (optional) - <a href="./Parameters#strings">string</a> or <a href="./Parameters#primitives">primitive</a></dt>
    <dd>
        You may supply any number of these, where the name beyond <code>x_</code> will be used as the key when adding the value as an extra to the intent.  Depending on the type of the value provided, the appropriate <code>intent.put[Type]Extra(key, value)</code> method will be used.
    </dd>
</dl>

### Examples

```xml
<string name="activity">
    Click {{intent class=com.company.ActivityClass}}here{{/intent}} to launch
    an activity.
</string>
<string name="service">
    Click {{intent class=com.company.ServiceClass for_service=true}}here{{/intent}}
    to launch a service.
</string>
<string name="activity_with_extras">
    Click {{intent class=com.company.ActivityClass x_title=`hello world` x_num=int(42)}}here{{/intent}}
    to launch an activity with string and integer extras.
</string>
```

## Drawable

### Parameters

<dl>
    <dt><code>res</code> - <a href="./Parameters#resource-identifiers">resource identifier</a></dt>
    <dd>Drawable or mipmap resource identifier for the image.</dd>
    <dt><code>url</code> - <a href="./Parameters#strings">string</a></dt>
    <dd>Url for an image to use.</dd>
    <dt><code>width</code> (optional) - <a href="./Parameters#dimensions">dimension</a></dt>
    <dd>The width of the image when rendered with the string. If not provided, the intrinsic width of the image will be used.</dd>
    <dt><code>height</code> (optional) - <a href="./Parameters#dimensions">dimension</a></dt>
    <dd>The height of the image when rendered with the string. If not provided, the intrinsic height of the image will be used.</dd>
    <dt><code>align</code> (optional) - <a href="./Parameters#strings">string</a></dt>
    <dd>Either `baseline` or `bottom`. When not provided, the default value is `baseline`.</dd>
</dl>

### Notes

* *One* of `res` or `url` is required.
* If `url` is provided, you must be sure a `SRMLImageLoader` has been passed to `SRML.setImageLoader()` before attempting to use the string resource.
* Don't forget the empty space before the end of the tag: `{{drawable ... /}}`
* The drawable tag can take some time to run, so it's best to use sparingly. Consider using one of the `android:drawable[Left|Right|Start|End]` attributes on your `TextView` where possible.

### Examples

```xml
<string name="drawable_resource">
    Look at this icon: {{drawable res=R.drawable.my_icon /}}
</string>
<string name="drawable_resource_with_size">
    Look at this icon: {{drawable res=R.drawable.my_icon width=16sp height=16sp /}}
</string>
<string name="drawable_resource_with_alignment">
    Look at this icon: {{drawable res=R.drawable.my_icon align=bottom /}}
</string>
<string name="drawable_url">
    Look at this image: {{drawable url=http://website.com/img.png /}}
</string>
```
