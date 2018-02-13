**# Welcome to the dataStativ wiki!**

## 2018-02-12 echarts使用
    echarts使用过程报错如下，百度无法找到原因：
jquery.min.js:2 jQuery.Deferred exception: t.count is not a function TypeError: t.count is not a function
    at yI.xI.initData (http://localhost/modules/echarts.min.js:1:326212)
    at Bs (http://localhost/modules/echarts.min.js:1:87561)
    at i.getInitialData (http://localhost/modules/echarts.min.js:1:351311)
    at init (http://localhost/modules/echarts.min.js:1:303518)
    at i.<anonymous> (http://localhost/modules/echarts.min.js:1:292494)
    at Array.forEach (<anonymous>)
    at d (http://localhost/modules/echarts.min.js:1:1663)
    at i.<anonymous> (http://localhost/modules/echarts.min.js:1:292185)
    at Function.t.topologicalTravel (http://localhost/modules/echarts.min.js:1:288299)
    at i.mergeOption (http://localhost/modules/echarts.min.js:1:291955) undefined
w.Deferred.exceptionHook @ jquery.min.js:2
c @ jquery.min.js:2
setTimeout (async)
(anonymous) @ jquery.min.js:2
u @ jquery.min.js:2
fireWith @ jquery.min.js:2
fire @ jquery.min.js:2
u @ jquery.min.js:2
fireWith @ jquery.min.js:2
ready @ jquery.min.js:2
_ @ jquery.min.js:2
jquery.min.js:2 Uncaught TypeError: t.count is not a function
    at yI.xI.initData (echarts.min.js:1)
    at Bs (echarts.min.js:1)
    at i.getInitialData (echarts.min.js:1)
    at init (echarts.min.js:1)
    at i.<anonymous> (echarts.min.js:1)
    at Array.forEach (<anonymous>)
    at d (echarts.min.js:1)
    at i.<anonymous> (echarts.min.js:1)
    at Function.t.topologicalTravel (echarts.min.js:1)
    at i.mergeOption (echarts.min.js:1)
xI.initData @ echarts.min.js:1
Bs @ echarts.min.js:1
getInitialData @ echarts.min.js:1
init @ echarts.min.js:1
(anonymous) @ echarts.min.js:1
d @ echarts.min.js:1
(anonymous) @ echarts.min.js:1
t.topologicalTravel @ echarts.min.js:1
mergeOption @ echarts.min.js:1
wa @ echarts.min.js:1
resetOption @ echarts.min.js:1
setOption @ echarts.min.js:1
jM.setOption @ echarts.min.js:1
newChart @ main.js?v=1114:46
chartInit @ main.js?v=1114:30
(anonymous) @ main.js?v=1114:17
l @ jquery.min.js:2
c @ jquery.min.js:2
setTimeout (async)
w.readyException @ jquery.min.js:2
(anonymous) @ jquery.min.js:2
l @ jquery.min.js:2
c @ jquery.min.js:2
setTimeout (async)
(anonymous) @ jquery.min.js:2
u @ jquery.min.js:2
fireWith @ jquery.min.js:2
fire @ jquery.min.js:2
u @ jquery.min.js:2
fireWith @ jquery.min.js:2
c @ jquery.min.js:2
setTimeout (async)
(anonymous) @ jquery.min.js:2
u @ jquery.min.js:2
fireWith @ jquery.min.js:2
fire @ jquery.min.js:2
u @ jquery.min.js:2
fireWith @ jquery.min.js:2
ready @ jquery.min.js:2
_ @ jquery.min.js:2

    最终逐步排查，问题如下：
    $.get(url).done(function (data0) {
       // console.log(data0);
        optionArr[divName].dataset.source = data0;
    });
    myChart[divName].setOption(optionArr[divName]);
    由于，data0为异步获取，在setoption执行时，设置option 还未完成，无法获取到合适数据，导致报错，将setoption移入$.get中，问题解决。