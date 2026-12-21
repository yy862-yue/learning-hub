# Learning Hub（原 90 Days English）

四学科学习管理 PWA：English、Python、C、FPGA。保留原仓库名 `90-days-english`，扩展为 12 周（84 天）学习计划。

## 功能
- 首页：每日 240 分钟安排、整体进度和学科进度。
- 今日任务：英语45分钟、Python60分钟、C45分钟、FPGA90分钟，逐项打卡。
- 12周计划：84天逐日任务、每周目标和验收成果。
- 学科中心：四科阶段路线与完成统计。
- 学习资料：按学科筛选、关键词搜索、添加自定义链接。
- 学习记录：笔记、统计。
- 数据管理：JSON 导出和恢复。
- PWA：Service Worker 离线缓存，可在 Android Chrome 安装。

## 部署
将本目录中的文件和 `icons/` 文件夹内容上传到 GitHub 仓库根目录。GitHub 仓库 Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save。等待发布完成后打开 GitHub Pages 地址。

## 本地数据
学习记录保存在当前浏览器的 localStorage。原版 `90days-english-v1` 中的词汇和阅读笔记会在首次启动时迁移到新版本；旧英语打卡保存在迁移快照中，不会伪装成新课程完成记录。定期导出 JSON 备份。

## 注意
- 12周为84天课程。实际日期可在「12周计划」设置。
- FPGA 的 XDC 时钟、IO 延迟和引脚约束必须按实际开发板型号、原理图和外设规格填写；当前未写死板卡参数。
- 仿真波形检查与静态时序分析（STA）是不同验证手段，应结合使用。
- 外部学习资料需要联网；离线缓存的是 App 本身。
