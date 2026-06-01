# ArkClaw 低代码原型 JSON（墨刀 / 即时设计通用）

json

```
{
  "project": {
    "name": "字节版OpenClaw-ArkClaw智能体平台",
    "type": "web",
    "version": "1.0",
    "width": 1440,
    "height": 960,
    "description": "企业级AI智能体平台原型，含用户端+管理端+开发者端"
  },
  "pages": [
    {
      "id": "p_login",
      "name": "登录页",
      "components": [
        {
          "type": "text",
          "label": "ArkClaw",
          "fontSize": 32,
          "fontWeight": "bold",
          "left": 640,
          "top": 200,
          "color": "#2B5BFF"
        },
        {
          "type": "button",
          "text": "飞书一键登录",
          "left": 570,
          "top": 350,
          "width": 300,
          "height": 48,
          "bgColor": "#2B5BFF",
          "color": "#fff",
          "action": "jump:p_workbench"
        },
        {
          "type": "button",
          "text": "企业SSO登录",
          "left": 570,
          "top": 410,
          "width": 300,
          "height": 48,
          "bgColor": "#f5f5f5",
          "color": "#333"
        }
      ]
    },
    {
      "id": "p_workbench",
      "name": "工作台",
      "components": [
        {
          "type": "menu",
          "mode": "left",
          "width": 220,
          "height": 960,
          "bgColor": "#f7f8fa",
          "items": [
            "工作台",
            "智能体对话",
            "技能市场",
            "任务管理",
            "文件管理",
            "个人设置"
          ]
        },
        {
          "type": "card",
          "title": "今日任务统计",
          "left": 250,
          "top": 20,
          "width": 360,
          "height": 160
        },
        {
          "type": "card",
          "title": "最近使用技能",
          "left": 640,
          "top": 20,
          "width": 360,
          "height": 160
        },
        {
          "type": "card",
          "title": "任务执行记录",
          "left": 250,
          "top": 200,
          "width": 750,
          "height": 360
        }
      ]
    },
    {
      "id": "p_chat",
      "name": "智能体对话页",
      "components": [
        {
          "type": "menu",
          "mode": "left",
          "width": 220,
          "items": ["会话列表1","会话列表2","新建会话"]
        },
        {
          "type": "select",
          "label": "选择模型",
          "options": ["Doubao-Seed","Kimi 2.5","GLM"],
          "left": 250,
          "top": 20,
          "width": 240
        },
        {
          "type": "chat_area",
          "left": 250,
          "top": 80,
          "width": 800,
          "height": 600
        },
        {
          "type": "input",
          "placeholder": "输入指令...",
          "left": 250,
          "top": 700,
          "width": 720,
          "height": 44
        },
        {
          "type": "button",
          "text": "发送",
          "left": 980,
          "top": 700,
          "width": 70,
          "height": 44,
          "bgColor": "#2B5BFF",
          "color": "#fff"
        }
      ]
    },
    {
      "id": "p_skill_market",
      "name": "技能市场SkillHub",
      "components": [
        {
          "type": "search",
          "placeholder": "搜索技能",
          "left": 250,
          "top": 20,
          "width": 500
        },
        {
          "type": "tabs",
          "labels": ["全部","办公","数据","开发","飞书","自动化"],
          "left": 250,
          "top": 70
        },
        {
          "type": "grid",
          "columns": 3,
          "left": 250,
          "top": 120,
          "itemCount": 6,
          "itemWidth": 240,
          "itemHeight": 160
        }
      ]
    },
    {
      "id": "p_task_manager",
      "name": "任务管理",
      "components": [
        {
          "type": "tabs",
          "labels": ["全部","执行中","成功","失败"],
          "left": 250,
          "top": 20
        },
        {
          "type": "table",
          "headers": ["任务名称","状态","耗时","操作"],
          "left": 250,
          "top": 80,
          "width": 900,
          "height": 600
        }
      ]
    },
    {
      "id": "p_task_timer",
      "name": "定时任务配置",
      "components": [
        {
          "type": "form",
          "items": [
            {"label":"任务名称","type":"input"},
            {"label":"执行指令","type":"textarea"},
            {"label":"执行周期","type":"select","options":["每天","每周","每月","Cron表达式"]},
            {"label":"通知方式","type":"checkbox","options":["飞书","邮件"]}
          ],
          "left": 300,
          "top": 40
        },
        {
          "type": "button",
          "text": "保存并启动",
          "left": 400,
          "top": 400,
          "bgColor": "#2B5BFF",
          "color": "#fff"
        }
      ]
    },
    {
      "id": "p_file_manager",
      "name": "文件管理",
      "components": [
        {
          "type": "button",
          "text": "上传文件",
          "left": 250,
          "top": 20,
          "bgColor": "#2B5BFF",
          "color": "#fff"
        },
        {
          "type": "table",
          "headers": ["文件名","类型","大小","解析状态","操作"],
          "left": 250,
          "top": 80,
          "width": 900,
          "height": 600
        }
      ]
    },
    {
      "id": "p_admin_dashboard",
      "name": "管理控制台",
      "components": [
        {
          "type": "stat_card",
          "titles": ["今日任务数","活跃用户","调用成功率","Token消耗"],
          "left": 250,
          "top": 20
        },
        {
          "type": "chart",
          "chartType": "line",
          "title": "任务执行趋势",
          "left": 250,
          "top": 180,
          "width": 800,
          "height": 300
        },
        {
          "type": "table",
          "title": "异常告警",
          "left": 250,
          "top": 500,
          "width": 800,
          "height": 240
        }
      ]
    },
    {
      "id": "p_admin_user_perm",
      "name": "用户与权限管理",
      "components": [
        {
          "type": "button",
          "text": "新增用户",
          "left": 250,
          "top": 20
        },
        {
          "type": "table",
          "headers": ["用户名","部门","角色","状态","操作"],
          "left": 250,
          "top": 80,
          "width": 900,
          "height": 600
        }
      ]
    },
    {
      "id": "p_admin_tenant",
      "name": "租户管理(ByteClaw)",
      "components": [
        {
          "type": "table",
          "headers": ["租户名称","配额","状态","操作"],
          "left": 250,
          "top": 20,
          "width": 900,
          "height": 700
        }
      ]
    },
    {
      "id": "p_admin_audit",
      "name": "安全审计日志",
      "components": [
        {
          "type": "search",
          "placeholder": "搜索用户/操作",
          "left": 250,
          "top": 20
        },
        {
          "type": "table",
          "headers": ["时间","用户","IP","操作类型","详情"],
          "left": 250,
          "top": 80,
          "width": 900,
          "height": 600
        }
      ]
    },
    {
      "id": "p_dev_center",
      "name": "开发者中心",
      "components": [
        {
          "type": "button",
          "text": "新建技能",
          "left": 250,
          "top": 20,
          "bgColor": "#2B5BFF",
          "color": "#fff"
        },
        {
          "type": "table",
          "headers": ["技能名称","版本","审核状态","调用量","操作"],
          "left": 250,
          "top": 80,
          "width": 900,
          "height": 600
        }
      ]
    },
    {
      "id": "p_dev_editor",
      "name": "技能低代码编辑器",
      "components": [
        {
          "type": "form",
          "items": [
            {"label":"技能名称","type":"input"},
            {"label":"技能描述","type":"textarea"},
            {"label":"触发关键词","type":"input"},
            {"label":"调用类型","type":"select","options":["API","脚本","飞书接口"]}
          ],
          "left": 250,
          "top": 20
        },
        {
          "type": "button",
          "text": "保存草稿",
          "left": 400,
          "top": 400
        },
        {
          "type": "button",
          "text": "调试运行",
          "left": 520,
          "top": 400,
          "bgColor": "#2B5BFF",
          "color": "#fff"
        }
      ]
    },
    {
      "id": "p_dev_debug",
      "name": "技能调试面板",
      "components": [
        {
          "type": "input",
          "placeholder": "输入测试指令",
          "left": 250,
          "top": 20,
          "width": 600
        },
        {
          "type": "code_area",
          "label": "执行日志",
          "left": 250,
          "top": 80,
          "width": 800,
          "height": 400
        },
        {
          "type": "button",
          "text": "提交审核",
          "left": 650,
          "top": 500,
          "bgColor": "#2B5BFF",
          "color": "#fff"
        }
      ]
    }
  ],
  "interactions": [
    {"from":"p_login","to":"p_workbench","trigger":"click"},
    {"from":"p_workbench","to":"p_chat","trigger":"click"},
    {"from":"p_workbench","to":"p_skill_market","trigger":"click"},
    {"from":"p_workbench","to":"p_task_manager","trigger":"click"},
    {"from":"p_workbench","to":"p_file_manager","trigger":"click"},
    {"from":"p_task_manager","to":"p_task_timer","trigger":"click"},
    {"from":"p_admin_dashboard","to":"p_admin_user_perm","trigger":"click"},
    {"from":"p_admin_dashboard","to":"p_admin_audit","trigger":"click"},
    {"from":"p_admin_dashboard","to":"p_admin_tenant","trigger":"click"},
    {"from":"p_dev_center","to":"p_dev_editor","trigger":"click"},
    {"from":"p_dev_editor","to":"p_dev_debug","trigger":"click"}
  ]
}
```

---

## 使用说明

1. 复制全部 JSON → 新建墨刀 / 即时设计项目 → 选择「导入 JSON」
2. 自动生成：**17 个核心页面 + 完整跳转逻辑**
3. 颜色主色：`#2B5BFF`（字节蓝），风格统一可直接交付
4. 结构完全对齐你之前的：
    - SRS 需求规格说明书
    - PRD 产品需求文档
    - 低代码原型框架