## 基本格式:
```
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
- 标题行: 必填, 描述主要修改类型和内容
- 主题内容: 描述为什么修改, 做了什么样的修改, 以及开发的思路等等
- 页脚注释: 放 Breaking Changes 或 Closed Issues

### 说明：
#### type commit类型:
- feat：新功能（feature）
- fix：修补bug
- docs：文档（documentation）
- style： 格式（不影响代码运行的变动）
- refactor：重构（即不是新增功能，也不是修改bug的代码变动）
- test：增加测试
- chore：构建过程或辅助工具的变动

#### scope
用于说明 commit 影响的范围，比如数据层、编译期等等，视项目不同而变化，可选的。

#### subject
commit 提交目的的简短描述，不少于10个字符,，必传。

#### body
是对本次 commit 的详细描述，可以分成多行，可选的，一般不传。

#### footer
此处一般有两种情况，可选的，一般不传：
1：与上一版本不兼容的变动，应说明变动的描述、以及变动理由和迁移方法。
2：如果当前 commit 针对某个issue(gitlab上所提出的，我们一般用不到，因为我们的bug都提交在了禅道上)，那么可以在 Footer 部分关闭这个 issue。


## 插件：
idea: git commit template
vscode: git-commit-plugin

## 参考文件
[约定式提交](https://www.conventionalcommits.org/zh-hans/v1.0.0-beta.4/)