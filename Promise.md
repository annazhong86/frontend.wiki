# 使用Promise
Promise是一个函数返回的对象， 代表了一个异步操作的最终完成或者失败， 可以在它上面绑定回调函数， 这样我们就不需要在一开始把回调函数作为参数传入这个函数了。
Promise对象代表一个在这个promise被创建出来时不一定已知的值。
Promise对象把异步操作最终的成功返回值或者失败原因和相应的处理程序关联起来。
异步方法并不会立即返回最终的值， 而是返回一个promise， 以便在未来某个时候把值交给使用者。
promise代表的是已经正在发生的进程。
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
因为Promise.prototype.then和Promise.prototype.catch方法返回的是promise, 所以它们可以被链式调用。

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
这些函数的终止状态决定着链式调用中下一个promise的"已敲定settled"状态是什么。 任何不是throw的终止都会创建一个“已决议resolved”状态， 而以throw终止则会创建一个“已拒绝”状态。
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
```
window.onunhandledrejection = function (event) {
    if (event.reason.code && event.reason.code == "Module not ready") {
        window.requestIdleCallback(function (deadline) {
            loadModule(event.reason.moduleName)
                .then(performStartup)
        });
        event.preventDefault(); // 表明该promise已被处理
    }
}
window.onrejectionhandled = function (e) {
    console.log(e.reason)
} 
// 该处理都是全局的，因此不管源码如何， 所有的错误都会在同一个处理函数中被捕获并处理。
```
### 案列
当使用Node.js时，有些依赖模块可能会有未被处理的rejected promises,这些都会在运行时打印到控制台， 你可以在自己的代码中捕获这些信息，然后添加与unhandledrejection相应的处理函数来做分析和处理， 或只是为了然你的输出更整洁。
```
window.addEventListener("unhandledrejection", event => {
    /* 你可以在这里添加一些代码，以便检查
        event.promise中promise和
        event.reason中的rejection原因*/
    event.preventDefault();
}, false); 
```
# Promise的状态
* 待定pending： 初始状态， 既没有被兑现， 也没有被拒绝
* 已兑现fulfilled：意味着操作成功完成
* 已拒绝rejected：意味着操作失败

# 创建Promise
想要某个函数拥有promise功能， 只需让其返回一个promise即可。
```
function myAsyncFunction(url) {
    return new Promise((resolve, reject) => {
        const xhr = new XMLHttpRequest();
        xhr.open("GET", url);
        xhr.onload = () => resolve(xhr.responseText);
        xhr.onerror = () => reject(xhr.statusText);
        xhr.send();
    });
};
```
# 示例
```
let myFirstPromise = new Promise(function (resolve, reject) {
    //当异步代码执行成功时，我们才会调用resolve(...), 当异步代码失败时就会调用reject(...)
    //在本例中， 我们使用setTimeout(...)来模拟异步代码， 实际编码时可能是XHR请求或是HTML5的以写API方法。
    setTimeout(function () {
        resolve("成功！"); //代码正常执行
    }, 250);
});

myFirstPromise.then(function (successMessage) {
    //successMessage的值是上面调用resolve(...)方法传入的值
    //successMessage参数不一定非要是字符串类型
    console.log("Yay! " + successMessage);
});
```
```
function imgLoad(url) {
    // Create new promise with the Promise() constructor;
    // This has as its argument a function
    //  with two parameters, resolve and reject
    return new Promise(function (resolve, reject) {
        // Standard XHR to load an image
        var request = new XMLHttpRequest();
        request.open('GET', url);
        request.responseType = 'blob';
        // When the request loads, check whether it was successful
        request.onload = function () {
            if (request.status === 200) {
                // If successful, resolve the promise by passing back the request response
                resolve(request.response);
            } else {
                // If it fails, reject the promise with a error message
                reject(Error('Image didn\'t load successfully; error code:' + request.statusText));
            }
        };
        request.onerror = function () {
            // Also deal with the case when the entire request fails to begin with
            // This is probably a network error, so reject the promise with an appropriate message
            reject(Error('There was a network error'));
        };
        //  Send the request
        request.send();
    });
}

// Get a reference to the body element, and create a new image object
var body = document.querySelector('body');
var myImage = new Image();
// Call the function with the URL we want to load, but then chain the 
// promise then() method on to the end of it. This contains two callbacks
imgLoad('promise.jpg').then(function (response) {
    // The first runs when the promise resolves, with the request.response
    // specified within the resolve() method.
    var imageURL = window.URL.createObjectURL(response);
    myImage.src = imageUrl;
    body.appendChild(myImage);
    //  The second runs whwn the promise 
    //  is rejected, and logs the Error specified with the reject() method.
}, function (Error) {
    console.log(Error);
});
```
```
'use strict';
var promiseCount = 0;
function testPromise() {
    let thisPromiseCount = ++promiseCount;
    let log = document.getElementById('log');
    log.insertAdjacentHTML('beforeend', thisPromiseCount + ')开始(<small>同步代码开始</small>)<br />');
    //新构建一个promise实例， 使用Promise实现每过一段时间给计数器加一的过程， 每一段时间间隔为1~3秒不等
    let p1 = new Promise(
        //resolve 函数在Promise成功或失败的时都可能被调用
        (resolve, reject) => {
            log.insertAdjacentHTML('beforeend', thisPromiseCount + ') Promise开始(<small>异步代码开始</small><br />)');
            //创建一个异步调用
            window.setTimeout(
                function () {
                    // 填充 Promise
                    resolve(thisPromiseCount);
                }, Math.random() * 2000 + 1000);
        }
    );
    // Promise不论成功或失败都会调用then
    // catch()只有当promise失败时才会调用
    p1.then(
        //记录填充值
        function (val) {
            log.insertAdjacentHTML('beforeend', val + ')Promise 已填充完毕(<small>异步代码结束</small><br />)');
        })
        .catch(
            // 记录失败原因
            (reason) => {
                console.log('处理失败的promise (' + reason + ')');
            });
    log.insertAdjacentHTML('beforeend', thisPromiseCount + ')Promise made (<small>同步代码结束</small><br />)')
}
```
# 在旧式回调API中创建Promise
```
const wait = ms => new Promise(resolve => setTimeout(resolve, ms));
wait(10000).then(() => saySometing("10 seconds")).catch(failureCallback)
```
## 面试题

