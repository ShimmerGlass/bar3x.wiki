`bar3x` Uses a markup language base on XML to describe its UI. The language is kept intentionally simple, with each element having a specific purpose.

## Variables

Variables, as well as basic operations, can be used as elements properties or content. To use such expressions, surround them by curly braces.
This is useful to adapt modules and themes to user config.

Note that custom variables can be added to the config and used in the markup so that theme creators can give additional switches and knobs to users using their themes.

Variables can also be declared, overridden per element and their children, allowing to change aspects of specific parts of the bar.  

### Examples

#### Variable and mathematical operations
```xml
<Graph Height="{bar_height / 2 - v_padding}" />
```

#### Conditinal 
```xml
<Bar Visible="{bar_height > 20}" />
```

#### New local variable
```xml
<Row ctx:txt_width="50">
  ...
  <Text Width="{txt_width}">Part 1</Text>
  <Icon>-</Icon>
  <Text Width="{txt_width}">Part 2</Text>
</Row>
```

#### Override variable locally
```xml
<ModuleRow ctx:accent_color="#ff0000">
  <DateTime />
</ModuleRow>
```

## Elements

### Text
Display text

Example: `<Text>Hello World!</Text>`

#### Parameters
* `Font`: _(string)_: **Default:** `{text_font}`
* `FontSize`: _(float)_: **Default:** `{text_font_size}`
* `Color`: _(color)_: **Default:** `{text_color}`
* `MaxWidth`: _(int)_: Shorten the text with an "…" to fit value. **Default:** Unset

### Icon
Same as text but with default values reading from `{icon_*}` variables



