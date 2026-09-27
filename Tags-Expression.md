# Expression Tag

> This document describes the `Expr` tag from the `Expression` class.

## Overview

`Expr` is one of the most powerful tags in Overlayer: it parses and evaluates a **JavaScript expression** and displays the result.

```
{Expr(expression)}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `expr` | string | A JavaScript expression to evaluate |

> [!IMPORTANT]
> `Expr` works in **Not Playing Text** as well as Playing Text — the tags referenced *inside* the expression are what decide whether the result makes sense outside of gameplay.

## Calling other tags inside an expression

Because of how tag text is parsed, `Expr` cannot see other tags as bare variables. To read another tag's value from inside the expression, call it **as a function**:

```
{Expr(Combo() > 100 ? "On fire!" : "Combo: " + Combo())}
```

This lets you combine arithmetic, comparisons, string concatenation, and ternaries across multiple tags in a single expression.

> [!NOTE]
> Only simple constructs (arithmetic, comparisons, the ternary operator, string concatenation) are recommended. `Expr` does not support declaring variables, since each evaluation is a standalone expression with no persistent state between calls.

> [!TIP]
> For complex logic that goes beyond a single expression, use a separate [JavaScript module](Home#javascript-module-support) instead of `Expr`.
