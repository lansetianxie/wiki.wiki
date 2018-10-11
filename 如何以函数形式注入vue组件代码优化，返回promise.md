[返回首页](Home)

[返回上一页](Vue相关)

# 如何以函数形式注入vue组件代码优化，返回promise 
## 代码示例
### 1、确认弹窗组件作成
```html
<template>
  <transition name="fade">
    <div class="confirm" v-show="visible">
      <div class="bg">
      </div>
      <div class="win fb fb-cross-center fb-col">
        <div class="title">
          <span class="font-36 c-191F25 ">{{title}}</span>
        </div>
        <div class="tips">
          <span class="font-30 c-191F25 opacity-56">{{tips}}</span>
        </div>
        <div class="btns font-36 c-default">
          <div class="bt-191F25-8" v-for="(btnName, index) in btnNames" :key="index" @click="handleClickBtn(index)">
            <span>{{btnName}}</span>
          </div>
        </div>
      </div>
    </div>
  </transition>
</template>

<script>

export default {
  name: 'MConfirm',
  components: {
  },
  data () {
    return {
      visible: true,
      title: '',
      tips: '',
      btnNames: []
    }
  },
  methods: {
    handleClickBtn (_index) {
      this.close(_index)
    },
    close (_index) {
      this.visible = false
      this.onClose(_index)
    }
  },
  mounted () {
  }
}
</script>

<style scoped>
.confirm > .bg {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(25, 31, 37, 0.4);
  z-index: 1001;
}
.confirm > .win {
  position: fixed;
  left: 0;
  right: 0;
  top: 0;
  bottom: 0;
  width: calc(100% - 20px);
  max-width: 582px;
  max-height: 454px;
  margin: auto;
  background: #ffffff;
  border-radius: 6px;
  padding: 40px 48px 8px 48px;
  z-index: 1001;
}
.title {
  width: 100%;
  text-align: center;
}
.title > span {
  line-height: 46px;
}
.tips {
  width: 100%;
  padding-top: 24px;
  padding-bottom: 36px;
}
.tips > span {
  line-height: 40px;
}
.btns {
  width: 100%;
}
.btns > div {
  margin-left: -48px;
  margin-right: -48px;
  text-align: center;
  line-height: 88px;
}
.btns > div > span {
  line-height: 46px;
}
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s;
  opacity: 1;
}
.fade-enter, .fade-leave-to /* .fade-leave-active below version 2.1.8 */ {
  opacity: 0;
}
</style>
```
### 2、Vue中调用函数作成（MConfirm(option)）
```javascript
import Vue from 'vue'

const MConfirmConstructor = Vue.extend(require('./MConfirm.vue')) // 直接将Vue组件作为Vue.extend的参数

let nId = 1
let MConfirmInstance = null

/**
 * 登录窗口
 * @param {object} option 配置
 */
const MConfirm = option => {
  return new Promise((resolve, reject) => {
    if (!MConfirmInstance) {
      let id = 'MConfirm'
      let _option = {}

      !option && (option = {})
      _option.title = option.title || '提示'
      _option.tips = option.tips || ''
      _option.btnNames = option.btnNames || []
      _option.onClose = function (_index) {
        MConfirm.close()
        resolve(_index)
      }

      MConfirmInstance = new MConfirmConstructor({ data: _option })

      MConfirmInstance.id = id
      MConfirmInstance.vm = MConfirmInstance.$mount() // 挂载但是并未插入dom，是一个完整的Vue实例
      MConfirmInstance.dom = MConfirmInstance.vm.$el
      document.body.appendChild(MConfirmInstance.dom) // 将dom插入body
    }
    MConfirmInstance.dom.style.zIndex = nId + 1001 // 后插入的LoginWin组件z-index加一，保证能盖在之前的上面
    MConfirmInstance.vm.visible = true
  })
}

MConfirm.close = function () {
  if (MConfirmInstance) {
    document.body.removeChild(MConfirmInstance.dom)
    MConfirmInstance = null
  }
}

export default MConfirm
```
### 3、导出
```javascript
import MConfirm from './MConfirm.js'

const install = function (Vue, opts = {}) {
  /* istanbul ignore if */
  if (install.installed) return
  Vue.prototype.$mconfirm = MConfirm
}

/* istanbul ignore if */

if (typeof window !== 'undefined' && window.Vue) {
  install(window.Vue)
}

export default { install }
```
### 4、使用
```javascript
// main.js
// 导入
import MUI from '@/MUI/index.js'

Vue.use(MUI)
// xxxx.vue
() => {
    this.$mconfirm({
      title: '完善访客信息失败',
      tips: '该访客与外部联系人相似度过高，请选择以下方式继续完善',
      btnNames: ['添加为现有联系人', '新建联系人', '下次完善']
     })
       .then(res => {})
       .catch()
}
```