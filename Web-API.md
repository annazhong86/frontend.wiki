# JavaScript执行上下文
每一个执行上下文在本质上都是一种作用域阶层。每个代码段开始执行的时候都会创建一个新的上下文来运行它， 并且在代码退出的时候销毁掉。
* 全局上下文是为运行代码主体而创建的执行上下文，是为那些存在于javascript函数之外的任何代码而创建的。
* 每个函数会在执行的时候创建自己的执行上下文， 这个上下文就是通常说的“本地上下文”
* 使用eval()函数也会创建一个新的执行上下文。

# 执行上下文栈

# 事件循环
事件循环负责收集事件（包括用户事件以及其他非用户事件等）、对任务进行排队以便在合适的时候执行回调。然后执行所有处于等待中的JavaScript任务（宏任务）。 然后是微任务， 然后再开始下一次循环之前执行一些必要的渲染和绘制操作。
事件循环会驱动发生在浏览器中与用户交互有关的一切。

## 主线程
网页或者app的代码和浏览器本身的用户界面程序运行在相同的线程中， 共享相同的事件循环， 它除了运行网页本身的代码之外，还负责收集和派发用户和其他事件， 以及渲染和绘制网页内容等。

## 三种事件循环
### Window事件循环
window事件循环驱动所有同源的窗口

### Workder事件循环
* web worker
* shared workder
* service worker
worker被放在一个或多个独立于“主代码”的代理中。
浏览器可能会用单个或多个事件循环来处理给定类型的所有worker。

### Worklet事件循环
用于驱动运行worklet的 代理
* Worklet（en-US）
* AudioWorklet(en-US)
* PaintWorklet(en-US)

多个同源窗口可能运行在相同的事件循环中， 每个队列任务进入到事件循环中以便处理器能够轮流对它们进行处理。
* 如果一个窗口打开了另一个窗口， 它们可能会共享一个事件循环
* 如果窗口是包含在iframe中， 则它可能会和包含它的窗口共享一个事件循环。
* 在多进程浏览器中多个窗口碰巧共享了同一个进程

## 任务VS微任务
任务就是指计划由标准机制来执行的任何JavaScript。
* 当执行来自任务队列中的任务时， 在每一次新的事件循环开始迭代的时候运行时都会执行队列中的每个任务。在每次迭代开始之后加入到队列中的任务需要在写一次迭代开始之后才会被执行。
* 每次当一个任务退出且执行上下文为空的时候，微任务队列中的每一个微任务会依次被执行， 不同的是它会等到微任务队列为空才会停止， 即使中途有微任务加入。
* 微任务可以添加新的微任务到队列中， 并在下一个任务开始执行之前且当前事件循环结束之前执行完所有的微任务。

## 问题
代码与浏览器的用户界面运行在同一个线程中， 共享同一个事件循环， 假设代码阻塞或者进入无限循环， 则浏览器会卡死。
### 解决方案
* 使用web worker 可以让主线程另起新的线程来运行脚本。
* 一个设计良好的网站或应用会把一些复杂的或者耗时的操作交给worker去做， 这样可以让主线程除了更新、布局和渲染网页之外， 尽可能少的去做其他事情。
* 使用promise等异步JS技术可以使得主线程在等待请求返回结果的同时继续往下执行， 这样能够进一步减轻上面提到的情况。
* 主框架代码，可能更需要将代码安排在主线程上一个安全的时间来运行， 它与任何请求的结果或者任务无关。
* 微任务是另一种解决该问题的方案， 通过将代码安排在下一次事件循环开始之前运行而不是必须要等到下一次开始之后才执行， 这样可以提供一个更好的访问级别。
* queueMicrotask()可以让开发者创建一个统一的微任务队列，它能够在任何时候即便是当JavaScript执行上下文栈中没有执行上下文剩余时也可以将代码安排在一个安全的时间运行。

# microtasks
A microtask is a short function which is executed after the function or program which created it exits and only if the JavaScript excution stack is empty, but before returning control to the event loop being used by the user agent to drive the scripts execution environment. This event loop may be either the browser's main event loop or the event loop driving a eb worker. 
* JS promise & Mutation Observer API both use the microtask queue to run their callbacks.
* queueMicrotask() method is exposed on the window and worker interfaces through the WindowOrWorkerGlobalScope mmixin, in order to allow microtasks to be used by third-party libraries, frameworks and polyfills.

## Two key differences
* each time a task exits, the event loop checks to see if the task is returning control to other JavaScript code. If not, it runs of the microtasks in the microtask queue. The microtask queue is , then, processed multiple times per iteration of the event loop, including after handling events and other callbacks.
* if a microtask adds more microtasks to the queue by calling queueMicrotask(), those newly=added microtasks execute before the next task is run. That's because the event loop will keep calling microtask until there are none left in the queue, even if more keep getting added.

## Using microtasks
* Abusing this capability will lead to performance problems.
* you should typically use microtasks only when there's no other solution, or when creating frameworks or libraries that need to use microtasks in orderr to create the functionality thet're implementing.
### enqueue microtasks
* creating a promise that resolves immediately
* queueMicrotask() method adds a standard way to introduce a microtask safely and without tricks.
### When to use microtasks
* capturing or checking results
* performing cleanup
* after the main body of a javascript execution context exits, but before any event handlers, timeouts and intervals, or other callbacks are processed.

### When is that useful?
* to ensure consistent ordering of tasks, even when results or data is available synchronously, but while simultaneously reducing the risk of user-discernible delays in operations.
```
customElements.prototype.getData = url => {
    if (this.cache[url]) {
        queueMicrotask(() => {
            this.data = this.cache[url];
            this.dispatchEvent(new Event("load"));
        });
    } else {
        fetch(url).then(result => result.arrayBuffer()).then(data => {
            this.cache[url] = data;
            this.data = data;
            this.dispatchEvent(new Event("load"));
        });
    }
}
```
## queueMicrotask()


