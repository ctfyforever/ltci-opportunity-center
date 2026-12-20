# 长护险商机及项目抓手（共享版）

公开页面：https://ctfyforever.github.io/ltci-opportunity-center/

数据文件：`data.json`（商机 opportunities / 事件 events / 待办 action_items / 关键数字 key_figures），页面打开时实时读取。

## 谁能改
只有仓库协作者（Collaborators）能修改。公开访客只能查看，未登录时页面只读。

## 页内登录编辑（推荐）
1. 生成令牌：GitHub Settings → Developer settings → Fine-grained tokens → Generate new token；Repository access 只选本仓库 `ctfyforever/ltci-opportunity-center`；Permissions 里 Contents 选 Read and write，其余不给；Expiration 设过期时间（如 30–90 天）。
2. 打开公开页面，滚到页尾「登录编辑」，粘贴令牌点登录，页面会显示你的 GitHub 用户名。
3. 在编辑区改商机（阶段/状态/下一步/卡点）、改待办（状态/内容）、新增待办、新增事件，或用高级 JSON 编辑兜底；点保存即同步提交回仓库 `data.json`。
4. 保存成功后 GitHub Pages 约 1 分钟生效，刷新页面看新版。若提示保存冲突（别人刚改过），刷新拿到最新数据后重试。
5. 用完点「退出登录」清除令牌。

## 安全约定
- 令牌只保存在你当前浏览器会话（sessionStorage），关掉标签页即清除；绝不写进代码/仓库，也不要发给任何人。泄露了立刻去 GitHub 撤销该令牌。
- 不要录入手机号、单号、设备序列号、云资源 ID、任何密码或令牌；深圳长护险系统标编号已脱敏，不要写回。
- 每次保存都有提交记录，可在 Commits 里查看与回滚；改错了找仓库所有者回滚，不要删仓库。

## 兜底：GitHub 网页改文件
登录 GitHub 打开 `data.json`，点铅笔图标编辑后 Commit changes，Pages 约 1 分钟生效。`index.html` 是页面程序，非必要不要改。
