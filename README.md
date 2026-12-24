# The Remote Bestie

A browser-based toolkit for virtual assistants and freelancers who bill by the hour. Log a shift, deduct unpaid breaks, and turn a client's shifts into a printable invoice.

[Open The Remote Bestie](https://kntvdd.github.io/the-remote-bestie/)

## Try an overnight shift

1. In **Timesheet**, enter a fictional client such as Example Studio and a task such as Inbox review.
2. Choose the date the shift began. Enter 9 PM to 7 AM, a 60-minute unpaid break, and $10 per hour.
3. Select **Log shift**. On an empty timesheet, you should see 9 paid hours and $90 in gross earnings.
4. Open **Invoices**, enter your name and invoice number, and select Example Studio. Set both dates to the shift's start date.
5. Select **Print / Save PDF** and review the total before saving.

Earlier clock-out times count as the next day. Shifts use clock time without daylight saving adjustments. Invoices include every matching shift by start date, so check for duplicates before sending.

## Other tools

- **Contacts** lists client and vendor follow-ups by due date.
- **Pay planner** estimates weekly and two-week gross pay. Enter a PHP per USD rate for peso estimates. Budget percentages must add up to 100%.
- **World clock** converts a date and time from your device's time zone to Manila, Denver, New York, Los Angeles, London, and Seoul.
- **Theme** switches between light and dark modes.

## Run locally

Download index.html and open it in a modern browser with JavaScript enabled. No account, package installation, or build step is required.

## Data and privacy

Shifts and reminders use browser storage. They don't sync across devices or between the downloaded file and the hosted site. Local file storage varies by browser. Clearing site data can erase records. Keep separate copies of important invoices and avoid entering confidential information on shared devices.

## Contribute

[Report a problem or suggest an improvement](https://github.com/kntvdd/the-remote-bestie/issues). Include your browser, steps to reproduce the issue, and expected and actual results. Use fictional data and remove personal details from screenshots.

For code changes, fork the repository, edit index.html on a new branch, and test locally. Open a pull request describing what changed and how you tested it. For time or billing changes, include the overnight example above.

## License

[MIT](LICENSE)