## 手写Promise

### Promise.prototype.then(onFulfilled, onRejected)
如果调用then的Promise的状态发生改变，但是then中并没有关于这种状态的回调函数， 那么then将创建一个没有经过回调函数处理的新Promise对象， 这个新Promise只是简单地接受调用这个then的原Promise的终态作为它的终态。
onFulfilled 如果不是函数， 则会在内部被替换为 x => x
onRejected 如果该不是函数， 则会在内部被替换为一个"Thrower"函数
当一个Promise完成或失败时， 返回函数将被异步调用（由当前的线程循环来调度完成）
### Promise.prototype.catch()
* 在异步函数中抛出的错误不会被catch捕获到
```
var p2 = new Promise(function (resolve, reject) {
    setTimeout(function () {
        throw 'Uncaught Exception!';
    }, 1000);
});

p2.catch(function (e) {
    console.log(e); //不会执行
})
```
*在resolve()后面抛出的错误会被忽略
```
var p3 = new Promise(function (resolve, reject) {
    resolve();
    throw 'Silenced Exception!';
});
p3.catch(function (e) {
    console.log(e); //不会执行
})

```
### Promise.prototype.finally()
```
let isLoading = true;
fetch(myRequest).then(function (rresponse) {
    var contentType = response.headers.get("content-type");
    if (contentType && contentType.includes("application/json")) {
        return response.json();
    }
    throw new TypeError("Oops, we have't got JSON!");
})
    .then(function (json) {/* process your JSON further */ })
    .catch(function (error) { console.log(error); })
    .finally(function () { isLoading = false; });

```
### Promise.resolve() 
手动创建一个已经resolve的Promise快捷方式
此函数将类Promise对象的多层嵌套展平。
不要在解析为自身的thenable上调用Promise.resolve， 这将导致无限递归。
与angular中的异步管道一起使用。
```
var original = Promise.resolve(33);
var cast = Promise.resolve(original);
cast.then(function (value) {
    console.log('value: ' + value)
});

console.log('original === cast?' + (original === cast));
// original === cast? true
//value : 33
```
#### resolve thenable并抛出错误
```
//Resolve一个thenable对象
var p1 = Promise.resolve({
    then: function (onFulfill, onReject) { onFulfill('fulfilled!'); }
});
console.log(p1 instanceof Promise) // True, 这是一个Promise对象

p1.then(function (v) {
    console.log(v); //输出“fulfilled!”
}, function (e) {
    // 不会被调用
});

//Thenable在callback之前抛出异常
// Promise rejects
var thenable = {
    then: function (resolve) {
        throw new TypeError("Throwing");
        resolve("Resolving");
    }
};

var p2 = Promise.resolve(thenable);
p2.then(function (v) {
    //不会被调用
}, function (e) {
    console.log(e); // TypeError: Throwing
});

// Thenable在callback之后抛出异常
// Promise resolves
var thenable = {
    then: function (resolve) {
        resolve("Resolve");
        throw new TypeError("Throwing");
    }
};
var p3 = Promise.resolve(thenable);
p3.then(function (v) {
    console.log(v); //输出"Resolving"
}, function (e) {
    // 不会被调用
})
```
### Promise.reject() 
手动创建一个已经reject的Promise的快捷方式

