### 1.vue中computed和watch区别
computed和watch都是以vue的依赖追踪机制为基础的，

**computed**
* data、props等属性发生变化的时候调用
* 计算属性不在data中，是基于data或props中的数据通过计算得到的新值
* computed 属性跟data对象数据属性一样，以属性访问的形式调用
* 如果compted 属性值是函数，默认走get方法且必须要有一个返回值，函数返回值就是属性的属性值
* computed 属性值会缓存计算结果，在重复调用下直接取缓存中的计算结果，只有当依赖的数据发生改变才会触发重新计算
* computed 属性都有一个get、set方法，数据发生变化时调用set方法

**watch**
* 主要监听数据的变化，可以监听的数据：data、props、computed内的数据
* watch支持异步
* watch不支持缓存，监听的数据改变会直接触发相应的操作
* watch监听函数有两个参数(newValue, oldValue)


### 2.computed如何实现缓存


### 3.vue模板是如何编译的

### 4.vue diff
