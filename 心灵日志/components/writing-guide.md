# 心灵日志 · 续写与结构规范（给未来 AI 与自己）

## 核心定位
- 这是 **心灵日志（Memoir of the Mind）**，**不是**记录点位、胜率、K 线形态的交易流水账。
- 全书采用两层结构：
  - **Chapter 00（制度宪章）**：冷冰冰的学术规则与行为约束底座，完整保留中英文双语表格、参数表与条件流程图。
  - **Chapter 01 及以后（第一人称自我剖析）**：进入真实经历与内心解剖。**严格保留作者原始的笔风、短句节奏、呼吸感与笨拙的诚实感**——只修正错别字、人称漂移（统一为第一人称“我”）、明显口水/网文词和过度堆砌的名词，**绝不润色成油滑的 AI 文艺腔，绝不硬加鸡汤总结**。

## 目录结构
- `心灵日志/index.html`：封面与总目录（TOC）
- `心灵日志/assets/memoir.css`：全书通用样式表
- `心灵日志/chapters/part-0-chapter-000.html`：第 0 章（学术规则与 L0 制度宪章）
- `心灵日志/chapters/part-1-chapter-001.html`、`part-2-chapter-001.html` …：独立自我剖析章节
- `心灵日志/chapters/_template.html`：新章节 HTML 模板
- `心灵日志/components/memoir-method.md`：写作方法与头脑风暴指南（事实 / 记忆 / 推测 / 未知四分法与留白原则）

## 添加新章节时的标准动作
当有新的草稿需要整理为新章节（如 `Chapter 02`）时：
1. 复制 `chapters/_template.html` 的结构，生成 `chapters/part-2-chapter-001.html`，引用 `../assets/memoir.css`。
2. 保留作者原始语感与真实细节，统一第一人称“我”，仅做克制的文字纠错与断句整理。
3. 在 `index.html` 的 `<ul class="chapter-list">` 中新增本章卡片，链接到 `chapters/part-2-chapter-001.html`。
4. 更新上一章底部的 `.chapter-nav`，把“下一章（待续）”替换为指向新章节的真实链接。
5. 确保所有链接均为相对路径，本地直接双击 `index.html` 即可离线阅读。