### Promise.all(iterable)
彼此相互依赖或者在其中任何一个reject时立即结束。
发起并行操作，然后等多个操作全部结束后进行下一步操作
返回一个新的promise对象，该promise对象在iterable参数对象所有的promise对象都成功的时候才会触发成功。把一个包含iterable里所有promise返回值的数组作为成功回调的返回值，顺序跟iterable的顺序保持一致
一旦有任何一个iterable里面的promise对象失败则立即触发该promise对象的失败，把iterable里第一个触发失败的promise对象的错误信息作为它的失败错误信息。
#### 返回值
* 参数为空： 已完成already resolved 状态的Promise
* 不包含任何promise: 异步完成 asnychronously resolved Promise, Google Chrome58 返回已完成already resolved状态 的Promise。
* 其他情况： 返回Pending的Promise， 这个返回的Promise之后会在所有的promise都完成或右一个失败时异步地变为完成或失败。
* 返回值将会按照参数内的promise顺序排列， 而不是由调用promise的完成顺序决定。
```
Promise.all([func1(), func2(), func3()])
.then(([result1, result2, result3]) => {/* use result1, result2, result3 */});
var p = Promise.all([1, 2, 3])
var p2 = Promise.all([1, 2, 3, Promise.resolve(444)]);
var p3 = Promise.all([1, 2, 3, Promise.reject(555)]);

setTimeout(function () {
    console.log(p);
    console.log(p2);
    console.log(p3);
});
```
#### Promise.all的异步和同步
当且仅当传入的可迭代对象为空时为同步
```
var p = Promise.all([]); // will be immediately resolved
var p2 = Promise.all([1337, "hi"]); // non-promise values will be ignored, but the evaluation will be done asynchronously
console.log(p);
console.log(p2);
setTimeout(function () {
    console.log('the stack is now empty');
    console.log(p2);
});
```
#### Promise.all的快速返回失败行为
```
var p1 = new Promise((resolve, reject) => {
    setTimeout(resolve, 1000, 'one')
});
var p2 = new Promise((resolve, reject) => {
    setTimeout(resolve, 2000, 'two')
});
var p3 = new Promise((resolve, reject) => {
    setTimeout(resolve, 3000, 'three')
});
var p4 = new Promise((resolve, reject) => {
    setTimeout(resolve, 4000, 'four')
});
var p5 = new Promise((resolve, reject) => {
    reject('reject');
});
Promise.all([p1, p2, p3, p4, p5]).then(values => {
    console.log(values);
}, reason => {
    console.log(reason)
});
// "reject"
```
### Promise.allSettled(iterable)
当您有多个彼此不依赖的异步任务成功完成时， 或者您总是想知道每个promise的结果时，通常使用它。
```
const promise1 = Promise.resolve(3);
const promise2 = new Promise((resolve, reject) => setTimeout(reject, 100, 'foo'));
const promises = [promise1, promise2];

Promise.allSettled(promises).
    then((results) => results.forEach((result) => console.log(result.status)));
```
### Promise.race(iterable)
一旦迭代器中的某个promise解决或拒绝， 返回的promise就会解决或拒绝。
如果传的迭代式空的， 则返回的promise将永远等待。
```
const promise1 = new Promise((resolve, reject) => {
    setTimeout(resolve, 500, 'one');
});

const promise2 = new Promise((resolve, reject) => {
    setTimeout(resolve, 100, 'two');
});
Promise.race([promise1, promise2]).then((value) => {
    console.log(value);
    //Both resolve, but promise2 is faster
})
```
### Promise.any(iterable)
* 接收一个Promise可迭代对象， 只要其中的一个Promise成功， 就返回那个已经成功的promise.
* 如果没有没有一个成功， 就返回一个失败的promise和AggregateError类型的实例。
TC39第四阶段草案 --- 2021.5.27

# Reference links
* https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Using_promises
* https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Promise
* https://www.bilibili.com/video/BV1MJ41197Eu/?spm_id_from=autoNext
