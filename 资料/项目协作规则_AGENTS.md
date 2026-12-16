# 项目协作规则

> 说明：这是《大唐乘风录》项目里给 AI 定的协作规则原件（AGENTS.md），游戏是根据金寻者的小说《大唐乘风录》做的非商业同人。文中链接指向项目内部文件，没有一起公开。

修改人物、章节、场景或人物素材时，先读 [人物美术军规](docs/character-art-rules.md)。每章须先完成人物名单及全身图、地图 Q 版、统一对话头像，再核对并锁定。修复交互、地形、战斗不得顺手换脸、换衣或重绘人物。

当前探索由郑东霆带队，祖悲秋在关键剧情、背椅及配合战斗中出场。事项进度见 [任务事项](docs/任务事项.md)。

已定稿人物以 `docs/character-art-lock.json` 为基准。涉及人物或素材绑定的改动后，运行 `node scripts/check-character-art-lock.mjs`；校验失败须核对差异，禁止为消除失败自动生成、覆盖或刷新锁。未经用户明确要求，不主动改变已定稿造型。用户已授权的造型修改、技术修复与缺项补齐按授权范围继续，不重复询问。

当前第二章人物审核册为 `outputs/chapter2-character-bible-v2/index.html`，连青颜已按用户要求修正为女扮男装的女性造型。第二章相关素材修改后还须分别校验V1历史审核锁与V2当前审核锁：`node scripts/check-character-art-lock.mjs --manifest outputs/chapter2-character-bible-v1/review-lock.json` 和 `node scripts/check-character-art-lock.mjs --manifest outputs/chapter2-character-bible-v2/review-lock.json`。不覆盖历史图册或自动刷新锁；用户反馈驱动的改稿保留原稿与身份依据。
