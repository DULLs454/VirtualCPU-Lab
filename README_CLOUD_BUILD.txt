手机云端编译说明（GitHub Actions）

1. 在 GitHub 网站登录/注册账号，新建一个 Public 或 Private repository，建议命名 VirtualCPU-Lab。
2. 在仓库页面选择 Add file -> Upload files。
3. 先在手机文件管理器中解压本工程 ZIP，再把解压后文件夹内的所有文件和文件夹上传到仓库根目录。必须包含 .github/workflows/build-apk.yml（手机文件管理器可能默认隐藏 .github；若看不到，请开启“显示隐藏文件”）。
4. 提交上传（Commit changes）。进入仓库的 Actions 页面，选择 “Build Virtual CPU Lab APK”。
5. 点击 Run workflow（如果 push 自动触发了构建，也可直接打开最新运行记录）。等待任务变成绿色成功。
6. 打开该次运行记录，在页面底部 Artifacts 区域下载 VirtualCPU-Lab-debug-apk。下载后解压，里面的 app-debug.apk 就是安装包。

说明：这是 Android debug APK，Gradle 会用调试签名自动签名，适合个人测试安装；不是 Google Play 发布版。首次构建需要云端下载 Gradle 和 Android SDK，可能需要几分钟。

如果上传时看不到 .github 文件夹，说明手机文件管理器隐藏了点号开头的目录；请开启显示隐藏文件后再上传。不要把源码 ZIP 直接当成仓库文件上传，必须先解压并上传内部项目文件。
