CommandNode是MethodAnnotation和ClassAnnotation使用的数据结构，用以增强Argument，使创建命令更为简便

## Node是如何工作的
###简单的Command例子
    
    public void teleport(String world,int x,int y,int z)

![1](https://raw.githubusercontent.com/UnknownDomainGame/Cap/master/docs/CommandNode-1.png)

在转换方法为CommandNode时，会首先从ArgumentManager中找对应的Argument，若未找到，则在Provide中寻找，若再未找到将会抛出一个异常

###当添加一个Provider时

