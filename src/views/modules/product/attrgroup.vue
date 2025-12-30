<template>
  <div>
    <el-row :gutter="20">
      <el-col :span="6">
        <category @category-node-click="handleCategoryClick"></category>
      </el-col>
      <el-col :span="18">
        <div class="mod-config">
          <el-form :inline="true" :model="dataForm" @keyup.enter.native="getDataList()">
            <el-form-item>
              <el-input v-model="dataForm.key" clearable placeholder="参数名"></el-input>
            </el-form-item>
            <el-form-item>
              <el-button @click="getDataList()">查询</el-button>
              <el-button type="success" @click="getAllDataList()">查询全部</el-button>
              <el-button v-if="isAuth('product:attrgroup:save')" type="primary" @click="addOrUpdateHandle()">新增
              </el-button>
              <el-button v-if="isAuth('product:attrgroup:delete')" :disabled="dataListSelections.length <= 0"
                         type="danger"
                         @click="deleteHandle()">批量删除
              </el-button>
            </el-form-item>
          </el-form>
          <el-table
            v-loading="dataListLoading"
            :data="dataList"
            border
            style="width: 100%;"
            @selection-change="selectionChangeHandle">
            <el-table-column
              align="center"
              header-align="center"
              type="selection"
              width="50">
            </el-table-column>
            <el-table-column
              align="center"
              header-align="center"
              label="分组id"
              prop="attrGroupId">
            </el-table-column>
            <el-table-column
              align="center"
              header-align="center"
              label="组名"
              prop="attrGroupName">
            </el-table-column>
            <el-table-column
              align="center"
              header-align="center"
              label="排序"
              prop="sort">
            </el-table-column>
            <el-table-column
              align="center"
              header-align="center"
              label="描述"
              prop="descript">
            </el-table-column>
            <el-table-column
              align="center"
              header-align="center"
              label="组图标"
              prop="icon">
              <template slot-scope="scope">
                <span class="demonstration">{{ fit }}</span>
                <!--<el-image
                            fit="fill"
                            :src="scope.row.logo"
                            style="width: 100px; height: 80px">
                </el-image>-->
                <img
                  :src="scope.row.icon"
                  style="width: 100px; height: 80px; cursor: pointer;"
                />
              </template>
            </el-table-column>
            <el-table-column
              align="center"
              header-align="center"
              label="所属分类"
              prop="catelogId">
            </el-table-column>
            <el-table-column
              align="center"
              fixed="right"
              header-align="center"
              label="操作"
              width="150">
              <template slot-scope="scope">
                <el-button size="small" type="text" @click="relationHandle(scope.row.attrGroupId)">关联</el-button>
                <el-button size="small" type="text" @click="addOrUpdateHandle(scope.row.attrGroupId)">修改</el-button>
                <el-button size="small" type="text" @click="deleteHandle(scope.row.attrGroupId)">删除</el-button>
              </template>
            </el-table-column>
          </el-table>
          <el-pagination
            :current-page="pageIndex"
            :page-size="pageSize"
            :page-sizes="[10, 20, 50, 100]"
            :total="totalPage"
            layout="total, sizes, prev, pager, next, jumper"
            @size-change="sizeChangeHandle"
            @current-change="currentChangeHandle">
          </el-pagination>
          <!-- 弹窗, 新增 / 修改 -->
          <add-or-update v-if="addOrUpdateVisible" ref="addOrUpdate" @refreshDataList="getDataList"></add-or-update>

          <!-- 修改关联关系 -->
          <relation-update v-if="relationVisible" ref="relationUpdate" @refreshData="getDataList"></relation-update>
        </div>
      </el-col>
    </el-row>

  </div>
</template>

<script>
import Category from '../common/category.vue'
import AddOrUpdate from './attrgroup-add-or-update'
import RelationUpdate from './attr-group-relation'
export default {
  data () {
    return {
      dataForm: {
        key: ''
      },
      dataList: [],
      pageIndex: 1,
      pageSize: 10,
      totalPage: 0,
      dataListLoading: false,
      dataListSelections: [],
      addOrUpdateVisible: false,
      selectCategoryId: 0,
      relationVisible: false
    }
  },
  components: {
    Category,
    AddOrUpdate,
    RelationUpdate
  },
  activated () {
    this.getDataList()
  },
  methods: {
    // 处理分组与属性的关联
    relationHandle (groupId) {
      this.relationVisible = true
      this.$nextTick(() => {
        this.$refs.relationUpdate.init(groupId)
      })
    },
    // 节点点击事件
    handleCategoryClick (data, node, component) {
      console.log('CategoryClick', data, node, component)
      // 只处理第三级分类
      if (node.level === 3) {
        this.selectCategoryId = data.catId
        // 根据分类id筛选数据列表
        this.getDataList()
      }
    },
    // 获取数据列表
    getDataList () {
      this.dataListLoading = true
      this.$http({
        url: this.$http.adornUrl(`/product/attrgroup/list/${this.selectCategoryId}`),
        method: 'get',
        params: this.$http.adornParams({
          'page': this.pageIndex,
          'limit': this.pageSize,
          'key': this.dataForm.key
        })
      }).then(({data}) => {
        console.log('getDataList', data)
        if (data && data.code === 0) {
          this.dataList = data.data.list
          this.totalPage = data.data.totalCount
        } else {
          this.dataList = []
          this.totalPage = 0
        }
        this.dataListLoading = false
      })
    },
    getAllDataList () {
      this.selectCategoryId = 0
      this.getDataList()
    },
    // 每页数
    sizeChangeHandle (val) {
      this.pageSize = val
      this.pageIndex = 1
      this.getDataList()
    },
    // 当前页
    currentChangeHandle (val) {
      this.pageIndex = val
      this.getDataList()
    },
    // 多选
    selectionChangeHandle (val) {
      this.dataListSelections = val
    },
    // 新增 / 修改
    addOrUpdateHandle (id) {
      this.addOrUpdateVisible = true
      this.$nextTick(() => {
        this.$refs.addOrUpdate.init(id)
      })
    },
    // 删除
    deleteHandle (id) {
      var ids = id ? [id] : this.dataListSelections.map(item => {
        return item.attrGroupId
      })
      this.$confirm(`确定对[id=${ids.join(',')}]进行[${id ? '删除' : '批量删除'}]操作?`, '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.$http({
          url: this.$http.adornUrl('/product/attrgroup/delete'),
          method: 'post',
          data: this.$http.adornData(ids, false)
        }).then(({data}) => {
          if (data && data.code === 0) {
            this.$message({
              message: '操作成功',
              type: 'success',
              duration: 1500,
              onClose: () => {
                this.getDataList()
              }
            })
          } else {
            this.$message.error(data.msg)
          }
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

<style>

</style>
