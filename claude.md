# Claude 工作准则

## 测试文件管理规范

**重要规则：所有功能测试必须在 `test/` 目录下进行**

### 规范说明

1. **测试目录结构**
   - 所有测试相关的脚本、文件必须统一放在 `test/` 目录下
   - 如果 `test/` 目录不存在，需要先创建

2. **适用范围**
   - API 测试脚本
   - 模型调用测试
   - 配置验证脚本
   - 任何临时测试代码

3. **禁止行为**
   - ❌ 不要在根目录直接创建测试脚本
   - ❌ 不要在配置目录（agents/）下创建测试文件
   - ❌ 不要污染工作目录结构

### 示例

✅ 正确做法：
```
/Users/a11080298/.openclaw/
├── test/
│   ├── doubao_test.py
│   ├── api_test.py
│   └── model_verification.py
├── openclaw.json
└── agents/
```

❌ 错误做法：
```
/Users/a11080298/.openclaw/
├── doubao_test.py          # 不应该在根目录
├── api_test.py             # 不应该在根目录
├── openclaw.json
└── agents/
```

---

**这条规则非常重要，必须严格遵守！**
