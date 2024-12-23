# 前言
JSLib是我们根据以往的开发工作，总结出来的一组JavaScript工具集。本意是规范内部开发接口，后来觉得这个项目可以单独出来尝试进行共享或开源的工作。所以我们重新整理了JSLib，并且先把相应的调用方式、接口、示例共享出来，供大家参考。

JSLib的基本使用方式类似JQuery，可以理解为基础是一个简版的JQuery。

在调用JSLib时，默认使用$js进行调用，所以我们内部也把JSLib称为$js。

# 调用示例
```
<script src="jslib.js"></script>
<script>
    let js=$js('a');
</script>
```