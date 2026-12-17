# Type Atlas / 字体设计灵感库

[访问图集](https://watermelon-2026.github.io/type-atlas/) · [Figure Atlas](https://watermelon-2026.github.io/figure-atlas/)

从视频、纪录片、海报中观察文字如何组织画面。目前收录 12 张原始截图：首批 9 张来自《字体设计收集》，第二批 3 张来自《电诈 摇滚 吴哥窟》。截图不裁剪、不重新编码，保留原构图，详情附设计拆解和原作出处。截图权利归原作者，仓库不包含 PPT 或完整视频。案例按应用场景、字的角色、设计手法组织，每件附布局拆解、使用说明和来源记录。

## 浏览与排版
- 大屏左侧固定介绍、搜索与筛选，右侧三列瀑布流；1240px 及以下两列。820px 及以下为上下布局，560px 及以下单列。
- 导航及说明用系统无衬线；页面大标题使用 Noto Serif SC 子集，授权见 assets/OFL-NotoSerifSC.txt。子集用于网站标题，不用于替换截图里的字。
- 三组筛选可叠加，组内单选。关键词检索标题、影片名、手法及说明。可以随机打开当前筛选结果，收藏保存在当前浏览器。
- 案例可通过 #case=ink-cut 一类链接直接打开。

## 维护
入口 index.html；案例数据 assets/cases.js；样式 assets/style.css；交互 assets/app.js。新增案例需填写唯一且不随排序变化的 id（小写字母、数字或连字符）、收录编号 no、原图 image（路径、尺寸、替代文字）与作品 work（作者、片名、官方链接）。新字未覆盖到时会回落到系统字体，可按需扩充子集。

在仓库根目录运行 python3 -m http.server 8000，打开 http://localhost:8000/。无构建或后端依赖。GitHub Pages 从本独立仓库的 main 分支、根目录发布。

[食贫道《何以当归 2》 · 哔哩哔哩](https://www.bilibili.com/list/39627524?bvid=BV1g44y1t7Dm&oid=975842099)

[食贫道《电诈 摇滚 吴哥窟》 · 哔哩哔哩](https://www.bilibili.com/video/BV1ssAWzNESr/)
