在Git Bash命令行中输入一下命令：

$ git config --global core.quotepath false #显示status编码

$ git config --global gui.encoding utf-8 #图形界面编码

$ git config --global i18n.commit.encoding utf-8 #提交信息编码

$ git config --global i18n.logoutputencoding utf-8 #输出log编码

$ export LESSCHARSET=utf-8 #这条命令是因为git log默认使用less分页，所以需要bash对less命令进行utf-8编码