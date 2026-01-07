<template>
  <div>
    <el-select v-model="brandId" clearable filterable placeholder="请选择">
      <el-option
        v-for="item in brands"
        :key="item.brandId"
        :label="item.brandName"
        :value="item.brandId"
      ></el-option>
    </el-select>
  </div>
</template>

<script>
import PubSub from 'pubsub-js'
export default {
  components: {},
  props: {},
  data () {
    return {
      catId: 0,
      brands: [
        {
          label: 'a',
          value: 1
        }
      ],
      brandId: '',
      subscribe: null
    }
  },
  computed: {},
  // 监控data中的数据变化
  watch: {
    brandId (val) {
      console.log('brandId', val)
      PubSub.publish('brandId', val)
    }
  },
  // 方法集合
  methods: {
    getCatBrands () {
      this.$http({
        url: this.$http.adornUrl('/product/categorybrandrelation/brands/list'),
        method: 'get',
        params: this.$http.adornParams({
          catId: this.catId
        })
      }).then(({data}) => {
        this.brands = data.data
      })
    }
  },
  created () {
  },
  mounted () {
    // 监听三级分类消息的变化
    this.subscribe = PubSub.subscribe('catPath', (msg, val) => {
      this.brandId = ''
      this.catId = val[val.length - 1]
      this.getCatBrands()
    })
  },
  beforeCreate () {
  },
  beforeMount () {
  },
  beforeUpdate () {
  },
  updated () {
  },
  beforeDestroy () {
    PubSub.unsubscribe(this.subscribe) // 销毁订阅
  },
  destroyed () {
  },
  activated () {
  }
}
</script>
<style>
</style>
