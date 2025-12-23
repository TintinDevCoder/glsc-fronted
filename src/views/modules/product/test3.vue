<template>
  <div>

  </div>
</template>

<script>
export default {
  data () {
    return {}
  },
  methods: {
    batchDelete () {
      let catIds = []
      let catNames = []
      let checkedNodes = this.$refs.menutree.getCheckedNodes()
      console.log(checkedNodes)
      for (let i = 0; i < checkedNodes.length; i++) {
        catIds.push(checkedNodes[i].catId)
        catNames.push(checkedNodes[i].name)
      }
      this.$confirm(`确定对[${catNames.join(',')}]进行[${catNames ? '删除' : '批量删除'}]操作?`, '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.$http({
          url: this.$http.adornUrl('/product/category/delete'),
          method: 'post',
          data: this.$http.adornData(catIds, false)
        }).then(({data}) => {
          if (data && data.code === 0) {
            this.$message({
              message: '删除成功',
              type: 'success',
              duration: 1500,
              onClose: () => {
                this.getDataList()
              }
            })
            console.log('删除成功')
            this.flush()
          } else {
            this.$message.error(data.msg)
            console.log('删除失败')
          }
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: '已取消删除'
        })
      })
    }
  },
  created () {
  },
  mounted () {
  },
  beforeDestroy () {
  }
}
</script>

<style scoped lang="scss">

</style>
