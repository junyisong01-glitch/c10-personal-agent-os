# Skill 02 · Vercel 部署上线

## 一句话
把本地做好的 Web 应用部署到 Vercel，拿到一个永久、可点开就用的链接（免备案、海外可访问）。

## 来源（真实用过，有据可查）
- C6《homework-solver-web》部署到 `https://homework-solver-web.vercel.app`（真实上线，用户自己填的 DeepSeek Key）

## 适用场景
- 做出来的网页想让别人「点开就能用」，而不是只能看本地文件
- 需要「全球可访问」链接的时候

## 步骤（SOP）
1. 本地确认应用能跑通（输入→处理→输出）
2. 代码推到 GitHub 仓库
3. Vercel 导入该仓库并部署
4. 需要 API Key 的，把 Key 只填到 Vercel 的环境变量（绝不写进代码/前端）
5. 拿到 `xxx.vercel.app` 链接，自测一遍

## 使用记录

**使用次数：2 次**
**最近一次使用：2026-12-01** —— 把自己的技能库索引页 `skills/index.html` 部署到 `https://c10-skill-index.vercel.app`

| 日期 | 场景 | 结果 | ΔR（原以为 → 实际） |
|---|---|---|---|
| 2026-11-21 | C6《homework-solver-web》上线，用户自己在 Vercel 填 DeepSeek Key | `https://homework-solver-web.vercel.app` 可访问，Key 只进环境变量 | 原以为「部署成功＝上线成功」；实际 `.vercel.app` 在中国大陆打不开，「全球可访问」不等于「我在国内点得开」 |
| 2026-12-01 | C10 技能库索引页（`skills/index.html`，5,091 B，SKILL-01～06 六张卡）部署上线 | `https://c10-skill-index.vercel.app`，`curl` 200 / 0.66 秒 / 5,091 B，与本地文件字节一致；账号 `junyisong01-2560` | 原以为「部署完看一眼首页就行了」；实际要核到字节数，才知道线上跑的不是旧版本 |

## 迭代记录

**v1（2026-11-17 建）→ v2（2026-12-01 改）**

- v1 第 5 步写「拿到 `xxx.vercel.app` 链接，自测一遍」。
- v2 加第 6 步：**上线后用 `curl -sI` 核状态码，再用 `-o` 存下来比字节数**，跟本地文件对一遍；并加一条备注「`.vercel.app` 国内访问受限，交付时要主动说明」。
- 改的理由：C6 那次只看「页面能打开」，没核过线上跑的是不是刚推的那一版；C10 这次 5,091 B 一核就确认线上＝本地，这一步 30 秒，能省掉最难查的一类问题。
