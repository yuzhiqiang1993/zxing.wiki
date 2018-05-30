# 更新日志：
***
2018-05-30
发布2.1.8版本


1. 新增条形码扫描配置项
2. 新增全屏扫描配置项
3. 新增颜色配置项
4. 更新过时的方法，更新gradle版本


***
2018-04-04
发布2.1.6版本

修复没有把logoBitmap在用完后置为null，导致生成带有logo的二维码后，再生成不带logo的二维码会出现logo得bug [fied #16](https://github.com/yuzhiqiang1993/zxing/issues/16)

***
2018-03-23

发布2.1.5版本

修复报 透明颜色值导致的崩溃问题（A TaskDescription's primary color should be opaque） [fixed #14](https://github.com/yuzhiqiang1993/zxing/issues/14)

***
2018-03-07

发布2.1.4版本
1. 扫描界面增加返回按钮
2. 优化ui，统一主题风格
3. 更新apk





***
2018-03-06

发布2.1.1版本
1. 修复android5.0版本已下vector存在的兼容性问题  [fixed #13](https://github.com/yuzhiqiang1993/zxing/issues/13)
2. 修复部分资源文件警告的bug



***
2017-02-10

发布2.1.0版本

1. 修复作为module依赖时资源文件报错的bug   [fixed#12](https://github.com/yuzhiqiang1993/zxing/issues/12)
2. 修复ZxingConfig找不到的bug
3. 更新sdk版本至27.0.2


***

2017-10-20
* 1.重构ui，增加闪光灯和相册
* 2.重构代码，优化扫描逻辑
* 3.完善demo，增加开关闪光灯，解析图片，生成二维码示例

