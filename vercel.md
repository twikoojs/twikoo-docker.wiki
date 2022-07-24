### Vercel 一键部署无法选择 git scope 且无法输入 repository name 临时解决方案

1. fork twikoo 仓库
1. 在 https://vercel.com/dashboard 中点击 new project
1. 在左侧选择刚刚 fork 的 twikoo 仓库，点击 import
1. 点击 ROOT DIRECTORY 右侧的 edit，依次选择 src、vercel-min
1. 点击 Environment Variables，把数据库地址（`MONGODB_URI`）配进去
1. 点击 deploy

如果看不懂以上步骤，建议等几天 vercel 修好 bug 了再部署。