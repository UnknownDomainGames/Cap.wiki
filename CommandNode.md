CommandNode是MethodAnnotation和ClassAnnotation使用的数据结构，用以增强Argument，使创建命令更为简便

## Node是如何工作的
### 简单的Command例子
    
    @Command("teleport")
    public void teleport(@Sender Entity entity,String world,int x,int y,int z)

![1](https://raw.githubusercontent.com/UnknownDomainGame/Cap/master/docs/CommandNode.1.png)

在MethodAnnotation中，每有一个形参就会添加一个对应的CommandNode，SenderNode和ArgumentNode为CommandNode的子类，负责处理相应的参数

在转换方法为CommandNode时，会首先从ArgumentManager中找对应的Argument，若未找到，则在Provide中寻找，若再未找到将会抛出一个异常

### 当用户使用命令时
假设用户输入了命令和Args

    /teleport hell 10 100 -100

CommandNode就会一个个检查用户的数据正确与否
以上面的命令为例
![1](https://raw.githubusercontent.com/UnknownDomainGame/Cap/master/docs/CommandNode.1.gif)

### 当添加一个Provider时
    
    public void LocationProvider{
        @Provide
        public Location stringLocation(String world,int x,int y,int z){
            return new Location(world,x,y,z);
        }
        @Provide
        public Location senderLocation(@Sender Entity entity,int x,int y,int z){
            return stringLocation(entity.getWorld(),x,y,z);
        }
    }

这个Provider将会在内存中被这样创建
![1](https://raw.githubusercontent.com/UnknownDomainGame/Cap/master/docs/CommandNode.2.png)

由于有两个方法返回同样的类型，故我们认为他们是等价的
### 使用Provider
    
    public void teleport(@Sender Entity entity,Location location){
        entity.teleport(location);
    }

面对返回同样一个值，系统会这样构建CommandNode

![1](https://raw.githubusercontent.com/UnknownDomainGame/Cap/master/docs/CommandNode.4.png)
