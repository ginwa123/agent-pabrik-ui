# agent-pabrik-ui — moved into agent-pabrik

This repository is **archived**. The window is part of the product now:

> **https://github.com/ginwa123/agent-pabrik/tree/main/ui**

Everything it had — the sidebar of chats, the SSE conversation, the settings pane with the form *and* the JSON
document, the per-chat models, the headless E2E suite — lives there, builds with `zig build ui`, and is tested in
the same CI run as the server it talks to.

```sh
git clone https://github.com/ginwa123/agent-pabrik
cd agent-pabrik
zig build                     # the server
zig build ui                  # the window (zig build test:ui for its suites)
./zig-out/bin/agent-pabrik serve --port 8791 --provider scripted   # terminal 1
./zig-out/bin/agent-pabrik-ui                                      # terminal 2
```

The history moved with it (a `git subtree` merge), so `git log` and `git blame` in the new tree still name the
commits made here — blame shows `src/sse.zig`, the original path.

Why one repo: the window and the server ship together and share one wire contract, and the split meant the
window's smoke job cloned the server and tested against whatever `main` happened to be — there was never a commit
where "this window + this server" was known good. One tree, one build graph, one dependency set, one lint gate.
