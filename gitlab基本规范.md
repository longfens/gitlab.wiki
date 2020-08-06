## 权限说明
### 访问权限（visibility level）
1. Private - 私有，只有属于该项目成员才有原先查看
2. Internal - 内部，用个Gitlab账号的人都可以clone
3. Public - 公开，任何人可以clone
### 行为权限
在满足行为权限之前，必须具备访问权限（如果没有访问权限，那就无所谓行为权限了），行为权限是指对该项目进行某些操作，比如提交、创建问题、创建新分支、删除分支、创建标签、删除标签等.
### 角色
1. Guest - 访客
2. Reporter - 报告者; 可以理解为测试员、产品经理等，一般负责提交issue
3. Developer - 开发者; 负责开发
4. Maintainer - 主人; 一般是组长，负责对Master分支进行维护
5. Owner - 拥有者; 一般是项目经理


## 仓库基本使用规范：
### 四类不要添加到代码仓库:
1. 第三方包文件: 例如 php程序的vendor，go程序的pkg和bin，js的node_modules，如需要构建代码可以使用Jenkins等工具构建
2. 项目公共环境: 例如laravel框架的.env文件，避免敏感信息泄露或者多个环境之间的环境冲突
3. 缓存和日志文件: 如laravel的storage下面的文件
4. 打包后的执行文件: 例如webpack打包后的dist目录


## 分支规范公共约定：
> 约定使用gitlab flow或gitlab flow的变体。 不考虑使用github flow或git flow(具体原因可以自行百度)

### 基本原则：
1. "上游优先"（upsteam first）: 即只存在一个主分支master，它是所有其他分支的"上游"。只有上游分支采纳的代码变化，才能应用到其他分支。
2. 简化开发流程，不特别维护`release`分支， 发布分支等
3. 所有分支都是受保护分支，每个开发人员修改或者新增代码都必须从`master`上`checkout`

### 带环境的分支:
1. **`master`分支: 开发分支** 
  - 所有其他分支的上游或者祖先分支
  - 每次开发新功能，都从此分支迁出自己的开发分支。例如张三要开发一个新功能，则可以执行如下命令 `git pull origin master && git checkout -b zhangsan`
  - 当张三的功能开发完成，如果需要合并到`master`，则创建`merge request`项目负责人进行代码审查及合并
  - 所有的`bug`修改，必须在此分支上进行。修改完合并到`master`之后,再进行`cherry-pick`到`test`分支，然后再到下游`prod`
  - 代码的变化必须是某一层稳定之后，才能进行到下游
2. **`test`分支：测试分支**
  - 当`master`上个人开发分支稳定并且合并，可以合并到`test`分支，提供一个稳定的版本给测试人员测试
  - 此分支的合并必须由测试人员或项目负责人来进行
  - 此分支可以根据需求进行自动化测试环节，通过构建jenkins 流水线实现，自动化测试。当出现错误，可以直接拒绝当前版本测试。
3. **`prod`分支: 生产分支**
  - 当`test`版本稳定，各方面人员验收完成，项目达到上限标准。可以将`test`分支合并到`prod`分支。
  - `prod`分支必须是可以直接部署至线上的分支
  - `prod`分支每次合并必须打上对应的`tag`,具体可以参考如下文档

![带环境的分支](http://219.140.177.146:52133/common-fundation/dev-rules/-/raw/master/assets/fanliang/gitlab/flow-with-env.png)

### 带发布的分支:
1. **`master`分支: 开发分支**
  - 基本同上
2. **发布分支**:
  - 每一个稳定版本，都要从master分支拉出一个分支，比如2-3-stable、2-4-stable等等。
  - 只有修补bug，才允许将代码合并到这些分支，并且此时要更新小版本号。

![带发布的分支](http://219.140.177.146:52133/common-fundation/dev-rules/-/raw/master/assets/fanliang/gitlab/flow-with-publish.png)

### Q&A:
1. 如果遇到线上`prod`发生`bug`怎么处理: 
  - 严格遵循流程，从`master`上`checkout`分支后，不断往下游合并
  > 版本不一致情况
  - 是否可以尝试从`prod`上`checkout`分支后，再分别合入`master`和`prod`
  > 分支线过于混乱，容易造成随意提交

2. 配置管理怎么处理(.env)

3. 流水线，测试与单人项目之间如何配合

4. docker测试环境与正式环境的差异问题

