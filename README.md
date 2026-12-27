# Ventoy · 百合

黑白字符剪影、像素花边和中文启动菜单。支持 13 档分辨率，从 800×600 到 3840×2400。800×600 下自动隐藏人物，给菜单留出更多空间。

**[下载主题安装包（ZIP）](https://github.com/shiftz300/ventoy-theme/raw/refs/heads/main/ventoy-lily.zip)**

![Ventoy 百合主题预览，1920×1080](preview.png)

## 安装

1. 解压安装包，打开已安装 Ventoy 的 U 盘第一分区，也就是存放镜像的分区。
2. 如果已有 `/ventoy/ventoy.json`，请先备份。将解压出的 `ventoy` 文件夹合并到分区根目录，**保留原有的 `ventoy_wimboot.img` 和其他插件文件**。
3. 已有其他插件配置时，保留原配置文件，合入本包的 `theme`，按需合并 `control` 和 `menu_alias`。最终配置路径应为 `/ventoy/ventoy.json`。
4. 将镜像放入 `/ISO` 或其两级以内的子目录，重启并从 U 盘启动。使用其他镜像目录时，请修改 `VTOY_DEFAULT_SEARCH_ROOT`。

## 显示与字体

建议使用 Ventoy 1.0.86 或更新版本，以便[自动匹配分辨率](https://www.ventoy.net/en/plugin_theme.html)。如需手动切换，可在 F5 工具菜单中选择分辨率。预览中的镜像列表和版本号仅为示例。

安装包已包含四档中文像素字体，无需另行安装。字体基于 [GNU Unifont](https://unifoundry.com/unifont/index.html) 修改，按 SIL OFL 1.1 分发。署名与许可见包内 `ventoy/theme/dos-ascii/fonts/license.txt`。
