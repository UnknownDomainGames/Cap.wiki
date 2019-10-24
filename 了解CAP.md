## CommandManager

CommandManager是负责Command的注册与使用的类

我们提供了简单的实现类 SimpleCommandManager

### execute
你可能发现CommandManager中有两个execute方法，其中

    execute(CommandSender sender,String rawCommand)

负责将rawCommand转为String[]，你可以参考SimpleCommandManager的[默认规则](https://github.com/UnknownDomainGame/Cap/wiki/%E6%8C%87%E4%BB%A4%E8%AE%BE%E8%AE%A1%E6%96%87%E6%A1%A3)也可以自定义

### UncaughtExceptionHandler
在执行命令的过程中可能会抛出异常，假如Command未设置Handler那么这个异常将由CommandManager处理，默认Handler只是打印异常

## Command

设置命令的基本属性与执行命令的类

如何获得Command实例？
你可以选择：  
-SimpleCommand  
-MethodAnnotationCommand  
-ClassAnnotationCommand  
-自己实现

## CommandSender

命令的发送者，是执行命令必须的类。