## Lambda表达式
1. 绝大多数情况，编译器都可以从上下文环境中推断出lambda表达式的参数类型，所以参数可以省略：<br>
> (param1,param2, ..., paramN) -> {  statment1;  statment2;  //.............  return statmentM;}
2. 当lambda表达式的参数个数只有一个，可以省略小括号：<br>
> param1 -> {  statment1;  statment2;  //.............  return statmentM;}
3. 当lambda表达式只包含一条语句时，可以省略大括号、return和语句结尾的分号：<br>
> param1 -> statment

## 新增java.time包
1.  ### 本地化日期时间 API
> LocalDateTime currentTime = LocalDateTime.now(); //获取当前时间 格式2016-04-15T16:55:48.668 <br>
> LocalDate date1 = currentTime.toLocalDate(); //获取当前时间 格式2016-04-15 <br>
> Month month = currentTime.getMonth();   <br> //获取月
> int day = currentTime.getDayOfMonth();  <br> //获取天
> int seconds = currentTime.getSecond();  <br> //获取秒
> LocalTime date5 = LocalTime.parse("20:15:30"); //解析字符串
> LocalTime date4 = LocalTime.of(20, 43);  //20小时43分钟

2.  ### 使用时区的日期时间 API
> ZonedDateTime date1 = ZonedDateTime.parse("2015-12-03T10:15:30+05:30[Asia/Shanghai]");  <br>
> ZoneId id = ZoneId.of("Europe/Paris");   //???? <br>
> ZoneId currentZone = ZoneId.systemDefault();  //当前时区 <br>
 

## 方法引用