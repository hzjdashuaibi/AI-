# AI Agent Delivery Hub

这是一个可直接用于申请材料、演示录屏和截图的 AI Agent 全栈示例项目，主题为“智能投标与知识协作平台”。

## 项目结构

```text
ai-agent-demo/
  backend/
    app.py
    requirements.txt
  frontend/
    index.html
    styles.css
    script.js
```

## 功能亮点

- 创建 AI 项目并录入应用场景、目标用户、知识来源
- 调用多 Agent 工作流，模拟需求解析、知识检索、方案生成、质量复核
- 展示平台指标、项目列表、案例摘要和运行结果
- 适合作为“我已经用 Agent/AI 实际构建过什么”的证明材料

## 后端启动

```powershell
cd D:\codexdata\test\ai-agent-demo\backend
python -m pip install -r requirements.txt
python -m uvicorn app:app --reload
```

默认地址：`http://127.0.0.1:8000`

## 前端启动

可以直接双击打开 `frontend/index.html`，也可以使用静态服务器打开。

如果你有 Python：

```powershell
cd D:\codexdata\test\ai-agent-demo\frontend
python -m http.server 5500
```

浏览器访问：`http://127.0.0.1:5500`

## 推荐演示流程

1. 创建一个项目，例如“智慧园区 AI 投标助手”
2. 录入知识来源，如招标文件、历史案例、产品能力手册
3. 运行 Agent 工作流
4. 截图平台指标、项目列表和 Agent 运行结果
5. 将截图与项目说明文字一起提交
