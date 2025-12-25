<template>
  <div>
    <el-switch
      v-model="canDrop"
      active-text="开启拖拽"
      inactive-text="关闭拖拽">
    </el-switch>
    <el-button @click="batchSaveDrop">批量保存</el-button>
    <el-button type="danger" @click="remove(null, null)">批量删除</el-button>
    <el-tree
      :allow-drop="allowDrop"
      :data="menus"
      :default-expanded-keys="expandedKey"
      :draggable="canDrop"
      :expand-on-click-node="false"
      :props="defaultProps"
      node-key="catId"
      show-checkbox
      @node-drop="handleDrop"
      ref="menutree"
    >
    <span slot-scope="{ node, data }" class="custom-tree-node">
        <span>{{ node.label }}</span>
        <span>
          <el-button
            v-if="node.level <= 2"
            size="mini"
            type="text"
            @click="() => append(data)">
            Append
          </el-button>
          <el-button
            size="mini"
            type="text"
            @click="() => edit(data)">
            Edit
          </el-button>

          <el-button
            v-if="node.isLeaf == true"
            size="mini"
            type="text"
            @click="() => remove(node, data)">
            Delete
          </el-button>
        </span>
      </span>
    </el-tree>

    <el-dialog
      :title="dialogTitle"
      :visible.sync="dialogVisible"
      width="30%">
      <el-form :model="category">
        <el-form-item :label-width="formLabelWidth" label="分类名称">
          <el-input v-model="category.name" autocomplete="off"></el-input>
        </el-form-item>
        <el-form-item :label-width="formLabelWidth" label="图标">
<!--          <el-input v-model="category.icon" autocomplete="off"></el-input>-->
          <single-upload :url="category.icon" prefix="categoryicon" @url-uploaded="handleUploaded">
          </single-upload>
        </el-form-item>
        <el-form-item :label-width="formLabelWidth" label="计量单位">
          <el-input v-model="category.productUnit" autocomplete="off"></el-input>
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
    <el-button @click="dialogVisible = false">取 消</el-button>
    <el-button type="primary" @click="handleDialogAction">确 定</el-button>
  </span>
    </el-dialog>
  </div>
</template>

