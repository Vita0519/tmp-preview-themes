# tmp-preview-themes

[tmp-preview](https://github.com/Vita0519/tmp-preview-deploy) 临时预览站的主题索引仓库。

站点后台 → 设置 → 外观 → **主题商店** → 「精选 / 全部」列的就是这里的 `index.json`。
装一套主题不用改代码：库里放一份 `theme.json` + 一张 `preview.png`，把条目加进索引，PR 合并即可。

## 目录结构

```
index.json                 # 商店列表（唯一入口，站点只读这一个文件）
themes/
  aurora/
    theme.json             # 主题本体：一份 CSS 语义令牌清单
    preview.png            # 商店卡片头图（480×300 左右，≤256KB）
    README.md
```

## 装主题（站点管理员）

不必手填仓库地址：商店「精选」里点安装即可。想装本仓库之外的仓库，用「自定义源」填 `owner/repo`。

## 发布一套主题

```bash
# 1. 用站点仓库里的脚手架生成（会拿内置 noir/ivory 当底，按主色色相染色）
python scripts/theme_new.py --id aurora --name 极光 --accent "#2dd4bf" --out themes/aurora

# 2. 改 desc / author，想微调就手改 theme.json 里的十六进制值

# 3. 校验（白名单、id、preview、min_version 全查一遍）
python scripts/theme_check.py .
```

`scripts/` 在站点仓库 [tmp-preview-deploy](https://github.com/Vita0519/tmp-preview-deploy) 里，
本仓库的 CI 会把它 clone 下来跑同一份校验，所以本地过了 CI 基本也会过。

## index.json 字段

```json
{
  "version": 1,
  "updated_at": "2026-12-02",
  "themes": [
    {
      "id": "aurora",                       // 必填，2-40 位小写字母/数字/连字符，全局唯一
      "name": "极光",                        // 必填，40 字以内
      "author": "vita",
      "desc": "一句话说清是什么气质",
      "mode": "dark",                       // dark | light
      "version": "1.0.0",                   // 必须和 theme.json 里的一致
      "tags": ["深色", "青绿"],              // 最多 6 个，商店按它搜
      "repo": "Vita0519/tmp-preview-themes",// 必填，owner/repo
      "path": "themes/aurora/theme.json",   // 必填，指向 theme.json
      "preview": "themes/aurora/preview.png",
      "min_version": "3.2.0",               // 低于这个站点版本只提示，不拒装
      "homepage": ""
    }
  ]
}
```

## 审核口径

- 只收 `theme.json` 令牌清单，**不接受任何脚本 / CSS 文件**。主题是声明式的，没有执行入口。
- 令牌值不能出现外链 `url()`（`data:image` 内联图除外）、`expression()`、`@import`。
- 不做「仿站」主题：不要冒用别人产品的名字、图标、配色做混淆。
- 语义色（警告 / 危险 / 推荐金）建议保留原意，别把「危险」染成绿色。

## 许可

本仓库的主题清单与预览图以 CC0 释出，随便改随便用。站点本体另按 AGPL-3.0。
