# Output Templates

Use these templates exactly enough that another Codex can reproduce stable output.

## Lightweight Candidate Table

Use this before downloading or transcribing anything.

```markdown
# {keyword} 前20条选题候选池

采集条件: 抖音搜索 `{keyword}` / 视频 / 最多点赞 / 一周内

说明: 这一步只做轻筛，不下载、不转写。请用户从候选池里选择要深挖的视频。

| 序号 | 标题/简介 | 作者 | 发布时间 | 点赞 | 评论 | 收藏 | 分享 | 标签 | 总分 | 建议 | 建议动作 | 判定理由 |
|---:|---|---|---|---:|---:|---:|---:|---|---:|---|---|---|
| 1 | ... | ... | 2026-06-28 16:45 | 0 | 0 | 0 | 0 | ... | 0 | 优先深挖 | ASR/OCR/ASR+OCR/跳过 | ... |
```

After the table, always add:

```markdown
请选择要深挖的序号。比如: 要第4条 / 第4和第10条 / 第1条走OCR。
```

## Selected Video Copy Report

Use this only after the user chooses videos.

```markdown
# {keyword} 已选视频文案

说明: 以下内容只来自用户选择的视频。每条先列视频基础信息，再列提取出的文案和价值输出判断。

## 1. {title}

### 视频基础信息

- 视频ID: {aweme_id}
- 作者: {author}
- 发布时间: {publish_time}
- 点赞: {digg_count}
- 评论: {comment_count}
- 收藏: {collect_count}
- 分享: {share_count}
- 标签: {tags}
- 链接: {url}
- 提取方式: ASR / OCR / ASR+OCR

### 文案

{transcript_or_ocr_text}

### 价值输出

- 价值单元类型: 原因解释 / 操作方法 / 判断标准 / 避坑提醒 / 趋势判断 / 行动建议 / 案例拆解
- 价值单元内容: {one clear sentence}
- 可迁移逻辑: {why this can be reused in another account/industry}
- 可复用方向: {how the user's account can turn it into a topic}
- 最终判定: 可复用 / 可观察 / 不复用

---
```

## Full Data Export Fields

When the user asks for "所有数据", include or save structured data with:

```json
{
  "keyword": "",
  "rank": 1,
  "aweme_id": "",
  "title_desc": "",
  "author": "",
  "publish_time": "",
  "digg_count": 0,
  "comment_count": 0,
  "collect_count": 0,
  "share_count": 0,
  "tags": [],
  "url": "",
  "score_total": 0,
  "score_value_output": 0,
  "score_relevance": 0,
  "score_transferability": 0,
  "score_engagement": 0,
  "score_cost": 0,
  "recommendation": "",
  "next_action": "",
  "reason": ""
}
```

For selected videos, additionally include:

```json
{
  "extraction_method": "ASR/OCR/ASR+OCR",
  "raw_transcript": "",
  "clean_transcript": "",
  "ocr_text": "",
  "value_unit_type": "",
  "value_unit_content": "",
  "transfer_logic": "",
  "reuse_direction": "",
  "final_decision": ""
}
```
