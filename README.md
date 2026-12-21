# KS Omni

KS Omni connects Claude to the AutoCount Accounting companies you are authorized to use. It is made and published by KSL Business Solutions Sdn Bhd, not by AutoCount.

## What it does

- Finds customers, suppliers, stock items and documents, and reviews balances, aging and sales.
- Runs financial statements, official reports and data exports.
- Prepares documents for review in the AutoCount Inbox. Where your administrator has enabled Direct actions, authorized users can save supported records after previewing and confirming them.
- Sends approved document PDFs through WhatsApp Business, where you have sending rights.

These tools record accounting entries. They do not move money.

## What is included

| Component | Purpose |
| --- | --- |
| `ks-omni` MCP server | Remote server at `https://omni.ksleow.com.my/ac-mcp`, with OAuth sign-in |
| `autocount-query-and-reporting` skill | Record searches, financial statements, aging, stock and exports |
| `autocount-document-workflows` skill | Document types, transfers, Inbox drafts, Direct actions and WhatsApp delivery |
| `autocount-accounting-rules-and-controls` skill | Control accounts, debit and credit rules, knock-off, contra and period checks |

The plugin contains no hooks and runs no code on your computer.

## Requirements

You need an active KS Omni license, an authorized user account, and an online Server PC running the AI Agent Service. The tools you can use depend on your Account Book and assigned permissions.

## Data this plugin sends

When Claude uses a tool, your request and any files you submit go to the KSL server at `omni.ksleow.com.my`, which is hosted on Cloudflare. The server routes the request to your organization's own Server PC and AutoCount database, and results return to Claude. If you approve a WhatsApp delivery, Meta receives the recipient number, message and PDF.

See the [privacy policy](https://omni.ksleow.com.my/privacy) for retention and your choices, and the [terms of service](https://omni.ksleow.com.my/terms).

## Try these requests

1. List the AutoCount Account Books I can access and show which are online.
2. Show my open customer invoices for the selected company, grouped by customer and currency.
3. Compare net sales for the last two complete months.
4. Preview a sales invoice for Inbox review and explain the approval steps. Do not save it.

## Human review

Results support accounting work and do not replace professional advice. Have a qualified person check them before you rely on them. Inbox drafts are posted only after a reviewer approves them in AutoCount. For Direct actions and WhatsApp deliveries, the skills tell Claude to show a preview and wait for your explicit confirmation.

## Troubleshooting

- **Sign-in fails:** use the email address your administrator authorized, then reconnect the `ks-omni` server.
- **An Account Book is offline:** check that the Server PC is on and the AI Agent Service is running.
- **A tool or record is unavailable:** ask your administrator to check your license, Account Book access and permissions.
- **A request was interrupted:** check the request, batch or delivery status before trying again, to avoid duplicates.

## Support

Read the [connector guide](https://omni.ksleow.com.my/connector-guide), visit [support](https://omni.ksleow.com.my/support) or email support@ksleow.com.my. Use the same address to report a security problem.

KS Omni is developed by KSL Business Solutions Sdn Bhd, an authorized AutoCount dealer. AutoCount is a trademark of its respective owner.