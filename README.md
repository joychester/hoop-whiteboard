# hoop-whiteboard

A basketball coach's tactics board that runs in the browser. Coaches place players, draw cuts, screens, dribbles, passes and shots step by step, then play the play back as an animation so players can see what the coach means.

一个在浏览器里用的篮球战术板：教练摆好球员站位，按步骤画出跑位、掩护、运球、传球和投篮，再用动画播放出来，让球员一看就懂。

**Open it / 打开：** https://joychester.github.io/hoop-whiteboard/

![Pick & Roll mid-play on desktop, with named players and cartoon avatars / 桌面版：挡拆播放中，球员带名字和卡通头像](docs/screenshot-desktop.png)

<p align="center"><img src="docs/screenshot-mobile.png" width="320" alt="Mobile view in Chinese / 手机版中文界面"></p>

## Features / 功能

- Half court with offense (1–5) and defense (X1–X5) / 半场，进攻 1–5 号，防守 X1–X5
- Tools: place, run, screen, pass, shoot, order, erase, undo / 工具：摆位、跑位、掩护、传球、投篮、顺序、擦除、撤销
- Animation details: dribble bounce, arcing shot into the hoop, screener plants both feet, cutters reach out for the ball / 动画细节：运球弹跳、投篮弧线入筐、掩护站稳双脚、切入伸手要球
- Order within a step: same number runs together, lower number goes first / 步内顺序：数字相同同时进行，数字小的先做
- Playback: play, pause, replay, previous / next step, scrubber, 0.5×–2× speed / 播放、暂停、重播、上一步 / 下一步、进度条、0.5×–2× 倍速
- A note per step, shown during playback / 每一步可写说明，播放时显示
- 7 sample plays: Pick & Roll, Give & Go, Down Screen, Backdoor Cut, Dribble Handoff, Drive & Kick, Box BLOB / 7 个示例战术
- Player names and cartoon avatars / 球员名字和卡通头像
- Chinese / English switch / 中英文切换
- Share link: the play travels inside the URL and auto-plays when opened / 分享链接：战术编码在网址里，打开后自动播放
- Save plays in the browser, or share them as JSON / 战术保存在浏览器里，也可以导出 JSON 分享

It is a single `index.html` with no build step. Saved plays live in each viewer's browser (localStorage); use Export / Import JSON to move a play between devices.

整个项目只有一个 `index.html`，不需要构建。保存的战术存在各自的浏览器里，换设备请用“导出 / 导入 JSON”。
