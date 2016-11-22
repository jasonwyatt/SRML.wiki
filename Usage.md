## Getting Strings

```java
// simple case
SRML.getString(context, R.string.mystring);

// parameterized strings
SRML.getString(context, R.string.my_parameterized_string, firstArg, secondArg, ...);

// quantity strings
SRML.getQuantityString(context, R.plurals.my_plurals_resource, quantity, ...format args...);

// String array resources
SRML.getStringArray(context, R.array.my_string_array);

// regular strings (since 0.6.0)
SRML.markup(context, "this is my {{b}}bold{{/b}} text");
```

## SRMLTextView (since 0.6.0)

If you want to skip having to call out to `SRML.getString()` and your use case is straightforward (no need for `formatArgs` or plurals), you can use `SRMLTextView` in your layouts. It will automatically pass all text through `SRML.markup()` for you.

```xml
<SRMLTextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/my_markedup_string"
    />
```

## SRML Strings as formatArgs with SafeString (since 0.6.0)

If you want SRML to skip sanitization of `formatArgs` values, wrap them in `SafeString`:

```java
SRML.getString(context,
               R.string.my_parameterized_string,
               new SafeString("please {{b}}mark this up{{/b}}"));
```

If you do not use a `SafeString`, the SRML tags will be escaped before the string is marked up, and your view will show the SRML tags, not the marked-up content.
