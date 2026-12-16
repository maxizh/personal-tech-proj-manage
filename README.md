# 个人技术项目知识管理 Playbook

[阅读完整 Playbook](skills/personal-tech-proj-manage/references/个人技术项目知识管理%20Playbook.md) · [查看 Codex Skill](skills/personal-tech-proj-manage/SKILL.md)

把个人项目笔记整理成技术领导能听懂、工程师能独立读懂的汇报。手册还覆盖详细设计文档、时序图复核、网站双语配图、上线验收和离线归档。可以直接阅读，也可以在 Codex 中安装 `$personal-tech-proj-manage`。

## 八章技术汇报

| 章节 | 要回答的问题 |
| --- | --- |
| 一、项目背景 | 为什么做？ |
| 二、设计需求 | 要做什么？ |
| 三、系统架构 | 系统怎么搭？ |
| 四、工作原理 | 系统怎么运行？ |
| 五、具体实现 | 我怎么设计？ |
| 六、技术难点 | 难在哪里？ |
| 七、解决方案 | 怎么解决？ |
| 八、验证与结果 | 怎么证明做对了？ |

## 在 Codex 中安装

向 Codex 发送下面这句话。

> 请用 $skill-installer 从 https://github.com/maxizh/personal-tech-proj-manage/tree/main/skills/personal-tech-proj-manage 安装 personal-tech-proj-manage。

安装目录包含技能指令、界面配置和手册全文。三者保留在同一目录结构内，技能通过相对路径读取规范。如果已经安装过同名的个人定制版，请先核对差异，保留自己的配置。

## 使用示例

- **整理汇报**　用 `$personal-tech-proj-manage` 把这份项目笔记整理成八章技术汇报，保留原稿，标出缺少验证依据的结论。
- **核对图文**　用 `$personal-tech-proj-manage` 对照这份时序图和约束，找出信号名称、时钟边沿与正文不一致的地方，只列问题。
- **网站验收**　用 `$personal-tech-proj-manage` 按清单复核中英文页面和每对配图，区分已验证、未通过和未验证的项目。
- **离线归档**　用 `$personal-tech-proj-manage` 将页面、配图和已有参考文件整理到项目复习目录，检查离线链接。

仓库只包含通用规范和技能。使用时按需提供自己的项目资料和访问权限。安装技能不会发布网站、上传项目文件或启动后台同步。
