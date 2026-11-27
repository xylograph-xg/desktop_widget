# 原生任务面板

在 macOS 上双击[启动任务面板.command](desktop_widget/启动任务面板.command)打开菜单栏面板。启动器默认使用相邻的 [paper 工作区](https://github.com/xylograph-xg/paper/blob/main/README.md)，也可用 `PAPER_WORKSPACE_ROOT` 指定宿主。首次构建需要 Swift 编译器，面板读取宿主的 Python 环境、配置和任务登记。

只读 JSON 快照可从 paper 根目录运行：

```sh
PYTHONPATH=infrastructure/bootstrap:. infrastructure/environments/web/bin/python -m desktop_widget.snapshot
```

输出包含 rows、ended、commands、warnings 和 pageGrid。空项目会返回空任务列表。面板控制按钮通过宿主工作流执行启动和暂停，打开面板只刷新状态。构建产物沿用 [paper 面板构建目录](https://github.com/xylograph-xg/paper/tree/main/workbench/desktop_widget/build)。

[源码与接口](desktop_widget/README.md) · [paper 启动入口](https://github.com/xylograph-xg/paper/blob/main/workbench/commands/%E5%90%AF%E5%8A%A8%E4%BB%BB%E5%8A%A1%E9%9D%A2%E6%9D%BF.command)
