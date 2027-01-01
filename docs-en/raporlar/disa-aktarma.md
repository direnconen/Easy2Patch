# Exporting and printing

[Türkçe](../../docs/raporlar/disa-aktarma.md)

## Exporting

The **Export** menu on the report page exports the report to a file **with the current filters**. The menu lists the formats the server supports in two groups:

| Group | Formats |
|---|---|
| **Document** | PDF · Word · PowerPoint · HTML · PNG image |
| **Data** | Excel (.xlsx) · CSV · JSON · XML |

An estimated size can be shown next to each format. When you choose a format, the message "Exporting — … — preparing PDF…" appears at the bottom right; when the file is ready, it is downloaded and the "Export finished" message shows the file name and size.

* The exported file is produced in the **language** and **time zone** of the user who requested the export.
* The result is the same as the last run; the same data is exported without running the report again.
* The message "Export finished with warnings" shows that the file was produced but some parts (for example chart images) could not be added; the details of the warning are in the message.
* The message "This format is not available on the server." shows that the server cannot produce that format. For PDF and PNG output, Microsoft Edge must be installed on the server ([System requirements](../baslarken/sistem-gereksinimleri.md)).

If you need only the rows of a table, the **Download CSV (N rows)** button of the table downloads the filtered rows of that table directly. Charts can be saved one by one with **Download PNG**.

### Content by format

* **The SQL text is only in the JSON and XML exports.** Excel, HTML, PDF, Word, PowerPoint and CSV files contain no query text.
* **Excel:** The **Parameters** sheet has two columns: **Parameter** and **Value**. The report name, category and run time are at the top of the sheet, and the parameter table is below them. The sheet name changes with the document language (Parametreler, Parameters, Parameter); so if you read the file with a script, use the defined name **`E2P_Parameters`** in the workbook instead of the sheet name. Hidden internal parameters do not appear in Excel.
* **HTML:** The table header is fixed; it stays visible while you scroll and is repeated on every page when printing. In an HTML file you download from the Reports screen with **Export**, you can sort a column by clicking its header; number and date columns are sorted by value, not by the displayed text (10 comes after 9; dates follow calendar order), and text columns alphabetically. Clicking the same header again reverses the order. The HTML file **in a scheduled report attachment** contains no script: there is no sorting, but there is a fixed header and all the data. The reason is that e-mail gateways may treat HTML attachments with scripts as harmful and quarantine them.
* **Computer Update Summary:** In the Excel and CSV files there is, next to the summary table, a flat sheet in which every row is one machine and one update; so you can filter machine × update.
* **PDF and scheduled report:** charts show the first 10 categories by default ([Viewing reports](rapor-goruntuleme.md#charts)).

## Printing

The **Print / PDF** button opens your browser's print window. You can send the report to a printer or save it to a file with the browser's "Save as PDF" option.

**Export › PDF** produces the document on the server: the menu, filter bar and interactive items are hidden, and the report's **Parameters** (the applied filters) are listed at the start; if the report ran with default values, it says "The report ran with its default values." Prefer this way for documents you will share or archive.

## Regular sending

To send the same report to certain people every week or every month, schedule it with the **Schedule** button; you can choose PDF, Excel or CSV as the attachment ([Scheduled reports](zamanlanmis-raporlar.md)).
