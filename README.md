# zh

simple library to build html in zig

use with any server

good for pairing with htmx or fixi for dynamic content

## example button component

```zig

fn btn(writer: *zui.FixedWriter, label: []const u8, action: Action) void {
    const btn = zui.element(writer, "button", .{
        .hx_post = "_action/clicked",
        .hx_swap = "outerHTML",
    });
    defer btn.close();
    zui.text(writer, label);
}


// usage

fn app(writer: *zui.FixedWriter) void {
    {
        const div = zui.element(writer, "div", .{ .class = "container" });
        defer div.close();
        {
            const span = zui.element(writer, "span", .{});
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

