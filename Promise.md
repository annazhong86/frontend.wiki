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
## Promise链
```
    doSomething().then(function(result){
      return doSomethingElse(result);
    })
    .then(function(newResult){
      return doThirdThing(newResult);
    })
    .then(function(finalResult){
      console.log('Got the final result:' + finalResult)
    })
    .catch(failureCallback);
    // catch(failureCallback)是then(null, failureCallback)的缩略形式。
```
## 错误传递
一遇到异常抛出，浏览器就会顺着Promise链寻找下一个onRejected失败回调函数或者由.catch指定的回调函数， 和以下同步代码的工作原理（执行过程）非常相似。
```
try{
  let result = syncDoSomething();
  let newResult = syncDoSomethingEle(result);
  let finalResult = syncDoThirdThing(newResult);
  console.log(`Got the final result: ${finalResult}`)
} catch(error){
  failureCallback(error);
}
```
## 箭头函数表示then回调函数
```
  doSomething()
  .then(result => doSomethingElse(result))
  .then(newResult => doThirdThing(newResult))
  .then(finalResult => {
    consolr.log(`Got the final result: ${finalResult}`)
  })
  .catch(failureCallback);
```
**注意：** 一定要有返回值， 否则callback将无法获取上一个Promise的结果。 

## Catch的后续链式操作
```
new Promise((resolve, reject) => {
  console.log('初始化');
  resolve();
})
.then(() => {
  throw new Error('有哪里不对')?
  console.log('执行[这个]');
})
.catch(() => {
  console.log('执行[那个]');
})
.then(() => {
  console.log('执行[这个], 无论前面发生了什么');
});
// 输出结果
初始化
执行“那个”
执行“这个”， 无论前面发生了什么
```
# async/await语法糖
```
async function foo(){
  try{
    const result = await doSomething();
    const newResult = await doSomethingElse(result);
    const finalResult = await doThirdThing(newResult);
    console.log(`Got the final result: ${finalResult}`);
  } catch(error) {
    failureCallback(error);
  }
}
```
# Promise拒绝事件
* Promise被拒绝 -> 在reject函数处理该rejection -> rejectionhandled事件 -> 被派发到全局作用域(例如window)
* Promise被拒绝 -> 没有提供rejct函数来处理该rejection -> unhandledrejection事件 -> 被派发到全局作用域(例如Worker)
## PromiseRejectionEvent事件的两个属性
* promises属性，指向被驳回的Promise，只读。
* reason属性，用来说明Promise被驳回的原因，只读。一个值或Object，传递给Promise.reject()。



# Reference links
* https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Using_promises
* https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Promise
* https://www.bilibili.com/video/BV1MJ41197Eu/?spm_id_from=autoNext
