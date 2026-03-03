# PromptDB

本项目是一个 Windows 本地 Prompt 管理桌面应用（PySide6 + SQLite），支持：
- 托盘常驻
- 全局热键 `Ctrl+Alt+P` 呼出搜索面板
- 实时检索（FTS5 优先，自动 LIKE 降级）
- 一键复制 / 复制并自动粘贴
- Prompt 新建编辑、收藏、变量模板
- JSON 导入导出

## 目录结构

```text
prompt_db/
  README.md
  requirements.txt
  pyproject.toml
  app/
    __init__.py
    main.py
    ui_palette.py
    ui_editor.py
    ui_vars.py
    models.py
    db.py
    search.py
    hotkey.py
    win_paste.py
    settings.py
    import_export.py
    utils.py
    assets/
      icon.ico
  tests/
    test_db.py
    test_template.py
  scripts/
    build.ps1
    run_dev.ps1
```

## 安装

```powershell
cd prompt_db
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 运行

```powershell
python -m app.main
```

或：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\run_dev.ps1
```

## 打包（PyInstaller）

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

生成：`dist\PromptDB\PromptDB.exe`

## 快捷键说明

- 全局：`Ctrl+Alt+P` 打开搜索面板
- 面板内：
  - `Up/Down` 选择结果
  - `Enter` 复制并关闭
  - `Ctrl+Enter` 复制 + 自动粘贴并关闭
  - `Alt+Enter` 编辑当前 Prompt
  - `Ctrl+N` 新建 Prompt
  - `Ctrl+F` 收藏/取消收藏
  - `Esc` 关闭面板

## 数据存储位置

- 数据库：`%APPDATA%\PromptDB\prompts.db`
- 设置：`%APPDATA%\PromptDB\settings.json`

## 搜索策略

- query 为空：按 `favorite > last_used_at > use_count > updated_at` 展示
- query 非空：
  1. 先走 FTS5 `MATCH + bm25`
  2. 再做综合评分：`favorite + recency + fts_rank + use_count`
- 如果当前 Python 的 SQLite 未启用 FTS5：自动降级到 LIKE 搜索，并在 UI/托盘提示

## 热键实现说明

- 使用 `RegisterHotKey + WM_HOTKEY + MOD_NOREPEAT`
- 消息监听采用 Qt `nativeEventFilter`（方案 A）
- 原因：热键事件最终进入 Qt 主线程消息循环，避免额外线程与 UI 线程同步复杂度，更稳定

## 变量模板

- `body` 中 `{{var}}` 会被识别为变量
- 若 `variables_schema` 有配置，则优先使用 schema（label/default/required/help）
- 若 schema 为空，则自动从正文推断
- 选择 Prompt 时会弹出变量填写框，渲染后再复制/粘贴

## 导入导出

- 托盘菜单 `Export`：导出全量 JSON
- 托盘菜单 `Import`：按 `id` 执行 upsert 导入

## 常见问题

1. 全局热键无效 / 被占用
- 现象：托盘提示 `RegisterHotKey failed`
- 处理：托盘 `Settings` 改成别的组合键，例如 `CTRL+ALT+O`

2. FTS5 不可用
- 现象：托盘提示降级；面板显示 `FTS5 unavailable`
- 处理：功能可正常使用 LIKE 搜索。若要启用 FTS5，请使用包含 FTS5 的 Python/SQLite 发行版。

3. Ctrl+Enter 自动粘贴失败
- 现象：托盘提示 `Paste failed`
- 原因：目标窗口不允许被切回前台或焦点切换失败
- 处理：文本已在剪贴板，手动 `Ctrl+V` 即可

## 开机自启（Windows）

方式 A（启动文件夹）：
1. `Win + R` 输入 `shell:startup`
2. 放入 `PromptDB.exe` 快捷方式

方式 B（任务计划程序）：
1. 新建任务
2. 触发器选择“登录时”
3. 操作选择 `dist\PromptDB\PromptDB.exe`

## 测试

```powershell
pytest -q
```

## 安全说明

- 当前版本所有数据仅存本地，不上传云端
- 后续可在数据库层加密（TODO）
