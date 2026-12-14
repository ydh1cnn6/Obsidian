---
title: java题
tags:
  - 笔记
  - 未命名
author: BigSea
email: 2834637197@qq.com
封面: ""
createDate: 2026-12-10 14:10:14
updateDate: 2026-12-10 14:10:14
week: 第50周｜星期四
icon: notebook-pen
iconColor: orange
coordinates: 32.05838, 118.79647
IP: 2409:8924:c14:2d76:b127:296c:52be:c025
IP归属地: 中国
IP归属城市: 南京市
Country: China
City: NanJing
Weather: 🌡️
uvIndex(1-15): 3
Temperature(℃): 7
CurrentWeatherTime: 12:00 AM
GetWeatherTime: 2026-12-10 14:10:17
Feels Like(℃): 5
Pressure(hPa): 1028
Humidity(%): 54
WindSpeed: 2
WindSpeedDesc: 轻风
TempRange(℃): 2-8
SunHour: 11.0h
Sunrise: 06:54 AM
Sunset: 05:01 PM
---
**Java 中的异常体系**
Throwable
├── Error                    ← 系统级，不该 catch（OOM、StackOverflowError）
└── Exception
    ├── RuntimeException     ← 非受检，本文主角
    │   ├── NullPointerException
    │   ├── IllegalArgumentException
    │   │   └── NumberFormatException
    │   ├── IllegalStateException
    │   ├── IndexOutOfBoundsException
    │   │   └── ArrayIndexOutOfBoundsException / StringIndexOutOfBoundsException
    │   ├── ClassCastException
    │   ├── ArithmeticException
    │   ├── UnsupportedOperationException
    │   ├── ConcurrentModificationException
    │   └── ...
    └── 其他受检异常（IOException、SQLException…）← 必须处理

	