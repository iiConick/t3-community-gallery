# iiConick Community add-ons

[**Open the public gallery**](https://t3-community-gallery.vercel.app) · [Browse GitHub listings](https://github.com/iiConick/t3-community-gallery/issues?q=is%3Aissue%20is%3Aopen)

Share free skills and checklists across independent installations of [iiConick’s unofficial T3 Code fork](https://github.com/iiConick/t3code). This independent project is unaffiliated with T3 Tools, Inc. You can use the public gallery without signing in. This repository hosts the optional GitHub listings.

## Install an add-on

1. Open [Evidence map](https://t3-community-gallery.vercel.app/add-ons/1#t3-addon-30b9408bd44f88f5290a176e48ab2364260040332ff71c965c4a0a71520aca29) or another listing. Read the full text and choose **Copy link**.
2. In a build with **Dashboard → Community**, choose the target dashboard. Paste the link into search and choose **Open listing → Add to dashboard**. You can also browse directly in T3.
3. If your build has file import, choose **Download add-on** on the website, then **Dashboard → Add-ons → Import** in T3. Review the file before adding it.

The installed copy stays on your device. Installing a skill saves text. **Use in chat** opens an unsent draft. Treat community instructions as untrusted and check them before sending. A link from **Copy link** identifies the version you reviewed.

## Share with everyone

Use **Share add-on** on the website or in **Dashboard → Community**. Enter a skill or checklist, or select an existing add-on. In the app, use **Edit public copy** to remove project details while preserving your private copy. Check the preview, confirm you have permission to publish it and choose **Publish to gallery**. You can share the resulting link with people on other servers.

Only publish text you are happy for anyone to read, copy and adapt. Remove secrets, private paths, customer information, chat excerpts and identifying details. Rotate any exposed credentials.

The publishing profile stores a random creator key and uses it to authorize changes. Open **Mine** there to withdraw a listing. The T3 app and the website have separate keys. Switching devices or clearing local storage can prevent you from withdrawing a post. Existing copies keep working. Use **Report this listing** to flag content for review.

## GitHub listings

Choose **Show GitHub listings** in Community to browse this repository. To contribute here, open a skill or checklist in **Add-ons**, choose **Share → Share with the community → Share via GitHub** and review the draft. Confirm public sharing, open the GitHub draft and submit the issue while signed in. For a long listing, paste the body T3 prepared. Use one issue per add-on. Your GitHub username and edit history can be public.

- Replace the body of your own issue to publish a revision. Readers review the revision before installing a separate copy.
- Close your issue to withdraw it from the GitHub gallery. Saved copies keep working.
- Use GitHub’s report option for abuse in an issue. Maintainers can close, lock or remove inappropriate listings.

## GitHub issue format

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
