# Tables, filters and forms

[Türkçe](../../docs/arayuz/tablolar-ve-filtreler.md)

Lists and settings forms in Easy2Patch share the same behavior. This page summarizes the ways of working that apply everywhere.

## Sorting

You can sort a list by a column by clicking its header. The header menu has the options **Sort ascending**, **Sort descending** and **Clear sorting**. Numeric columns (for example installed devices, CVSS) are sorted from high to low on the first click.

## Column filters

Headers of filterable columns have a filter icon. The filter type depends on the content of the column:

| Filter | Use |
|---|---|
| Text | From the selector next to the box choose **Contains**, **Starts with**, **Ends with**, **Equals** or **Does not contain**; rows are kept or removed according to the text you type. The options are the same in all lists. |
| Number | You give a range with **Minimum** and **Maximum** values (for example products larger than 100 MB). |
| Date | You give a range with **From** and **To** dates. |
| List | You check one or more of the options; long lists have a **Search the options** box. |
| Yes / No | **All**, **Yes** or **No**. |

Active filters appear as labels in the "N column filters active" line above the table. The cross on a label removes that filter, **Clear filters** removes all of them. If no row remains, "No rows match the filters" is shown.

In large lists (product lists, objects on the target) sorting and filtering are applied on the server; all records are filtered, not only the visible page.

## Paging

Below long lists are the range shown ("26–50 / 833"), the number of rows per page (15, 25, 50 or 100) and the page buttons (**First page**, **Previous page**, **Next page**, **Last page**).

## Help icon (?)

The **?** icon next to field, column and card headings explains what the item means. For numeric settings, the **Minimum**, **Maximum** and **Default** values are shown below the explanation; for on / off settings, the default state (**On** / **Off**) is shown.

The help bubble opens when you move the mouse over **?** and closes when the mouse moves away. Clicking **?** (tapping it on a touch screen) pins the bubble: it stays open even if the mouse moves away; it closes when you click elsewhere on the page or press **Esc**. The bubble also opens when you reach the **?** icon with **Tab** on the keyboard. Clicking **?** does not change the switch, check box or column sorting next to it.

## Settings forms

* The **Save** button is enabled only after you make a change on the page. When saving succeeds, the "Settings saved" message appears.
* If you enter an invalid value, the field is marked in red and the reason is shown (for example "Enter a value between 60 and 3600."). You cannot save until the marked fields are fixed: "Fix the marked fields before saving."
* On pages that contain a connection, the **Test** button tries the values you entered without saving them; the result is shown below the form.
* Values such as passwords, secret keys and webhook URLs are stored encrypted on the server. A stored value appears masked on screen; if you leave the field empty or do not change it, the stored value is kept.
* If your role allows only viewing, "Read-only view: you cannot make changes" is shown at the top of the page and fields cannot be changed.

## Windows

Windows that open (confirmations, wizards, details) can be dragged by their title bar. Actions that cannot be undone (delete, remove, expire) are always asked in a separate confirmation window.
