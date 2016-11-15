### Primitives

The following primitive types can be used as parameter values with SRML:

<dl>
    <dt>boolean</dt>
    <dd>`true` or `false`</dd>
    <dt>byte</dt>
    <dd>`byte(value)`, where `value` is a valid `byte` in Java.</dd>
    <dt>short</dt>
    <dd>`short(value)`, where `value` is a valid `short` in Java.</dd>
    <dt>int</dt>
    <dd>`int(value)`, where `value` is a valid `int` in Java.</dd>
    <dt>long</dt>
    <dd>`long(value)`, where `value` is a valid `long` in Java.</dd>
    <dt>float</dt>
    <dd>`float(value)`, where `value` is a valid `float` in Java.</dd>
    <dt>double</dt>
    <dd>`double(value)`, where `value` is a valid `double` in Java.</dd>
    <dt>char</dt>
    <dd>`char(value)`, where `char` is a valid `char` number value in Java <em>or</em> a single character.</dd>
</dl>

### Strings

String values for parameters are represented as follows:

```xml
param_name=`string with spaces`
```

If your string value has no spaces, you are not required to wrap it in backticks.

### Color Values

Values for parameters which require colors can take any of the following forms:

<dl>
    <dt>Three-digit hex: <code>#123</code></dt>
    <dd>
        This is a shorthand format for expressing full-opacity colors.<br/>
        For example: <code>#123</code> expands to <code>#112233</code>
    </dd>
    <dt>Six-digit hex: <code>#123456</code></dt>
    <dd>
        Standard hex representation of RGB colors at full opacity.
    </dd>
    <dt>Eight-digit hex: <code>#FF123456</code></dt>
    <dd>
        Hex representation of ARGB colors. The first two digits represent the alpha channel.
    </dd>
</dl>

### Dimensions

The following formats are allowed for parameter values which require dimensions:

* Pixel size: `16` or `16px`
* Device-independent size: `16dp`
* Scaled-device-independent size: `16sp`

### Resource Identifiers

You may reference resource identifiers in tags which call for them.  For example:

```xml
res_id=R.drawable.my_resource
```
