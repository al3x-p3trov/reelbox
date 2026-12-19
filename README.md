# Reelbox

[Open Reelbox](https://al3x-p3trov.github.io/reelbox/) in Safari and tap **iPhone setup** for the copyable prompt. No API key or shared ChatGPT account is configured.

## Send directly from Instagram

1. Install and sign in to ChatGPT. Check Memory in Settings. Use a regular chat for memory requests.
2. In Apple Shortcuts create **Reelbox GPT**. In Details enable **Show in Share Sheet** for URLs and Text.
3. Add **Ask for Input** (Text). Set Default Answer to the **Shortcut Input** variable. Prompt yourself to add a question above the link or tap Done to remember.
4. Add **Text**, paste the template from the site's iPhone setup guide and insert the previous action's **Provided Input** variable on the last line.
5. Add **Ask ChatGPT** from the ChatGPT app with the Text result as the message, then **Show Result** with the response.
6. In Instagram use Share → More → Reelbox GPT. Check the link before sending. If the action is unavailable, paste a link into Reelbox and use Copy prompt in the Ask ChatGPT dialog.

Direct sharing skips the local library. For a searchable record, save in Reelbox first and choose **Ask ChatGPT → Send via Shortcut**. This invokes the [Apple Shortcuts URL scheme](https://support.apple.com/guide/shortcuts/apd624386f42/ios) with the selected item's text, title, notes, link and question. For long transcripts or a specific chat, copy the prompt into that chat.

## What gets remembered?

With no question, the prompt requests a summary and asks ChatGPT to remember the takeaway. [Memory is selective](https://help.openai.com/en/articles/8590148-memory-in-chatgpt). Check your account settings. The Shortcut can open a different conversation. A URL may not provide access to the video. Attach a [supported video file](https://help.openai.com/en/articles/8400551-chatgpt-image-inputs-faq), screenshots or a transcript manually if needed.

## Privacy and storage

The public site has no shared inbox, database, analytics or owner account connection. The Shortcut uses the ChatGPT app on the sending phone. Check the signed-in account on shared devices. The site owner does not receive messages. GitHub serves the static site and can receive ordinary web requests. The optional Save to Reelbox Shortcut sends its input in a URL fragment. Avoid putting private content in query strings.

Local storage is shared by pages on the same origin in the same browser profile. It is independent of Instagram and ChatGPT logins. Export a backup before clearing site data. Exports include notes and sampled stills. Keep them private.
