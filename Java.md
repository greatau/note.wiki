Welcome to the note wiki!
1. String,String.valueOf,toString

(1)String  
只能是强转原本就是字符串的东西，如果原本不是字符串的话，那么就会报错。

Boolean boolean1 = true;         
String str3 = (String)boolean1;//这行代码会报错，编译不过  
String str4 = boolean1.toString();//正常  
String str5 = String.valueOf(boolean1);//正常  

(2)toString

返回此对象本身（它已经是一个字符串了！！！）。一般的对象或者参数都是有toString()的方法的，只是要注意在一个参数定义为int类型是就没有这个方法了。还有就是当参数为空的时候.toString()方法就会报出空指针异常。比如：

Object obj = getObject();  
Syystem.out.println(obj.toString());  

 就如这上面的代码表示的一样，如果obj不为空，那么就能正常编译，那么如果obj取出来为空的话，那么就会报出空指针异常的。  

(3)String.valueOf

这个方法是静态的，直接通过String调用.

public static String valueOf(Object obj){  
     return (obj==null) ? "null" : obj.toString()  
};  

 在内部就是做了为空的判断的，所以就不会报出空指针异常。

2.