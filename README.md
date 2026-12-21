# KS Omni

KS Omni connects Claude to the AutoCount Accounting companies you are authorized to use. It is published by KSL Business Solutions Sdn Bhd.

## What it does

- Finds customers, suppliers, stock items and documents, and reviews balances, aging and sales.
- Runs financial statements, official reports and data exports.
- Prepares documents for review in the AutoCount Inbox. Where your administrator has enabled Direct actions, authorized users can save supported records after previewing and confirming them.
- Sends approved document PDFs through WhatsApp Business, where you have sending rights.

These tools record accounting entries. They do not move money.

## What is included

| Component | Purpose |
| --- | --- |
| `autocount` MCP server | Remote server at `https://omni.ksleow.com.my/ac-mcp`, with OAuth sign-in |
| `autocount-query-and-reporting` skill | Record searches, financial statements, aging, stock and exports |
| `autocount-document-workflows` skill | Document types, transfers, Inbox drafts, Direct actions and WhatsApp delivery |
| `autocount-accounting-rules-and-controls` skill | Control accounts, debit and credit rules, knock-off, contra and period checks |

The plugin contains no hooks and runs no code on your computer.

## Requirements

You need an active KS Omni license, an authorized user account, and an online Server PC running the AI Agent Service. The tools you can use depend on your Account Book and assigned permissions.

## Data this plugin sends

When Claude uses a tool, your request and any files you submit go to the KSL server at `omni.ksleow.com.my`, which is hosted on Cloudflare. The server routes the request to your organization's own Server PC and AutoCount database, and results return to Claude. If you approve a WhatsApp delivery, Meta receives the recipient number, message and PDF.

See the [privacy policy](https://omni.ksleow.com.my/privacy) for retention and your choices, and the [terms of service](https://omni.ksleow.com.my/terms).

## Support

Read the [connector guide](https://omni.ksleow.com.my/connector-guide), visit [support](https://omni.ksleow.com.my/support) or email support@ksleow.com.my.