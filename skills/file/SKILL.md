---
name: file
description: Use at the start of work to open a new thread and its state document.
disable-model-invocation: true
---

## Sequence

1. Gather what the work is, the action that comes next, and what must be true for the work to be done.
2. Call `open_thread` with `slug` set to a short name of lowercase letters, digits and hyphens, `title` set to a one-line name for the work, `goal` set to what the work is, `next_step` set to the action that comes next, and `criteria` set to what must be true for the work to be done, one entry each.
3. Add `details` to that call, one entry each, when there are pointers to where the details live, such as the path of a spec.
4. When the work changes another repository than the one this session started in, run `logbook open_thread --repo <root> --args -` in Bash instead, with `<root>` set to that repository's folder and the same fields as one JSON object in a quoted heredoc, because the tool files the thread under the repository the session started in.
5. Tell the user in one sentence which thread you opened and the path of its state document.
6. After `open_thread`, continue the work, keeping that document true with `logbook update_thread` when logbook asks.
