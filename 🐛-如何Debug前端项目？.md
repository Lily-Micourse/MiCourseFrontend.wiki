你还在用`debugger`, `console.log(a_variable)`甚至`alert()`调试你的代码吗？
你还在不停地在代码里修改这样的代码，以尝试找到错误是哪里发生的？
你是不是很想像后端一样，能够在IDE里用各种工具高效地、优雅地调试代码？

跟着这个文章，你就能够在IDE里调试我们的项目了！

# 效果图

![](https://s1.ax1x.com/2018/12/06/F11XVS.png)

# WebStorm操作指南

1. 运行`yarn run dev`，记下在调试模式下，项目运行的地址（在本项目中是http://localhost:3000），然后退出
2. 在 Run -> Edit Configuration中，增加一个`JavaScript Debug`的configuration，在URL里输入上述记住的地址，保存
3. 以后要进行调试的时候，请**首先通过命令行或者其他方式运行`yarn run dev`**，然后点击WebStorm的调试按钮。然后就可以开始调试了！

# 参考

https://blog.jetbrains.com/webstorm/2017/01/debugging-react-apps/
