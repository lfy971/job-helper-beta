# 招聘资料助手 · T01 内测发布版

项目五 T01 的安全发布副本：只包含运行所需的代码、依赖清单、模板和教师核准的合成教学数据。

## 启动

在含 `app.py` 的目录打开终端：

```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

浏览器打开终端提示的地址（通常是 http://localhost:8501）。

## 第一次使用：导入合成数据

首次启动会创建空资料库（`data/jobs.db`，不入 Git）。切到「资料管理视图 → Excel 批量导入」，选择
`materials/01_教学模拟招聘资料_20条.xlsx`，检查预览后点「确认批量导入」。重复导入会自动跳过已有记录。

导入后回到「求职者视图」，搜索样例中的企业名即可试用检索、查看原文和问答。

## 配置（模型接口）

真实 AI 问答需要三项配置，变量名以代码实际读取为准（见 `core/extractor.py`）：

- `COURSE_API_KEY`
- `COURSE_BASE_URL`
- `COURSE_MODEL`

本地运行时：把 `.env.example` 复制为 `.env`，填入教师批准的测试值。`.env` 不要提交到 Git。

云端部署时：在这三项写到平台的 Secrets 配置区，不要上传 `.env`。没有可用的接口时，搜索、原文查看和 Excel 导入仍可正常使用，AI 功能记为待验。

## 说明

- 数据库路径相对项目根目录（`data/jobs.db`），换电脑或换目录启动不需要改代码。
- 云端 SQLite 文件在重启或重新部署后可能丢失，内测写入的数据不保证长期保存。
- 发布内容只使用合成教学数据，不含真实招聘资料、个人信息和真实数据库。
