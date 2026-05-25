# DockCat 猫咪资源包合集

一次下载，包含三只猫咪，解压后全部放入 DockCat 的 `CatPacks` 目录即可。

## 包含的资源包

| 资源包 ID（文件夹名） | 显示名称 | 说明 |
|----------------------|----------|------|
| `default-lizz` | **今朝** | 默认橘猫造型（原「栗子」，已改名为今朝） |
| `black-cat-dockcat` | 小黑猫 | 纯黑猫自定义样式 |
| `xiao-si` | 小私 | 灰白双色英短 |

## 安装步骤

1. 安装 [DockCat](https://github.com/Auwuua/DockCat/releases)（macOS 12+），并至少启动过一次
2. 下载本仓库 Release 中的 **`dockcat-cat-packs-all.zip`**
3. 解压 zip，得到 **`CatPacks`** 文件夹
4. 将 `CatPacks` 里的 **三个子文件夹** 全部复制到：

   ```text
   ~/Library/Application Support/DockCat/CatPacks/
   ```

   复制后应类似：

   ```text
   ~/Library/Application Support/DockCat/CatPacks/
   ├── default-lizz/
   ├── black-cat-dockcat/
   └── xiao-si/
   ```

5. 打开 DockCat → **设置 → 宠物设置**
6. 在「资源包 ID」输入你想用的那只，例如 `xiao-si` 或 `black-cat-dockcat` 或 `default-lizz`
7. 点击 **加载所选** → **保存**
8. 若更换了 `app_icons/`，请 **重启 DockCat**

也可在设置里点 **打开文件夹**，把三个文件夹拖进去。

## 切换猫咪

在 **设置 → 宠物设置** 中修改资源包 ID 后，点 **加载所选** 并保存：

- `default-lizz` → 今朝
- `black-cat-dockcat` → 小黑猫
- `xiao-si` → 小私

## 更新资源后仍显示旧图？

- 姿势/散步图：点 **加载所选**
- `manifest.json` 或应用图标：重启 DockCat
