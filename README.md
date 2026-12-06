# Maozi AI Assets

用于在不同 Coding Agent 中复用的个人技能。

## 安装个人偏好技能

使用 [Vercel skills CLI](https://github.com/vercel-labs/skills)，将[个人偏好技能](skills/maozi-personal-preferences/SKILL.md)全局安装到 Codex。

```sh
npx skills add christolan/maozi-ai-assets \
  --skill maozi-personal-preferences --agent codex --global
```

如果使用其他 Agent，将 `codex` 替换为[对应的 Agent 标识](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)，例如 `claude-code`。
