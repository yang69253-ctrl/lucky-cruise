# 剧情数据录入规范

剧情必须按原著顺序录入。此文件定义格式，不代表任何章节内容已经录入或校对完成。

## 章节对象示例（结构示例，非真实剧情）
```json
{
  "chapterId": 542,
  "title": "",
  "sequence": 1,
  "verification": "needs_review",
  "segments": [
    {
      "segmentId": "ch542-seg001",
      "sequence": 1,
      "viewpoint": "",
      "sceneId": "",
      "summary": "",
      "clueIds": [],
      "interactions": [],
      "verification": "needs_review",
      "sourceNotes": ""
    }
  ]
}
```

## 字段规则
- `chapterId` 使用原著文件中的章节标题编号；若标题与正文编号冲突，以文件标题和原文顺序定位，并在 `sourceNotes` 记录异常。
- `sequence` 表示副本内实际阅读顺序，不允许按人物或地点重新排序。
- `viewpoint` 仅在原文能够确认时填写，不推断未明确的内心视角。
- `summary` 使用简洁原创转述，不复制长段正文或对白。
- `interactions` 只能把原文已有场景、物品、线索转成查看操作，不新增剧情事实。
- `verification` 仅允许 `verified` 或 `needs_review`。
- 未核实的章节、事件、人物关系和时间标记不得作为已确认事实显示给玩家。

## 线索对象
```json
{
  "clueId": "clue-example-001",
  "title": "",
  "description": "",
  "firstAppearsIn": 542,
  "relatedSegments": [],
  "verification": "needs_review"
}
```

## 校对流程
1. 以原著章节标题定位章节边界。
2. 顺序读取该章全文，记录事件先后与视角切换。
3. 将可交互内容与纯叙事内容区分。
4. 记录线索首次出现位置。
5. 完成复核后才将状态改为 `verified`。
6. 最终对第542—627章进行一次全局顺序与重复项检查。
