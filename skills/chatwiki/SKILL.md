---
name: chatwiki
description: Turn a chat into a reusable wiki organized around reader questions, with the research sources and command results that informed each answer. Use when the user wants to turn a conversation into wiki pages.
---

# chatwiki

Use the chat the user identifies, or the current chat by default. Write in the user's language.

Follow any explicit destination or format instruction. When the user supplies a Notion link with the conversion request, use it as the destination unless they identify it as a source. Append the wiki to the linked page, or create a wiki entry in the linked database. After a successful write, return the saved page link in chat. If the write fails, explain what prevented the save and provide the wiki in chat as Markdown. When no destination is specified, show the full wiki in chat as Markdown by default.

Choose headings a future reader would search for. Keep related questions on one page when they share context. Start each topic with the answer, explain enough background for someone who missed the chat, and record the reasons given for decisions. If the discussion changed course, use the latest agreed answer and explain the change when it helps the reader. Keep proposals and open questions distinct from decisions.

Connect each answer to the work behind it. Use messages, visible tool calls and their results, and artifacts from the conversation.

- For research, explain what question prompted the lookup, what the consulted source established, and how that finding informed the answer. Link the specific document, page, or file near the claim. Identify an inference when it goes beyond what the source says.
- For commands, give the command as run, its purpose, and the observed result. Include the working directory or relevant output when needed to interpret the result. Record a failed attempt when its error explains the diagnosis or the next step. Group repeated checks when one entry can accurately describe them.
- For other tools, describe the action and the observed result in the same terms. Link a resulting artifact when it is available to the reader.
- Mark commands suggested in chat as suggestions if they belong in the wiki. When a result or source is missing, state the specific gap if it affects the answer. A wiki conversion alone does not call for rerunning commands or conducting new research.
- Redact credentials and sensitive values in copied commands, URLs, and output. Preserve the surrounding syntax and mark the redaction.

Keep evidence close to the topic it supports. Quote only the output lines a reader needs to understand a finding. Omit empty sections and routine tool activity that had no bearing on the answer.
