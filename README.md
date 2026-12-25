# 家庭菜单

家庭自用的离线安卓 App：上传菜品照片、编辑食材和做法、选菜生成今日菜单与购物清单，数据全部存在手机本地，不联网、不申请权限。

## 功能
- 预置 6 道家常菜，可新增/编辑/删除菜品，相册选图
- 分类筛选（荤菜/素菜/汤/主食/凉菜）+ 搜索
- 勾选生成今日菜单，相同食材自动合并购物清单，一键复制
- 历史菜单保存，导出/导入备份（JSON）方便家人同步

## 构建
Android 工程，minSdk 24 / targetSdk 34，包名 `com.qinziheng.familymenu`。
用 Android Studio 打开或 `gradle assembleDebug` 构建。图标 PNG 未纳入仓库（见 app/src/main/res/mipmap-*/ic_launcher.png 本地文件）。
