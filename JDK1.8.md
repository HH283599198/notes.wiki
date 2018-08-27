## Lambda表达式
1. 绝大多数情况，编译器都可以从上下文环境中推断出lambda表达式的参数类型，所以参数可以省略：<br>
> (param1,param2, ..., paramN) -> {  statment1;  statment2;  //.............  return statmentM;}

2. 当lambda表达式的参数个数只有一个，可以省略小括号：<br>
> param1 -> {  statment1;  statment2;  //.............  return statmentM;}

3. 当lambda表达式只包含一条语句时，可以省略大括号、return和语句结尾的分号：<br>
> param1 -> statment