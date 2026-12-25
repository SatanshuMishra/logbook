---
name: file
description: Use at the start of work to open a new thread and its state document.
disable-model-invocation: true
---

## Sequence

1. Gather what the work is, the action that comes next, and what must be true for the work to be done.
2. Choose where the thread is filed before you open it. When the work changes the repository this session started in, call the `open_thread` tool. When it changes another repository, run `logbook open_thread --repo <root> --args -` in Bash instead, with `<root>` set to that repository's folder and the fields below as one JSON object in a quoted heredoc, because the tool files the thread under the repository the session started in.
3. Open it with `open_thread`, with `slug` set to a short name of lowercase letters, digits and hyphens, `title` set to a one-line name for the work, `goal` set to what the work is, `next_step` set to the action that comes next, and `criteria` set to what must be true for the work to be done, one entry each.
4. Add `details` to that call, one entry each, when there are pointers to where the details live, such as the path of a spec.
5. Tell the user in one sentence which thread you opened and the path of its state document.
6. After `open_thread`, continue the work, keeping that document true with `logbook update_thread` when logbook asks. Logbook asks only for a thread of the repository this session started in: for a thread opened with `--repo`, run the command its reply names in `keep_true` after each step, without being asked.
