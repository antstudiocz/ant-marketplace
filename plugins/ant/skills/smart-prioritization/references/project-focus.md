# Finding open commitments in the same project

For the project decisions identified in [Keep the work aligned](../SKILL.md#keep-the-work-aligned), use the current user's own project context to see whether new work could delay a specific open commitment.

- **Codex desktop.** Use the current chat's project metadata and the available thread list (`list_threads`) to match the same project on the same host by project ID or exact project root. If the list spans projects, filter the metadata before reading any peer chat. Read only the recent relevant turns in a matching chat (`read_thread`) when needed to establish the work and its latest status. A similar chat title, client name or parent directory is insufficient. Leave peer chats untouched.
- **Claude Projects.** When the host can search the current user's conversations within the current Project, look there for relevant recent commitments. If the scope cannot be established, use the project handoff or current conversation.
- **Project handoff.** When project files are accessible, check the project's agreed handoff, otherwise `SMART-focus.md` at the project root. Local Claude Code and Codex can read the same file. On a direct request to save or update the handoff, record only the current commitment, who can act next if known, and the next step. Read before editing, preserve unrelated entries and keep private journal contents out of the handoff. Create or edit it only on request.

For a concrete competing demand, reconcile its status across the current conversation, relevant recent project turns and the handoff where available. Use the latest explicit update about the commitment itself to establish what is still owed and who can act next. Disregard a completed or superseded demand. If the records still leave the next move unclear, follow [SMART’s clarification rule](../SKILL.md#choose-the-next-question).

If these sources are unavailable or contain no relevant commitment, use the current conversation and any project context the user supplies. Proceed with a clear request. Ask who is waiting only when there is a specific competing demand to resolve.
