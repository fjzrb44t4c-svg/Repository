# Fandom 密码锁

纯 CSS + Wikitext 四位数字密码锁，可在 Fandom 维基上使用（无需 JavaScript）。

## 文件

| 文件 | 用途 |
|------|------|
| `fandom-password-lock/password-lock.css` | 粘贴到 `MediaWiki:Common.css` |
| `fandom-password-lock/password-lock.wikitext` | 粘贴到条目或模板 |
| `fandom-password-lock/preview.html` | 本地浏览器预览 |

## 快速接入

1. 将 `password-lock.css` 全文加入站点 CSS（需管理员权限）。
2. 将 `password-lock.wikitext` 中的 `<div class="fpl-lock">...</div>` 放入页面。
3. 默认密码：**2026**（依次点 2 · 0 · 2 · 6）。

## 修改密码

在 CSS 末尾搜索 `PASSWORD`，把选择器里的数字 id 改成目标密码。例如改成 `1357`：

```css
#fpl-d1-1:checked ~ #fpl-d2-3:checked ~ #fpl-d3-5:checked ~ #fpl-d4-7:checked ~ .fpl-ui .fpl-secret {
  display: block;
}
```

三处（锁定隐藏 / 解锁显示 / 密文显示）需一并修改。

## 说明

- 原理：隐藏 `radio` + `:checked` 兄弟选择器，正确组合时揭示 `.fpl-secret`。
- 仅适合剧透/彩蛋遮罩；密码写在 CSS 中，可被查看源码得知。
- 若维基过滤 `<input>`，需管理员调整 HTML 白名单。
