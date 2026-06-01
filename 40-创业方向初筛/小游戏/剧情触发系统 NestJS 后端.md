**剧情触发系统 NestJS 后端**已全部落地，共 **20个文件**，可直接 `npm install && npm run start:dev` 运行。

---

### 已完成的文件清单

|层级|文件|说明|
|---|---|---|
|**接口**|`common/interfaces/game-events.interface.ts`|事件类型、条件、动作全局定义|
|**Schema** × 6|`chapter.schema.ts` `dialogue-tree.schema.ts` `trigger-config.schema.ts` `player-chapter-progress.schema.ts` `player-dialogue-state.schema.ts` `npc-relationship.schema.ts`|Mongoose Schema + 索引|
|**Service** × 4|`event-bus.service.ts` `trigger-engine.service.ts` `dialogue.service.ts` `chapter-progress.service.ts`|核心业务逻辑|
|**Controller** × 3|`dialogue.controller.ts` `chapter.controller.ts` `trigger.controller.ts`|REST API|
|**DTO** × 3|`dialogue.dto.ts` `chapter.dto.ts` `trigger.dto.ts`|class-validator 校验|
|**Module** × 5|`app.module.ts` `event-bus.module.ts` `trigger-engine.module.ts` `dialogue.module.ts` `chapter.module.ts`|依赖注入串联|
|**启动**|`main.ts` `package.json` `.env.example` `README.md`|可运行|

---

### 核心设计亮点

- **事件驱动解耦**：合成/装修系统只需 `eventBus.publish()`，触发引擎自动评估条件并执行动作，无需关心对话逻辑
- **AND/OR 条件引擎**：`evaluationMode` 字段支持复杂条件组合，可扩展
- **冷却机制**：防止同一触发器频繁触发，提升体验
- **动作链式执行**：条件满足后可同时发道具、改好感度、解锁章节、触发新对话

---

### 快速启动

**bash**

复制

```bash
cd server-src
cp .env.example .env   # 填写 MongoDB 地址
npm install
npm run start:dev
# 访问 http://localhost:3000/api-docs 查看 Swagger 文档
```

---

### 待对接的 TODO

代码中已标注 `// TODO` 的地方：

1. `checkPlayerHasItem` / `checkPlayerCurrency` / `checkAffinity` → 对接实际游戏服务
2. Controller 中 `playerId` 硬编码 → 对接 JWT 认证
3. 冷却缓存（内存 Map）→ 持久化到 Redis
4. `DialogueService.executeActions()` → 实际执行道具发放

---

需要我继续推进哪个方向？

- 对接合成系统的事件发布（在合成服务中注入 `EventBusService`）
- Cocos Creator 客户端对话 UI 组件
- 补完 TODO 中的具体服务对接代码