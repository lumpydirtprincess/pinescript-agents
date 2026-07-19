# Programming

## [What does “scope” mean?](#what_does_scope_mean)

The _scope_ of a variable is the part of a script that defines the variable and in which it can be referenced. There are two main types of scope: _global_ and _local_.

**Global Scope:** The global scope is all of the script that is not inside a [function](../language/user_defined_functions.md), [if](https://www.tradingview.com/pine-script-reference/v6/#kw_if) statement, or other [conditional structure](../language/conditional_structures.md). Code from anywhere in the script can access global variables. There is only one global scope.

**Local Scope:** Code that is inside a function or in any local block (one that is inset by four spaces) defines a local scope. Only code that is in the same local scope can access a local variable. There can be many local scopes.

The following example script gives an “Undeclared identifier” error when we try to access a local variable from the global scope.

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`//@version=6
indicator("Scope demo")

// Global scope
int globalValue = close > open ? 1 : -1

if barstate.isconfirmed
    // Local scope
    int localValue = close > open ? 1 : -1

plot(localValue, "Local variable", chart.fg_color, 2)
`

To fix this error, we can declare the variable in the global scope, thus making it accessible from any scope in the script, and then conditionally modify it within a local block:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`//@version=6
indicator("Scope demo")

// Global scope
int globalValue = close > open ? 1 : -1
int localValue  = na

if barstate.isconfirmed
    // Local scope
    localValue := close > open ? 1 : -1

plot(localValue, "Local variable", chart.fg_color, 2)
`

Similarly, the following script gives an “Undeclared identifier” error when we try to access a variable defined in one local scope from another local scope. In this case, local scope 1 _contains_ local scope 2, but the same problem would be present if they were on the same level. When a scope contains another one, the inner scope can access variables declared in the outer one, but not vice versa.

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`//@version=6
indicator("Scope demo")

bool isUpCandleWithLargerUpWick = false

if barstate.isconfirmed
    // Local scope 1
    bool upWickIsLarger = (high - math.max(open, close)) > (math.min(open,close) - low)
    if close > open
        // Local scope 2
        bool isUpCandle = true
    isUpCandleWithLargerUpWick := upWickIsLarger and isUpCandle ? true : false

plot(isUpCandleWithLargerUpWick, "Global variable depending on two local variables", chart.fg_color, 2)
`

For more information about scopes, see the [Code](https://www.tradingview.com/pine-script-docs/language/script-structure/#code) section of the User Manual.

## [How can I convert a script to a newer version of Pine Script®?](#how_can_i_convert_a_script_to_a_newer_version_of_pine_script)

See the [Migration Guides](../errors_and_warnings/overview.md) section of the User Manual for instructions about upgrading the version of Pine that a script uses.

## [Can I access the source code of “invite-only” or “closed-source” scripts?](#can_i_access_the_source_code_of_invite_only_or_closed_source_scripts)

No; only _open_ scripts have their source code visible. The source code of _protected_ and _invite-only_ scripts is hidden and can only be seen by the script author.

Refer to the [Visibility types](https://www.tradingview.com/pine-script-docs/writing/publishing/#visibility-types) section of the [Publishing scripts](../writing_scripts/publishing.md) page to learn more about the differences between open-source, protected, and invite-only scripts. To learn about the difference between _public_ and _private_ scripts, see the [Privacy types](https://www.tradingview.com/pine-script-docs/writing/publishing/#privacy-types) section on that page.

## [Is Pine Script an object-oriented language?](#is_pine_script_an_object_oriented_language)

Although Pine Script is not strictly an object-oriented programming language, it incorporates some object-oriented features, notably [user-defined types](https://www.tradingview.com/pine-script-docs/language/type-system/#user-defined-types) (UDTs).
Scripts can create [objects](../language/objects.md) as instances of a UDT. These objects have one or more fields, which can store values of various data types.

Here is a simple example of how to use the [type](https://www.tradingview.com/pine-script-reference/v6/#kw_type) keyword to create an object:

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

```pinescript
//@version=6
indicator("Object demo")

// Define a new type named `pivot`.
type pivot
    int   x
    float y
    bool  isHigh

// Create a new `pivot` with specific values.
pivot newPivot = pivot.new(bar_index, close, true)

// Plot the `y` component of `newPivot`.
plot(newPivot.y)
```

In this example, we create an object `newPivot`, which is an instance of the user-defined type `pivot`. The script then plots the `y` field of `newPivot`.

## [How can I access the source code of built-in indicators?](#how_can_i_access_the_source_code_of_built_in_indicators)

There are two ways to access the source code of built-in indicators that are written in Pine:

**Create a new indicator**

In the Pine Script Editor, click the dropdown menu (the arrow in the upper-left corner of the editor pane) and choose the “ _Create new_” \> “ _Built in…_” option. Select the built-in indicator that you want to work with.

**Edit the code**

With the indicator displayed on the chart, click on the curly braces `{}` next to the indicator name to open it in the Pine Editor.
To edit the code, click the option to create a working copy.

Some built-in indicators, such as the Volume Profile or chart pattern indicators, are not written in Pine and so the code for these indicators is not accessible.
These indicators are not included in the “ _Built-in script_” menu, and curly braces are not displayed next to their names on the chart.

## [How can I examine the value of a string in my script?](#how_can_i_examine_the_value_of_a_string_in_my_script)

Scripts can print [strings](../concepts/strings.md) to Pine Logs on any or every bar, along with messages about the logic of the script at that point.
See the [Pine Logs](https://www.tradingview.com/pine-script-docs/writing/debugging/#pine-logs) section of the User Manual for information about logging.

Scripts can also display string in [labels](https://www.tradingview.com/pine-script-docs/concepts/text-and-shapes/#labels) or label tooltips. The following example script displays a string in a label on the last bar of the chart using a custom function.

[Pine Script®](https://tradingview.com/pine-script-docs)
Copied

`//@version=6
indicator("print()", "", true)

print(string txt) =>
    // Create a persistent label
    var label myLabel = label.new(bar_index, na, txt, xloc.bar_index, yloc.price, color(na), label.style_label_left, chart.fg_color, size.large, text.align_left)
    // Update the label's x and y position, and the text it displays.
    label.set_xy(myLabel, bar_index, open)
    label.set_text(myLabel, txt)

if barstate.islast
    print("Timeframe = " + timeframe.period)
`

## [How can I visualize my script’s conditions?](#how_can_i_visualize_my_scripts_conditions)

If a script contains complex logical conditions, it can be difficult to debug the output. Visualizing each condition separately can help to debug any problems.
See the [Plotting and coloring conditions](https://www.tradingview.com/pine-script-docs/writing/debugging/#plotting-and-coloring-conditions) section of the User Manual for an example.

## [How can I make the console appear in the editor?](#how_can_i_make_the_console_appear_in_the_editor)

To display the console in the editor, either press the keyboard shortcut Ctrl + \` (grave accent), or right-click within the editor and choose the “Toggle Console” option.

## [How can I plot numeric values so that they don’t affect the indicator’s scale?](#how_can_i_plot_numeric_values_so_that_they_dont_affect_the_indicators_scale)

Plotting numerical values on the main chart pane can distort the price scale if the values differ too much from the price.

One way around this is not to plot the values on the chart, but use the Data Window to inspect them. Add `display = display.data_window` to the [plot()](../../reference manual/misc.md#plot) call, and the values are visible in the Data Window for any single historical or realtime bar that the cursor hovers over.

Another option is to set the script to display in a separate pane by using `overlay = false` in the [indicator()](../../reference manual/misc.md#indicator) declaration. The user needs to delete and re-add the script to the chart if this parameter is changed. Plot the numeric values to track in the separate pane, and draw the rest of the script visuals on the main chart pane by using the `force_overlay` parameter.

Additionally, right-clicking on the scale on the chart brings out the dropdown menu. The “Scale Price Chart Only” option there makes it so the Auto mode of the chart scale only takes the chart itself into account, without adjusting for plots or other graphics of all indicators that overlay that chart.

[Previous\\
**Other data and timeframes**](../faq/other_data_and_timeframes.md) [Next\\
**Strategies**](../faq/strategies.md)
