---
title: 随机数Random
tags:
  - 笔记
  - 未命名
author: BigSea
email: 2834637197@qq.com
封面: ""
createDate: 2026-12-14 14:32:47
updateDate: 2026-12-14 14:32:47
week: 第51周｜星期一
icon: notebook-pen
iconColor: orange
coordinates: 32.05838, 118.79647
IP: 2408:843e:410:375:a5a0:557c:d57b:b58c
IP归属地: 中国
IP归属城市: 南京市
Country: China
City: NanJing
Weather: 🌧️
uvIndex(1-15): 2
Temperature(℃): 3
CurrentWeatherTime: 12:00 AM
GetWeatherTime: 2026-12-14 14:32:50
Feels Like(℃): -1
Pressure(hPa): 1033
Humidity(%): 71
WindSpeed: 3
WindSpeedDesc: 微风
TempRange(℃): 1-4
SunHour: 0.0h
Sunrise: 06:57 AM
Sunset: 05:02 PM
---
伪随机-根据seed创造随机数
```java
Random random = new Random(1);
Random random1 = new Random(1);

System.out.println(random.nextInt());//-1155869325
System.out.println(random1.nextInt());//-1155869325
```

```java title="默认seed"
private static final AtomicLong seedUniquifier  = new AtomicLong(8682522807148012L);

public Random() {  
    this(seedUniquifier() ^ System.nanoTime());  
}

//利用不断乘181783497276652981L，利用溢出
private static long seedUniquifier() {  
    // L'Ecuyer, "Tables of Linear Congruential Generators of  
    // Different Sizes and Good Lattice Structure", 1999    for (;;) {  
        long current = seedUniquifier.get();  
        long next = current * 181783497276652981L;  
        if (seedUniquifier.compareAndSet(current, next))  
            return next;  
    }  
}
```

**趣闻
这个常量的来源指向了一篇 1999 年的学术论文，作者是 L'Ecuyer，主题是线性同余生成器（LCG）。论文中推荐了一个用于 `m=2^64` 的最佳乘数：**`1181783497276652981L`**。`181783497276652981` 恰好是 `1181783497276652981` 去掉最高位的 `1` 之后的结果
该修复于 **2018 年 5 月 2 日**由 Martin Buchholz 提交并审核通过。因此，这个笔误从 Java 7 时代引入，直到 **Java 11** 前后才在 OpenJDK 的源码中被更正。[jdk/jdk: deefa2120bc4](https://hg.openjdk.org/jdk/jdk/rev/deefa2120bc4?revcount=15#1)
