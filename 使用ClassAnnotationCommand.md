ClassAnnotation是为了提高自定义而设计的，与MethodAnnotation不同，ClassAnnotation是以整个类为单位，作为命令的执行单元，相较MethodAnnotation，虽然制作命令的效率有所降低，但在继承MethodAnnotation的部分优点的同时MethodAnnotation所存在的缺点也被消除

## 使用ClassAnnotationCommand

以最简单的发送say为例

        ClassAnnotationCommand.getBuilder(simpleCommandManager)
                .caseCommand("say", new Runnable() {
                    @Sender
                    public CommandSender sender;
                    public String message;

                    @Override
                    public void run() {
                        System.out.println(sender.getSenderName()+":"+message)
                    }
                })
                .register();
        simpleCommandManager.execute(testSender,"say "hello world"");

当命令能够执行时，我们将确保所有属性(Field)都是玩家所输入的值，所以，放心用。
在MethodAnnotation中部分Annotation依然能够在ClassAnnotation中使用，并且新增了一些Annotation

## Annotations
### @Command
不支持
### @Permission
注解于Run方法上，作用与MethodAnnotation相同
### @Sender
注解于属性(Field)上，作用与MethodAnnotation相同
### @ArgumentHandler
注解于属性上，作用与MethodAnnotation相同
### @Suggester
注解于属性上，作用与MethodAnnotation相同
### @Required
注解于属性上，作用与MethodAnnotation相同
### @Tip
注解于属性上，作用与MethodAnnotation相同
### @Generator
注解于属性上，作用与MethodAnnotation相同
## 新增的Annotations
### @Ignore
注解于属性上，在类中，所有属性都默认为玩家必须输入的参数，将此注解标记于属性上，即可让系统忽略这个属性
### @Provide
注解于方法上。用于替代Generator，有时，我们不一定有权利将Generator添加在某个类上，这时我们就可以使用Provide替代

    ClassAnnotationCommand.getBuilder(simpleCommandManager)
            .caseCommand("say", new Runnable() {
                public Location location;

                @Override
                public void run() {
                    System.out.println(location);
                }
                @Provide
                public void provideLocation(@Tip("x") int x,@Tip("y") int y,@Tip("z") int z){
                    return new Location(x,y,z);
                }
            })
            .register();
　

    class Location{
        int x;
        int y;
        int z;
        public Location(int x,int y,int z){
            //set value
        }
    }

另外，如你所见，和Generator一样，一些Annotation也能注解于Provide的方法上。

### @Suggest
注解一个方法，这个方法将替代系统，完全控制当玩家请求Suggest时的动作，系统将会自动把以匹配且符合的值设置到属性，并将其他属性设置为空  
方法必须返回List<String> 且形参必须是(CommandSender,String[])  
CommandSender将会是请求的发送者，数组则是玩家已输入的值，包待输入的部分