# 本地开发启动(macOS,从源码)

已验证流程(uv + node,Python 需 3.10–3.13)。在项目根目录执行:

```bash
# 1. 独立 venv(用 uv,避免污染系统/其它环境)
#    需 Python 3.10–3.13(任一即可),uv 会自动挑选
uv venv .venv
#    若系统默认 Python 不在该范围,显式指定一个已装版本:
#      uv venv .venv --python 3.12

# 2. 构建前端并拷到包目录(Web UI 必需)
cd console && npm ci && npm run build && cd ..
mkdir -p src/qwenpaw/console && cp -R console/dist/. src/qwenpaw/console/

# 3. editable 安装
uv pip install --python .venv/bin/python -e .

# 4. 初始化
.venv/bin/qwenpaw init --defaults --accept-security

# 5. 启动(浏览器打开 http://127.0.0.1:8088/ 配置模型)
.venv/bin/qwenpaw app
```

## 注意事项

- **uv 创建的 venv 默认不带 pip**:用 `uv pip install --python .venv/bin/python ...`,不要用 `.venv/bin/python -m pip`(会报 `No module named pip`)。
- **`init` 需加 `--accept-security`**:`--defaults` 在无 TTY 环境(脚本/CI)仍会弹交互式安全确认,导致 `OSError: [Errno 22] Invalid argument`。
- **数据目录是 `~/.copaw/`**(改名遗留,非 `~/.qwenpaw/`);密钥在 `~/.copaw.secret`。
- **editable 模式**:改 `src/qwenpaw/` 下的 Python 代码重启 `qwenpaw app` 即生效;改 `console/` 前端需重新 `npm run build` 并重新拷贝 dist。
