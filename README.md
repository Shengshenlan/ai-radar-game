# 鉴AI门诊部

纯前端 H5 游戏。判断眼前的内容偏 AI 风格还是真人风格。每次提交后会揭晓题库答案和已记录的厂商。结算页可以展开「本局答案与来源」。

## 运行

直接打开 `index.html` 即可玩内置题库。要通过 HTTP 读取同目录的 `questions.json`，可以在解压后的文件夹运行：

```bash
python3 -m http.server 8000
```

在浏览器打开 `http://localhost:8000`。也可以把这三个文件放到 GitHub Pages 的发布目录。浏览器已有的自定义题库会保留。若要切回随包题库，可在游戏内选择「恢复默认题库」。

## 题库来源

原题中的 15 道真人风格题显示「来自于真人」，其余 17 道原题显示「来自谷歌」。题库答案描述内容风格，厂商标签记录生成来源。

40 道新题由阿里巴巴、DeepSeek、阶跃星辰和商汤科技的模型生成，每家 10 道。每种媒介的两个主题共用同一套提示词和游戏渲染器。图文题的标注厂商对应配文来源，配图使用内置咖啡馆和橘猫插画。

## 题库字段

`vendor` 存生成厂商，`imageSource` 存配图来源。两者可省略。题库工具导出的 JSON 会保留这些字段。

- `x_tweet` 使用 `author`、`handle`、`text`。
- `md_doc` 使用 `author`、`title`、`text`，支持标题、列表、引用和代码块。
- `web_page` 使用地址栏标题、`webStyle`、`webBadge`、`webHero`、`webSub`、`webCards` 渲染预览。
- `zhihu_article` 使用 `title`、`author`、`handle`、`text`，正文可滚动。
- `image_article` 通过 `scene` 选择内置插画，也可以通过 `imageUrl` 引用图片。
