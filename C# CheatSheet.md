# C# CheatSheet

## 字段和变量

字段可以存储多个值，而变量同一时刻只能存储一个值。

```cs
public struct Person{
  public string? name;
}

var p1 = new Person();
var p2 = new Person();
p1.name = "张三";
p1.name = "李四"; 
```

## 交换两个变量值swap

```cs
int a = 10;
int b = 20;
Console.WriteLine($"a={a}, b={b}");  // 10 20

(a, b) = (b, a);

Console.WriteLine($"a={a}, b={b}");  // 20 10
```

## 方法和函数

在C# 中，所有可执行代码必须定义在类或结构体内部，严格来说**C#只有方法没有函数**。

- 非静态方法必须通过类的实例来调用(如`obj.Method()`)
- 静态方法通过类名调用(如`ClassName.StaticMethod()`，`Math.Sqrt()`)