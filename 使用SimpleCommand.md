SimpleCommand模块由SimpleCommand及一些接口组成  

实例化SimpleCommand后再设置其实现了接口的类，方便自定义

## 接口
### CommandExecutor
负责执行命令
### CommandSuggester
返回补全参数
### CommandArgumentChecker
确认玩家输入的参数是正确的
### CommandTips
为玩家返回参数提示
### CommandUncaughtExceptionHandler
当执行命令发生异常时，如果有设置这个handler，那么会首先调用这个handler