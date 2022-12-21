There are two SQL tables being used: `list_invoices` and tables named based on the season.

list_invoices table displays all invoices created and invoices uploaded, and then updated, through the application. Each row contains their respective season and month the invoice is for and their file download link.

![Sample list_invoices table](https://github.com/superkor/Invoice-Program-V2/blob/main/images/list_invoices.png)

The second table type is for holding session total data, separated into their respective season.

An example is the 2022-2023 table that holds all invoices created and updated through the application. Each row contains the total sessions for each type of possible session that can be on the invoice (PCS, CS, FZ, NV, JR, PEP, AD, PW, ST, CIR, RPT, INTER). The Hours column is simply the total hours spent working in that month based on the total number of sessions worked.

![Sample `'2022-2023'` table](https://github.com/superkor/Invoice-Program-V2/blob/main/images/2022-2023_table.png)


The Program will generate a date-session dictionary between client and server in the form of: `sessionData = {<date1>: {'sessions': {'session0': {'type': <sessionType>, 'amount': <sessionAmount>}}, 'cover': <coachName>}}, <date2>: {...}, ...}`. However, the invoice dictionary (containing other information like season, month, name, etc), will be in the form of `{"season": <season>, "month": <month>, "name": <name>, "comments": <comments>, "sessions": sessionData}`.

Dates are in the form of `YYYY-MM-DD`.

>Note: If for a particular day, the user wasn't covering someone (the "Covering?" checkbox wasn't selected during the creation of the invoice or in the invoice there wasn't a "Covering" line in the timesheet), `<coachName>` value in the dictionary will be `''`.