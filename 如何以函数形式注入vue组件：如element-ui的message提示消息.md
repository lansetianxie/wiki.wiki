[返回首页](Home)

[返回上一页](Vue相关)

# Vue中如何实现像element-ui中Message消息提示框那样以函数调用形式注入vue组件
## 代码示例
### 1、消息提示框组件作成
```html
// /components/H5Notice.vue
<template>
  <transition name="fade"  @after-enter="handleAfterEnter" @after-leave="handleAfterLeave">
    <section class="tips" @click="handleClick"  v-show="visible">
      <div class="message" >
         {{message}}
      </div>
    </section>
  </transition>
</template>

<script>
export default {
  name: 'H5Notice',
  data () {
    return {
      visible: true,
      timer: null,
      message: '',
      delay: 3000,
      callBack: null
    }
  },
  methods: {
    // 点击消息框时关闭
    handleClick (evt) {
      evt.preventDefault()
      this.doClose()
    },
    // 进入动画执行完成时触发
    handleAfterEnter () {
      this.timer = setTimeout(() => {
        this.doClose()
      }, this.delay)
      this.$emit('opend')
    },
    // 离开动画执行完成时触发
    handleAfterLeave () {
      this.$emit('closed')
      this.callBack && this.callBack()
    },
    doClose () {
      this.visible = false
      clearTimeout(this.timer)
      this.timer = null
      this.$emit('close', '')
    }
  },
  mounted () {
    this.handleAfterEnter()
  }
}
</script>

<style scoped>
  .message {
    text-align: center;
    font-size: 18px;
    color: #ffffff;
    line-height: 25px;
  }
  .tips {
    position: fixed;
    left: 0;
    right: 0;
    top: 40%;
    margin: auto;
    padding: 15px;
    width: 270px;
    background: #474D51;
    z-index: 1001;
  }
  .fade-enter-active, .fade-leave-active {
    transition: opacity .5s;
    opacity: 1;
  }
  .fade-enter, .fade-leave-to /* .fade-leave-active below version 2.1.8 */ {
    opacity: 0;
  }
</style>
```

### 2、Vue中调用函数作成（this.$notice('message')）
```javascript
// /components/index.js
import Vue from 'vue'

const NoticeConstructor = Vue.extend(require('./H5Notice.vue')) // 直接将Vue组件作为Vue.extend的参数,创建Vue子类

let nId = 1 // id计数

const Notice = (message, delay, callBack) => { // 定义调用函数
  let id = 'notice-' + nId++

  const NoticeInstance = new NoticeConstructor({  // 创建子类(消息框)实例
    data: {
      message: message,
      delay: delay || 3000,
      callBack: callBack || null
    }
  }) // 实例化一个带有content内容的Notice

  NoticeInstance.id = id
  NoticeInstance.vm = NoticeInstance.$mount() // 挂载但是并未插入dom，是一个完整的Vue实例
                                                                                                  // 返回实例自身
  NoticeInstance.vm.visible = true
  NoticeInstance.dom = NoticeInstance.vm.$el   // Vue 实例使用的根 DOM 元素
  document.body.appendChild(NoticeInstance.dom) // 将dom插入body
  NoticeInstance.dom.style.zIndex = nId + 1001 // 后插入的Notice组件z-index加一，保证能盖在之前的上面
  return NoticeInstance.vm // 返回子类实例
}

export default {
  install: Vue => {
    Vue.prototype.$notice = Notice // 将Notice组件暴露出去，并挂载在Vue的prototype上
  }
}
```
### 3、使用
```javascript
// main.js
// 导入
import H5UI from '@/components'
Vue.use(H5UI)

// xxxx.vue
() => {
  this.$notice('我是消息提示框')
}
```

## 参考
* element-ui原代码