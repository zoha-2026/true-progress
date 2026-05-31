# True Progress Message Shapes

Start:

- `我开始做：范围是 <scope>；先做 <phase1>，不会碰 <boundary>。`

Evidence update:

- `真实进度：已完成 <x>/<y>；最新输出是 <path>，mtime <time>；下一步 <next>。`
- `阶段进度：<phase> 已完成，发现 <finding>；现在转到 <next phase>。`
- `进度更新：测试已跑到 <n>/<total>，当前失败 <k> 个；我在看 <file/log>。`

Waiting on another worker:

- `真实进度：已交给 <Claude/subagent>，本地已完成 <local evidence>；目前暂无新的可验证返回，下一步等它输出后合并。`

Stall/blocker:

- `真实进度：卡在 <blocker>；最后可验证状态是 <evidence>。我先 <retry/narrow/ask>。`

Final summary before `任务结束`:

- `完成：<artifact/result>。验证：<tests/log/counts>。结论：<decision>.`
