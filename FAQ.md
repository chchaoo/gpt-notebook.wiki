# FAQ

## Does this connect to ChatGPT?

No. It reads existing exports. It does not generate replies, use an API key, or import conversations back into your ChatGPT account. API continuation, transcription and OCR are not included.

## Are conversations uploaded?

The application processes archives locally and has no chat-upload backend or telemetry. Deliberately opening an external source link can contact that website. Browser extensions, synchronization and the OS are outside the app's control. The archive is not encrypted by this tool.

## Why can I read a folder but not save to it?

Direct writing depends on browser file-access support and permission. Use a recent desktop Chrome or Edge, grant the requested access, or choose **Save as ZIP**. Other browsers may support reading and downloading without in-place writing. Start on a copy.

## Why are attachments missing?

Open the complete export, keeping JSON and attachments in their original relative locations. A JSON file alone cannot supply missing media. Remote images and executable exported components are not loaded or executed as chat content.

## Where are my theme and reading position?

In this browser's local storage, separate from the archive. A different browser, cleared site data or file-URL storage isolation can reset them.

## Can I remove the dot directories?

Use the app's history manager. `.viewer-state` and `.viewer-backups` work together; deleting one can break restoration. [Storage explanation](Saving-and-History).

## How do I report a problem?

Describe the browser, operation and result. Prefer the included fictional sample or a minimal synthetic reproduction. Do not attach personal exports, private screenshots or credentials to public issues. [Security policy](https://github.com/chchaoo/gpt-notebook/blob/main/SECURITY.md).
