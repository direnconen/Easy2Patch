# Natural language search

[Türkçe](../../docs/raporlar/dogal-dil-arama.md)

You can find reports without knowing their names, by writing what you want to see as a sentence. The search box is at the top of the **Reports** page; the same search also works in the **Reports** group of the command palette ([Search and command palette](../arayuz/arama-ve-komut-paleti.md)).

## How to write

Write in the box in everyday language. Examples:

* "update compliance summary for management"
* "servers waiting for a restart"
* "WSUS missing critical updates"
* "computers that stopped reporting"
* "computers running out of disk space"
* "content state on distribution points"
* "servers that could not install updates last week"

Naming the **subject** (update, application, disk, client), the **source** (SCCM / WSUS), the **status** (failed, missing, pending), the **scope** (server, client, a collection or group name) and the **date** ("last 30 days", "last month") in your sentence sharpens the result. Negative phrases are understood too.

## Result

The search finds the report that fits the sentence best and shows:

* **Match strength:** **Strong match**, **Possible match** or **Weak match**.
* **Filters to apply:** The filters taken from the sentence and the phrase each came from (for example "from 'servers'"). The report opens with these filters.
* **Filters this report cannot apply:** Filters that are in the sentence but have no counterpart in the report.
* **Why this report?:** The reason for the match.
* **Words without a match in this report** and **Words not understood**.

The **Open** button opens the report with the filters.

### More than one possible report

If the message "More than one report looks suitable; choose the right one or add a subject / source to the sentence." appears, you can choose from the **Other possible reports** list or use the suggested refinements: clicking one of the options in the "… specify:" row ("Add '…' to the sentence") adds the related word to your sentence.

### Partial match and no result

* **Partial match:** "The words in the sentence were understood, but no report fits this combination exactly." The closest reports are listed.
* **No results:** "No report was found that matches this phrase. Add a word that states the subject, source (SCCM / WSUS) or status." The source names are built from the sources your license includes; if your license includes only WSUS, the other source name is not mentioned.
* For typing mistakes, a **Did you mean?** suggestion appears.

## Feedback

Under the result is the question **Was this result right?**:

* **Yes, the right report** — your feedback is recorded.
* **No, another report is right** — you can choose the right report from the **Which report is right?** list. The sentence, together with the report you chose, is sent to the search lexicon as a **suggested phrase**; it is used in searches after an administrator approves it.

## Search lexicon (for administrators)

The **Search lexicon** page is used so that the search understands your organization's language better. The page is not in the menu; it is opened by adding `/settings/search-lexicon` to the end of the Easy2Patch address and requires permission to view settings.

| Tab | What you do |
|---|---|
| **Review queue** | Items from recent searches that should be added to the lexicon: words not understood, sentences with no result, searches marked wrong (👎) and **suggested phrases** from feedback. You can put a suggested phrase into use right away with **Approve**, or add it to the lexicon with **Map to concept** or **Map to report**. At the top are the period choice and search statistics (searches, reports found, partial matches, no results, right / wrong). |
| **Lexicon additions** | The **synonyms** you added (for example "bombed out" → Failed) and **phrase → report** links (for example "monthly patch meeting list" → Weekly Missing Update Action List). At most a few parameter values can be bound to a phrase; the report opens with these values. Every addition is checked against the report definitions; an unsuitable addition is rejected with its reason. |
| **Try a sentence** | Shows how a sentence is understood word by word: concepts, date and threshold phrases, score components, filters that will and cannot be applied. Trials are not written to the search log. |
| **Change history** | Every change to the lexicon additions, with its time and the previous / next state (newest at the top). |
| **Export / import** | Downloads all additions as a JSON file; used to move them to another server or to back them up. When importing, you choose **Merge with existing additions** or **Replace existing additions**; if there is an unsuitable record in the file, no change is made. |

The search log and lexicon additions are kept only on the Easy2Patch server; no username or address information is recorded. A saved lexicon change is reflected in searches right away, and the same sentence always gives the same result.
