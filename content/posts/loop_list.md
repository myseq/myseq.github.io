---
title: "Python List vs Loop"
date: 2026-11-15T09:08:15+08:00
tags: [ "101", "debug", "python" ]
categories: [ "Posts"  ]
summary: "Debugging a Python list that skips in loop."
draft: false
---
{{< lead >}}
*A lesson learnt in debugging a Python list.*
{{< /lead >}}

Guess what will be the output.

{{< tabs >}}

    {{< tab label="Python Code" >}}

    ```python
    inbox = [ "spam", "spam", "boss" ]
    for msg in inbox:
        if msg == "spam":
            inbox.remove(msg)

    print(inbox)
    ```

    {{< /tab >}}

    {{< tab label="Output" >}}
    ```
    ['spam', 'boss']
    ```
    {{< /tab >}}

{{< /tabs >}}

## Reason

Ever wonder why there is still **one spam** in the list?
Here is why.

When we `remove()` an item from a Python list,
the list will slice on to the **next item**.

In this case, when it `remove()` the first "spam", 
The list pointer will slice to the next, which is the "boss".

## Solution

Build a new list with `append()`.

{{< tabs >}}

    {{< tab label="Solution" >}}

    ```python
    inbox = [ "spam", "spam", "boss" ]
    keep = []
    for msg in inbox:
        if msg != "spam":
            keep.append(msg)

    print(keep)
    ```

    {{< /tab >}}

    {{< tab label="Output" >}}
    ```
    ['boss']
    ```
    {{< /tab >}}

{{< /tabs >}}



