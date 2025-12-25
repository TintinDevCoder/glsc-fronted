<template>
  <el-tree
    ref="menutree"
    :data="menus"
    :expand-on-click-node="false"
    :props="defaultProps"
    node-key="catId"
    @node-click="handleCategoryNodeClick"
  >
  </el-tree>
</template>

<script>
export default {
  data () {
    return {
      menus: [], // 菜单数据
      defaultProps: {
        children: 'children', // 标注子节点
        label: 'name' // 标注显示的字段
      },
      expandedKey: []
    }
  },
  methods: {
    // 获取菜单数据
    getMenus () {
      this.$http({
        url: this.$http.adornUrl('/product/category/list/tree'),
        method: 'get'
      }).then(data => {
        console.log(data)
        this.menus = data.data.page
      })
    },
    // 刷新菜单
    flush (data) {
      this.updateNodes = []
      this.expandedKey = data
      this.maxLevel = 0
      console.log('flush:', data)
      this.category = {
        name: '',
        parentCid: 0,
        catLevel: 0,
        showStatus: 1,
        sort: 0,
        catId: null,
        icon: '',
        productUnit: ''
      }
      this.getMenus()
    },
    // 节点点击事件
    handleCategoryNodeClick (data, node, component) {
      console.log('handleCategoryNodeClick', data, node, component)
      this.$emit('category-node-click', data, node, component)
    }
  },
  created () {
    this.getMenus()
  },
  mounted () {
  },
  beforeDestroy () {
  }
}
</script>

<style lang="scss" scoped>

</style>
