<template>

  <div>
<!--    <el-cascader
      v-model="paths"
      :options="categorys"
      :props="setting"
      clearable
      filterable
      placeholder="试试搜索：手机"
    ></el-cascader>-->
    <el-cascader
      filterable
      v-model="paths"
      :options="options"
      :props="defaultProps"
      :show-all-levels="false"></el-cascader>
  </div>
</template>

<script>
export default {
  components: {},
  // 接受父组件传来的值
  props: {
    catelogPath: {
      type: Array,
      default () {
        return []
      }
    }
  },
  data () {
    // 这里存放数据
    return {
      defaultProps: {
        children: 'children',
        value: 'catId',
        label: 'name'
      },
      options: [],
      paths: this.catelogPath
    }
  },
  watch: {
    catelogPath (v) {
      this.paths = this.catelogPath
    },
    paths (v) {
      this.$emit('update:catelogPath', v)
      // 还可以使用pubsub-js进行传值
      this.PubSub.publish('catPath', v)
    }
  },
  // 方法集合
  methods: {
    // 获取分类列表
    getCategoryList () {
      this.$http({
        url: this.$http.adornUrl('/product/category/list/tree'),
        method: 'get'
      }).then(data => {
        console.log('getCategoryList', data)
        this.options = data.data.page
      })
    },
    flush () {
      this.paths = []
      this.visible = false
    }
  },
  // 生命周期创建完成（可以访问当前this实例）
  created () {
    this.getCategoryList()
  }
}
</script>
<style>
</style>
