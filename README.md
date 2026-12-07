# Alan Yang | Portfolio & CV

## GitHub Pages 部署（Windows）
1. 安装 GitHub Desktop：https://desktop.github.com/ ，登录自己的 GitHub。
2. 在 GitHub Desktop 选 File > New repository，名称填写 `<你的GitHub用户名>.github.io`，Local path 选择一个空目录的上级目录，创建仓库。
3. 将本包解压后，把 index.html、portfolio.pdf、pages 文件夹、.nojekyll、README.md 复制进新建的仓库目录（不是外层文件夹）。
4. 在 GitHub Desktop 确认文件变更，填写 Summary `Publish portfolio`，Commit to main，点击 Publish repository，取消 Keep this code private，再发布。
5. GitHub 网站打开仓库 Settings > Pages > Build and deployment > Source: Deploy from a branch > main / (root) > Save。
6. 页面上线后用 GitHub 显示的 Visit site 地址测试。手机和电脑均用无痕浏览器，并分别在内地和香港网络测试。
7. 更新作品集时替换 portfolio.pdf、pages 内的预览图并更新 index.html 中的页数/导航（如有变化），提交并 Push。网址不变。

原PDF 40.1 MiB，超过 GitHub 网页上传 25 MiB 限制；请使用 Desktop 或 Git CLI。不要启用 Git LFS。
公开仓库与网页中的 CV、联系方式和作品可能被任何访客获取。noindex 仅是请求搜索引擎不收录，并非访问控制。
