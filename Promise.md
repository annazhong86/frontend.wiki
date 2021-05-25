# 使用Promise
Promise是一个函数返回的对象， 代表了一个异步操作的最终完成或者失败， 可以在它上面绑定回调函数， 这样我们就不需要在一开始把回调函数作为参数传入这个函数了。
#### 旧案列
```
//成功的回调函数
function successCallback(result){
    console.log("音频文件创建成功：" + result)
}
//失败的回调函数
function failureCallback(error){
    console.log("音频文件创建失败：" + error)
}
createAudioFileAsync(audioSettings, successCallback, failureCallback)

```
#### Promise形式
```
const promise = createAudioFileAsync(audioSettings);
promise.then(successCallback, failureCallback);
```
# 约定
* 在本轮事件循环运行完成之前， 回调函数是不会被调用的。
* 即使异步操作已经完成（成功或失败），在这之后通过then()添加的回调函数也会被调用。
* 通过多次调用then()可以添加多个回调函数， 它们会按照插入顺序进行执行。

# 链式调用 chaining
连续执行两个或者多个异步操作是一个常见的需求， 在上一个操作执行成功之后， 开始下一个的操作， 并带着上一步操作所返回的结果。
```
const promise = doSomething();
const promise2 = promise.then(successCallback, failureCallback)
```
每一个Promise都代表了链中另一个异步过程的完成。
## 回调地狱
```
doSomething(function(result){
    doSomethingElse(result, function(newResult){
        doThirdThing(newResult, function(finalResult){
            console.log('Got the final result: ' + finalResult);
        }, failureCallback)
    }, failureCallback)
}, failureCallback)
```


# Reference links
* https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Using_promises
* https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Promise
* https://www.bilibili.com/video/BV1MJ41197Eu/?spm_id_from=autoNext
