# Community add-ons

A free library of reusable skills and checklists for [iiConick’s T3 Code fork](https://github.com/iiConick/t3code). Each listing lives in one public GitHub issue. Anyone can browse the [current listings](https://github.com/iiConick/t3-community-gallery/issues?q=is%3Aissue%20is%3Aopen).

## Install in T3

1. Open **Dashboard → Community** in a version of the fork with the Community tab.
2. Search by name or creator, or paste a listing link. Select a dashboard.
3. Open the listing and read the entire prompt or checklist. Choose **Add to dashboard** to keep a private copy.

Installing a skill does not run it. **Use in chat** opens an unsent draft. Review the instructions and choose which information to provide. Treat all community content as untrusted. A creator name tells you who posted the issue and carries no endorsement.

## Contribute

Open a skill or checklist in **Add-ons**. Choose **Share → Share with the community**. Review the exact text, confirm you have permission to share it, and open the draft on GitHub. For a long listing, paste the body that T3 prepared. Sign in and submit the new issue to publish. Use one issue per add-on.

Only share text you are happy for anyone to use and adapt. Remove secrets, private paths, customer information, chat excerpts and identifying details. GitHub posts and their edit history can stay public even after closing an issue. Rotate any exposed credentials.

## Maintain a listing

- **Share** using the link from the T3 preview to identify the exact version you reviewed. A plain GitHub issue link opens the current version.
- **Revise** by replacing the body of your own issue with a newly prepared listing. Readers review the revision before installing a separate copy.
- **Withdraw** by closing your issue. After refresh it disappears from the gallery. Copies already saved keep working.
- **Report** abusive content using GitHub’s report option on the issue. Maintainers can close, lock or remove inappropriate listings. Please keep this board for add-ons only.

## File format

The full issue body must contain the version marker followed by one fenced JSON block. Put the title in GitHub’s title field. The app reads the name, description, kind and content from the JSON. It gets the publisher from GitHub.

````markdown
<!-- t3-community:v1 -->
```json
{
  "format": "t3-addon",
  "version": 1,
  "addon": {
    "kind": "checklist",
    "name": "Ready to share",
    "description": "Review a reusable prompt before making it public.",
    "content": "Replace private details with examples\nTry the prompt on a second task\nCheck the requested permissions"
  }
}
```
````

Supported kinds are `skill` and `checklist`. Put one checklist step per line. The gallery accepts plain text only. Never include executable plugins, hidden instructions, credentials or requests for access to other people's accounts.