<script>
import SingleUpload from '@/components/upload/singleUpload.vue'
export default {
  components: {SingleUpload},
  data () {
    return {
      pCids: [],
      canDrop: false,
      formLabelWidth: '120px',
      maxLevel: 0,
      updateNodes: [],
      dialogTitle: '添加分类',
      dialogType: true,
      menus: [], // 菜单数据
      dialogVisible: false,
      defaultProps: {
        children: 'children', // 标注子节点
        label: 'name' // 标注显示的字段
      },
      expandedKey: [],
      category: {name: '', parentCid: 0, catLevel: 0, showStatus: 1, sort: 0, catId: null, icon: '', productUnit: ''}
    }
  },
  methods: {
    // 处理上传回调
    handleUploaded (url) {
      console.log('Received URL in parent:', url)
      // 在这里处理接收到的 logo，例如保存到状态或进行其他操作
      this.category.icon = url
    },
    // 批量保存拖拽修改
    batchSaveDrop () {
      this.canDrop = false
      this.$http({
        url: this.$http.adornUrl('/product/category/update/sort'),
        method: 'post',
        data: this.$http.adornData(this.updateNodes, false)
      }).then(({data}) => {
        if (data && data.code === 0) {
          this.$message({
            message: '菜单顺序修改成功',
            type: 'success',
            duration: 1500,
            onClose: () => {
              this.getDataList()
            }
          })
          console.log('菜单顺序修改成功')
        } else {
          this.$message.error(data.msg)
          console.log('菜单顺序修改失败')
        }
        // 刷新菜单
        this.flush()
        this.expandedKey = this.pCids
        this.pCids = []
      })
    },
    // 拖拽节点放下
    handleDrop (draggingNode, dropNode, dropType, ev) {
      console.log('handleDrop：', draggingNode, dropNode, dropType)
      // 获取最新位置父节点的id
      let parentId = 0
      let siblings = null
      if (dropType === 'inner') {
        parentId = dropNode.data.catId
        siblings = dropNode.childNodes
      } else {
        parentId = dropNode.parent.data.catId === undefined ? 0 : dropNode.parent.data.catId
        siblings = dropNode.parent.childNodes
      }
      this.pCids.push(parentId)
      // 当前拖拽结点的最新顺序
      for (let i = 0; i < siblings.length; i++) {
        if (siblings[i].data.catId === draggingNode.data.catId) {
          // 当前拖拽节点的最新层级
          let catLevel = draggingNode.level
          if (siblings[i].level !== draggingNode.level) {
            // 修改层级
            catLevel = siblings[i].level
            // 修改当前节点子节点的层级
            console.log('siblings[i]', siblings[i])
            this.updateChildNodeLevel(siblings[i])
          }
          this.updateNodes.push({catId: siblings[i].data.catId, sort: i, parentCid: parentId, catLevel: catLevel})
        } else {
          this.updateNodes.push({catId: siblings[i].data.catId, sort: i})
        }
      }
      console.log('updateNodes：', this.updateNodes)
    },
    // 递归更新子节点的层级
    updateChildNodeLevel (node) {
      if (node.childNodes.length > 0) {
        for (let i = 0; i < node.childNodes.length; i++) {
          var Node = node.childNodes[i].data
          this.updateNodes.push({catId: Node.catId, catLevel: node.childNodes[i].level})
          this.updateChildNodeLevel(node.childNodes[i])
        }
      }
    },
    // 递归计算节点的最大深度
    levelcountNodeLevel (node) {
      // 找到所有子节点，求出最大深度
      if (node.childNodes != null && node.childNodes.length > 0) {
        for (let i = 0; i < node.childNodes.length; i++) {
          if (node.childNodes[i].level > this.maxLevel) {
            this.maxLevel = node.childNodes[i].level
          }
          this.levelcountNodeLevel(node.childNodes[i])
        }
      }
    },
    // 判断是否允许拖拽放下
    allowDrop (draggingNode, dropNode, type) {
      this.maxLevel = draggingNode.level // 重置最大深度
      // 判断被拖动的当前节点和目标节点的级别总层数不能大于3
      this.levelcountNodeLevel(draggingNode)
      let deep = Math.abs(this.maxLevel - draggingNode.level) + 1 // 计算拖动节点的深度
      if (type === 'inner') {
        return deep + dropNode.level <= 3 // 放在目标节点里面
      } else {
        return deep + dropNode.parent.level <= 3 // 放在目标节点前
      }
    },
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
    // 添加子节点
    append (data) {
      console.log('append', data)
      this.dialogVisible = true
      this.category.parentCid = data.catId
      this.category.catLevel = data.catLevel * 1 + 1
      this.dialogType = true
      this.dialogTitle = '添加分类'
    },
    // 编辑节点
    edit (data) {
      console.log('editcategory', data)
      this.dialogVisible = true
      this.dialogTitle = '编辑分类'
      this.dialogType = false
      // 回显数据
      this.$http({
        url: this.$http.adornUrl(`/product/category/info/${data.catId}`),
        method: 'get',
        data: this.$http.adornParams({})
      }).then(({data}) => {
        console.log('回显数据', data)
        this.category.name = data.category.name
        this.category.catId = data.category.catId
        this.category.icon = data.category.icon
        this.category.productUnit = data.category.productUnit
        this.category.catLevel = data.category.catLevel * 1
        this.category.parentCid = data.category.parentCid
        this.category.showStatus = data.category.showStatus
        this.category.sort = data.category.sort
      })
    },
    // 删除单个节点
    remove (node, data) {
      console.log(node, data)
      let isBatch = (node == null && data == null)
      var ids = []
      var names = []
      var pid = []
      if (!isBatch) {
        // 单个删除
        ids = [data.catId]
        names = [data.name]
        pid = [node.parent.data.catId]
      } else {
        // 批量删除
        let checkedNodes = this.$refs.menutree.getCheckedNodes()
        for (let i = 0; i < checkedNodes.length; i++) {
          ids.push(checkedNodes[i].catId)
          names.push(checkedNodes[i].name)
          pid.push(checkedNodes[i].parentCid)
        }
      }
      this.$confirm(`确定对[${names.join(',')}]进行[${names ? '删除' : '批量删除'}]操作?`, '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(() => {
        this.$http({
          url: this.$http.adornUrl('/product/category/delete'),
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
            console.log('删除成功')
            this.flush(pid) // 刷新菜单并保持所有删除节点的父节点展开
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
    },
    // 确认添加或编辑分类
    handleDialogAction () {
      if (this.dialogType) {
        this.addCategory()
      } else {
        this.editCategory()
      }
    },
    // 添加分类
    addCategory () {
      console.log(this.category)
      this.dialogVisible = false
      this.$http({
        url: this.$http.adornUrl('/product/category/save'),
        method: 'post',
        data: this.$http.adornData(this.category, false)
      }).then(({data}) => {
        if (data && data.code === 0) {
          this.$message({
            message: '添加成功',
            type: 'success',
            duration: 1500,
            onClose: () => {
              this.getDataList()
            }
          })
          console.log('添加成功')
        } else {
          this.$message.error(data.msg)
          console.log('添加失败')
        }
        this.flush([this.category.parentCid])
      })
    },
    // 编辑分类
    editCategory () {
      console.log('editcategory', this.category)
      // 封装数据
      var {catId, name, icon, productUnit} = this.category
      var data = {catId, name, icon, productUnit}
      this.dialogVisible = false
      this.$http({
        url: this.$http.adornUrl('/product/category/update'),
        method: 'post',
        data: this.$http.adornData(data, false)
      }).then(({data}) => {
        if (data && data.code === 0) {
          this.$message({
            message: '修改成功',
            type: 'success',
            duration: 1500,
            onClose: () => {
              this.getDataList()
            }
          })
          console.log('修改成功')
        } else {
          this.$message.error(data.msg)
          console.log('修改失败')
        }
        this.flush([this.category.parentCid])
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
    }
  },
  created () {
    this.getMenus()
  }
}
</script>
<style>
.custom-tree-node {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 14px;
  padding-right: 8px;
}
</style>
