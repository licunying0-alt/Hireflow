# HireFlow V1.0

静态招聘协同原型，无依赖、无构建步骤。示例数据为虚构数据。

## GitHub Pages 部署
1. 创建 GitHub 仓库（公开仓库即可使用免费 Pages）。
2. 解压 ZIP，将 index.html、style.css、app.js、README.md 和 .nojekyll 上传至仓库根目录。
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
4. 等待部署，打开 Pages 显示的 URL。建议使用 HTTPS。

本地可使用 `python -m http.server 8000`，访问 http://localhost:8000。

## 功能
候选人泳道、搜索筛选、岗位新增、候选人新增、节点编辑、流程推进、通过/不通过/待定、并行任务核验、阻塞与超时、暂缓/恢复/终止/回退、模板增删排序、操作日志、角色演示、JSON备份导入导出、同源标签页同步、移动端布局。

## 边界
本地存储不是企业数据库。角色切换不是认证或安全授权；不同用户或设备不共享数据。无北森接口、真实通知或自动测评；超时在打开页面时计算。模板采用实例快照，不是完整版本管理系统。不要录入真实敏感招聘数据。浏览器清除数据前请导出备份。同一浏览器多标签同时写入可能覆盖。真实多人协作需要服务端认证、数据库、访问控制、审计及并发控制。
