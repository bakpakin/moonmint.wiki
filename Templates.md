Templates are pretty simple - They are fancy string constructors that
work well with html (HTML escaped). You can insert variable text into
the templates via inserts.

```lua
local template = moonmint.template('Hello, {{currentUser}}!')

local str = template {
    currentUser = 'Joe'
}

print(str)
-- Prints 'Hello, Joe!'
```

The first is basic text substitution with double
brackets `{{ }}`.

```html
<html>
<body>
    {{&innerStuff}}
    <div class="myfooter">
        {{footer}}
    </div>
</body>
</html>
```

This does plain text substitution into the HTML document. It also escapes the HTML for safe insertion. To not
escape the HTML, prefix with the '&' symbol. In the above example, `innerStuff` is not HTML escaped.

One can also inject Lua into the template functions, which are compiled into Lua and loaded via `loadstring`.
Lua is inject inside percent brackets `{% %}`. To access the argument passed to the template, reference the
`content` variable.

```html
<html>
<body>

    {% if content.user ~= 'Joe' then %}
        {{inner}}
    {% end %}

    <div class="myfooter">
        {{footer}}
    </div>
</body>
</html>
```

Lastly, one can inject comments into the template via hash brackets `{# #}`. Everything inside the brackets and the brackets
themselves is ignored.

Whitespace trimming is also available. To trim whitespace from before a template insert, add a ''-' symbol
at the beginning of the insert. To trim from the end, add a '-' symbol to the end of the insert.

```html
<html>
<body>

    {# This is a comment #}

    {% if content.user ~= 'Joe' then %}
        {# Whitespace is trimmed form both before and after 'inner' #}
        {-{inner}-}
    {% end %}

    <div class="myfooter">
        {{footer}}
    </div>
</body>
</html>
```

Eventually, moonmint will have a proper view engine that will integrate with these templates, or other template libraries like etlua. 
