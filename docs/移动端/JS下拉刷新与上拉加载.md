# JS 实现下拉刷新与上拉加载更多

适用于移动端 H5、Hybrid App，使用原生 JavaScript，不依赖第三方库。

## 一、实现原理

### 下拉刷新

通过 `touchstart` 记录初始坐标，`touchmove` 计算移动距离，`touchend` 判断是否达到刷新阈值。只有滚动容器处于顶部时才允许下拉刷新。

- `scrollTop <= 0`：处于顶部。
- `deltaY = currentY - startY`：手指移动距离。
- `distance = deltaY * 0.5`：阻尼效果。
- `distance >= threshold`：松手触发刷新。

### 上拉加载更多

监听 `scroll` 或使用 `IntersectionObserver` 检测底部元素。

```js
const { scrollTop, scrollHeight, clientHeight } = container;
const remaining = scrollHeight - scrollTop - clientHeight;
if (remaining <= 50) loadMore();
```

## 二、原生 JS 完整实现

### HTML

```html
<div id="container">
    <div id="refresh">下拉刷新</div>
    <ul id="list"></ul>
    <div id="footer">上拉加载更多</div>
</div>
```

### CSS

```css
* { box-sizing: border-box; }
body { margin: 0; }
#container {
    height: 100vh;
    height: 100dvh;
    overflow-y: auto;
    overscroll-behavior-y: contain;
    -webkit-overflow-scrolling: touch;
}
#refresh {
    height: 0;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #999;
    font-size: 14px;
}
#list { margin: 0; padding: 0; list-style: none; }
#list li { padding: 20px; border-bottom: 1px solid #eee; }
#footer { padding: 15px; text-align: center; color: #999; font-size: 14px; }
```

### JavaScript

```js
const container = document.querySelector('#container');
const refresh = document.querySelector('#refresh');
const list = document.querySelector('#list');
const footer = document.querySelector('#footer');
let startY = 0, startX = 0, distance = 0;
let pulling = false, refreshing = false, loading = false, finished = false;
let page = 0;
const pageSize = 20;
const threshold = 60, maxDistance = 120, bottomThreshold = 50;

container.addEventListener('touchstart', e => {
    pulling = false;
    distance = 0;
    if (container.scrollTop <= 0 && !refreshing && !loading && e.touches.length === 1) {
        startY = e.touches[0].clientY;
        startX = e.touches[0].clientX;
        pulling = true;
        refresh.style.transition = 'none';
    }
}, { passive: true });

container.addEventListener('touchmove', e => {
    if (!pulling || refreshing || loading) return;
    const deltaY = e.touches[0].clientY - startY;
    const deltaX = e.touches[0].clientX - startX;
    if (e.touches.length !== 1 || deltaY <= 0 || Math.abs(deltaX) > Math.abs(deltaY) || container.scrollTop > 0) {
        pulling = false;
        resetRefresh();
        return;
    }
    if (e.cancelable) e.preventDefault();
    distance = Math.min(deltaY * 0.5, maxDistance);
    refresh.style.height = `${distance}px`;
    refresh.textContent = distance >= threshold ? '释放立即刷新' : '下拉刷新';
}, { passive: false });

container.addEventListener('touchend', () => {
    if (!pulling) return;
    pulling = false;
    if (distance >= threshold) refreshData();
    else resetRefresh();
});
container.addEventListener('touchcancel', () => {
    if (!pulling) return;
    pulling = false;
    resetRefresh();
});

function resetRefresh() {
    distance = 0;
    refresh.style.transition = 'height 0.25s ease';
    refresh.style.height = '0px';
    refresh.textContent = '下拉刷新';
}

container.addEventListener('scroll', () => {
    if (loading || refreshing || finished || pulling) return;
    const { scrollTop, scrollHeight, clientHeight } = container;
    if (scrollHeight - scrollTop - clientHeight <= bottomThreshold) loadMore();
}, { passive: true });

// 模拟分页接口，实际项目替换为 fetch 或 axios
function fetchData(page, pageSize) {
    return new Promise(resolve => {
        setTimeout(() => {
            const total = 85;
            const start = (page - 1) * pageSize;
            const end = Math.min(start + pageSize, total);
            const data = [];
            for (let i = start; i < end; i++) {
                data.push({ id: i + 1, title: `列表数据 ${i + 1}` });
            }
            resolve({ data, total });
        }, 800);
    });
}

function renderList(data, append = true) {
    const fragment = document.createDocumentFragment();
    data.forEach(item => {
        const li = document.createElement('li');
        li.textContent = item.title;
        fragment.appendChild(li);
    });
    if (!append) list.replaceChildren();
    list.appendChild(fragment);
}

async function refreshData() {
    if (refreshing || loading) return;
    refreshing = true;
    refresh.style.transition = 'height 0.25s ease';
    refresh.style.height = `${threshold}px`;
    refresh.textContent = '正在刷新...';
    try {
        const res = await fetchData(1, pageSize);
        renderList(res.data, false);
        page = 1;
        finished = list.children.length >= res.total;
        footer.textContent = finished ? '没有更多数据了' : '上拉加载更多';
    } catch (error) {
        console.error(error);
        footer.textContent = '刷新失败，请重试';
    } finally {
        refreshing = false;
        resetRefresh();
    }
}

async function loadMore() {
    if (loading || refreshing || finished || pulling) return;
    loading = true;
    footer.textContent = '正在加载...';
    try {
        const nextPage = page + 1;
        const res = await fetchData(nextPage, pageSize);
        renderList(res.data, true);
        page = nextPage;
        finished = res.data.length === 0 || list.children.length >= res.total;
        footer.textContent = finished ? '没有更多数据了' : '上拉加载更多';
    } catch (error) {
        console.error(error);
        footer.textContent = '加载失败，点击重试';
    } finally {
        loading = false;
    }
}
footer.addEventListener('click', () => page === 0 ? refreshData() : loadMore());
refreshData();
```

