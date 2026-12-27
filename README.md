# anxin

接口自动化测试项目仓库，用于团队协作编写、维护和执行接口自动化测试用例。

## 项目目标

- 覆盖核心业务接口的自动化测试，保障接口回归效率
- 统一测试用例的编写规范与目录结构
- 支持在本地和 CI 中一键执行并生成测试报告

## 目录结构（规划）

> 技术栈确定后落地，下面的结构仅作参考。

```text
anxin/
├── README.md           # 项目说明
├── CONTRIBUTING.md     # 协作规范
├── .gitignore
├── config/             # 环境配置（dev / test / prod）
├── common/             # 公共封装：请求、断言、日志、数据读取
├── data/               # 测试数据
├── testcases/          # 测试用例
└── reports/            # 测试报告（不入库）
```

## 快速开始

待补充：技术栈与运行方式确定后更新。

## 参与协作

- 仓库管理员在 **Settings → Collaborators** 中邀请的成员，接受邀请后可直接克隆并推送
- 未加入仓库的贡献者可以 Fork 本仓库，修改后提交 Pull Request
- 详细的分支、提交与合并规范见 [CONTRIBUTING.md](CONTRIBUTING.md)
