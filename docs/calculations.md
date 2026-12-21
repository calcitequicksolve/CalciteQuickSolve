# Expressions that build on each other.

Use live results, saved variables, and your own functions to keep repetitive work small.

<a id="expressions"></a>

## Write an expression

Type an expression to see the result as you go. Enter or Save adds it to History and clears the input. Ctrl + L clears the expression without saving. Parentheses make the intended order explicit.

In History, select the tag icon beside the star to add a label, tags or a short comment. A filled icon means the calculation has details. Search for any of these words in History, or use the label, tag and text filters in Advanced Search. Recalling and saving a calculation creates a new entry with its own copy of the details.

```
125 * 24
(125 + 75) / 4
sqrt(144)
```

<a id="panels"></a>

## Find a function

In 1.1.0, Scientific and Programmer start visible. Show all reveals the other groups and keeps your open and closed sections as they were. Use Always show to keep a group visible when you choose Hide functions. The arrows move a group up or down.

- Open the magnifying glass by the function panels. Search includes hidden groups, button names and descriptions. Try sine for sin, cos and their inverse and hyperbolic forms. Try rnd for rand and randi.
- A brighter border marks each match. Clear the search to restore your previous view. Hover over a button or hold it on a touch screen for an example. The information button explains the group.

[Browse calculator functions and examples](calculator-functions.md)

<a id="pop-out"></a>

## Give a long expression more room

Use Word wrap to read long expressions without scrolling sideways. Where the pop-out arrow is available, select it for a resizable calculator. Both windows share the expression, result, angle mode and wrap setting. Selecting the arrow again returns to the same window.

- Select part of the expression in the pop-out and click a function in the main window to apply it to the selection. Use Show steps, Save or the copy controls in either window.
- Put the cursor beside a bracket to see its partner. Between two brackets, the two pairs use different colors. When Calc can locate an error, it marks the offending input.

<a id="scientific"></a>

## Use scientific functions

Open Scientific functions beneath the expression field to insert a built-in function or type the call directly. Built-in scientific and programmer calls are case-insensitive and do not use a $ prefix.

```
sin(30 deg)
SIN(30 deg)
sqrt(144)
ln(e)
log(100)
```

> These expressions return 0.5, 0.5, 12, 1, and 2. Use the RAD/DEG controls for angle-dependent functions; an explicit angle unit overrides the selected mode.

![Use scientific functions](images/scientific-functions.png)

<a id="variables"></a>

## Save a variable

Prefix a variable name with $. Save each definition separately, or separate statements with semicolons to define and use names in one calculation. Update a saved definition when the underlying value changes.

- Variable names start with $ followed by a letter or underscore, then letters, digits, or underscores.
- Click a saved name in the sidebar to insert it, or its value to edit the definition.
- Write pi, ans, graph coordinates x and y, and elapsed time t without a $ prefix.

```
$rate = 85
$hours = 6.5
$rate * $hours
```

> The final expression evaluates to 552.5. This example is a simple project estimate, not a currency-conversion feature.

![Save a variable](images/variables.png)

<a id="functions"></a>

## Define a function

Custom function names start with $, just like custom variables. Include $ when defining the function and every time you call it. Parameters local to the function stay bare.

- Use $rate for a saved variable, $cost(...) for a custom function, and hours for a local function parameter.
- Function bodies use the current saved variables and angle mode when called. Variables keep their assigned value until you update them.
- Custom names keep their case: use the same spelling and capitalization when calling a saved function.

```
$square(t) = t^2
$square(12)

$rate = 85
$cost(hours) = hours * $rate
$cost(6.5)
```

> Enter each definition separately or use a semicolon-separated sequence to save them together. $square(12) returns 144; $cost(6.5) returns 552.5. Built-in functions such as sin and sqrt remain bare.

![Define a function](images/custom-functions.png)

<a id="history"></a>

## Reuse a result

Use ans for the most recent result, recall an expression from history, or copy a result into another application. Pin useful entries so they are easier to find.

- After saving or recalling a calculation, its Saved calculation ID and Copy link appear beneath the Show steps, Copy expression, and Copy result actions.
- Copy link creates an internal reference to that saved calculation. The record must exist in the workspace where you open the link.

![Reuse a result](images/saved-calculation.png)

<a id="calculation-workspaces"></a>

## Move or copy a saved calculation

New calculations and saved graphs use the default save workspace you choose in Settings → Workspaces. Changing the default leaves existing saves in place. History and search show calculations from active, unlocked workspaces.

- In History, choose the tag icon beside the star. In Calculation details, choose another workspace. Unlock a protected destination first.
- Move keeps the original ID and existing links. Copy leaves the original intact and creates a new ID. The result, label, tags, comment and saved graph view travel together. Edits to a copy are independent.
- For server sync on Windows and Android, open Settings → Sync and edit the saved server. Enable Sync saved calculations and graphs for each workspace on both devices. Variables and functions use one separately selected workspace. A move does not copy their definitions.
- Folder sync alone does not transfer calculations. A calculation link works on another device once the matching record is available there.
- Whole-workspace encryption protects the saved calculations and graphs in that workspace. There is no separate password for a calculation. An ordinary destination holds a plain copy. Workspace names, file metadata, calculator variables and ordinary exports can remain readable. Earlier copies and backups are unchanged.

<a id="sequences"></a>

## Run several statements together

Separate calculation statements with semicolons. They run left to right, so a later expression can use an earlier definition. Custom variables and functions still require a $ prefix.

```
$a=5;$b=5;$a+$b;1+2;3+4
```

> The combined answer is 10 ; 3 ; 7. Assignments are omitted from that answer; an assignment-only sequence shows its final definition's result. Previewing never saves definitions. Enter or Save commits the successful sequence as one history entry, and a failed statement leaves the whole sequence unsaved.

<a id="number-display"></a>

## Choose how numbers appear

Settings → Calc → Number display offers Automatic, Decimal, and Scientific. Automatic shows ordinary exact integers in full, Decimal expands exponential notation, and Scientific displays numeric results with an exponent.

> This changes result, copy, history and step formatting without changing calculation precision. Existing history keeps its saved display, and HEX, BIN and OCT keep their base notation. Significant digits controls fractional and scientific formatting.

<a id="steps"></a>

## Understand the scope

Supported expressions can show a numerical evaluation trace. The app evaluates calculations and draws graphs; it does not provide symbolic equation solving.

> If an expression is rejected, check parentheses, variable names, and the function syntax before changing the calculation.
