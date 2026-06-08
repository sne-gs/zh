# zh

simple library to build html in zig

use with any server

good for pairing with htmx or fixi for dynamic content

## example

// button component

```zig

fn btn(writer: *zh.FixedWriter, label: []const u8, action: Action) void {
    const btn = zh.element(writer, "button", .{
        .hx_post = "_action/clicked",
        .hx_swap = "outerHTML",
    });
    defer btn.close();
    zh.text(writer, label);
}


// usage

fn app(writer: *zh.FixedWriter) void {
    {
        const div = zh.element(writer, "div", .{ .class = "container" });
        defer div.close();
        {
            const span = zh.element(writer, "span", .{});
            defer span.close();
            btn(writer, "Hello!", .click);
        }
    }
}

```

generates:

```html

<div class="container">
  <span>
    <button hx-post="/_action/click" hx-swap="outerHTML">Hello!</button>
  </span>
</div>

```