## 三、IntersectionObserver 实现上拉加载

可替换前面的 scroll 监听，不要同时使用两种触发方式。

```js
const observer = new IntersectionObserver(entries => {
    if (entries[0].isIntersecting && !loading && !refreshing && !finished && !pulling) {
        loadMore();
    }
}, {
    root: container,
    rootMargin: '0px 0px 100px 0px',
    threshold: 0
});
observer.observe(footer);
// 页面销毁时：observer.disconnect();
```

| 参数 | 作用 |
|---|---|
| root | 滚动容器，null 表示浏览器视口 |
| rootMargin | 扩大或缩小检测区域 |
| threshold | 相交比例阈值 |
| isIntersecting | 是否与检测区域相交 |
| observe | 开始监听 |
| disconnect | 取消监听 |

注意：首屏不足一屏或 footer 始终可见时，需要在请求成功、布局更新后主动检查是否继续加载；失败时应等待重试，避免无限请求。

## 四、状态管理

```mermaid
flowchart TD
    A[Idle 空闲] -->|下拉刷新| B[Refreshing 请求第一页]
    A -->|触底| C[Loading 请求下一页]
    B --> D[更新数据及分页状态]
    C --> D
    D --> A
```

| 状态 | 作用 |
|---|---|
| pulling | 正在下拉 |
| refreshing | 正在刷新 |
| loading | 正在加载更多 |
| finished | 全部数据已加载 |
| page | 当前页码 |
| pageSize | 每页数量 |

刷新与加载应互斥，也可以使用统一的枚举状态。请求成功后再更新页码，失败时保留原有数据和页码。

## 五、常见问题及优化

| 问题 | 解决方案 |
|---|---|
| 重复请求 | loading 状态锁 |
| 刷新与加载同时执行 | 请求互斥或 AbortController |
| 请求失败导致跳页 | 成功后更新 page |
| 没有更多数据仍请求 | finished 判断 |
| 浏览器默认刷新冲突 | overscroll-behavior、preventDefault |
| 横向滑动误触发 | 比较 deltaX 和 deltaY |
| 下拉动画卡顿 | transform + requestAnimationFrame |
| 大量 DOM | 虚拟列表 |
| 首屏不足一屏 | 主动检查并继续加载 |
| 页面销毁 | removeEventListener、disconnect |
| 异步请求顺序错乱 | 请求序列号或 AbortController |

`touchmove` 中调用 `preventDefault()` 时，监听器必须设置 `passive: false`，且事件必须允许取消。旧版 WebView 对 CSS 属性的支持存在差异。

## 六、方案对比

| 方案 | 使用场景 |
|---|---|
| touch 事件 | 自定义下拉刷新 |
| scroll 事件 | 上拉加载、旧 WebView |
| IntersectionObserver | 现代浏览器上拉加载 |
| BetterScroll | 复杂移动端滚动交互 |
| Vant PullRefresh + List | Vue 移动端项目 |
| Native + JSBridge | Hybrid App 原生刷新交互 |

## 七、面试总结

下拉刷新通过 touchstart、touchmove、touchend 监听手势，在滚动容器处于顶部时计算移动距离，通过阻尼系数控制动画，松手达到阈值则重新请求第一页。

上拉加载通过 scroll 计算底部剩余距离，或通过 IntersectionObserver 检测底部元素进入可视区域，触发下一页请求并追加数据。

核心难点是请求互斥、防重复加载、分页状态、异常处理、浏览器默认行为和长列表性能优化。Hybrid App 中可将手势、动画、状态管理和业务请求封装为独立类。

> 本示例采用模拟接口和独立滚动容器，尚未进行 iOS、Android WebView 真机兼容性测试。原对话中的交互演示未嵌入本文档，状态流程使用 Mermaid 表示。
