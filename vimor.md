# Vim的自动部署脚本

## 安装与配置

`sudo bash config`

如果不需要重新编译YouCompleteMe, 执行脚本的时候输入参数 -v

![我的vim](https://github.com/suAdminWen/ubuntu_auto_config/blob/master/auto_config_vim/vim.png)

## 自定义的快捷键

快捷主键： `;`

- `;` + `s`：`:w<Enter>`，保存
- `;` + `q`：`:q<Enter>`，退出
- `;` + `1`：`:q!<Enter>`，不保存退出
- `;` + `h`: `<Ctr>ww`，窗口切换
- `;` + `m`：`:noml`，取消高亮
- `;` + `y`：``，复制到系统剪切板
- `;` + `p`：``，从系统剪切板粘贴到当前光标之后
- `;` + `s`：`:Gblame`，查看当前文件的git log，需要插件支持
- `;` + `f`: 打开目录树
- `;` + `g`：跳转到函数定义的处
