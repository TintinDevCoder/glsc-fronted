<template>
  <el-dialog
    :close-on-click-modal="false"
    :title="!dataForm.attrGroupId ? '新增' : '修改'"
    :visible.sync="visible"
    @closed="flush">
    <el-form ref="dataForm" :model="dataForm" :rules="dataRule" label-width="90px"
             @keyup.enter.native="dataFormSubmit()">
      <el-form-item label="组名" prop="attrGroupName">
        <el-input v-model="dataForm.attrGroupName" placeholder="组名"></el-input>
      </el-form-item>
      <el-form-item label="排序" prop="sort">
        <el-input v-model="dataForm.sort" placeholder="排序"></el-input>
      </el-form-item>
      <el-form-item label="描述" prop="descript">
        <el-input v-model="dataForm.descript" placeholder="描述"></el-input>
      </el-form-item>
      <el-form-item label="组图标" prop="icon">
        <!--      <el-input v-model="dataForm.icon" placeholder="组图标"></el-input>-->
        <single-upload :url="dataForm.icon" prefix="groupicon" @url-uploaded="handleUploaded">
        </single-upload>
      </el-form-item>
      <el-form-item label="所属分类" prop="catelogId">
        <!--        <el-input v-model="dataForm.catelogId" placeholder="所属分类id"></el-input>-->
<!--        <div class="block">
          <el-cascader
            filterable
            v-model="dataForm.catelogIds"
            :options="options"
            :props="defaultProps"
            :show-all-levels="false"></el-cascader>
        </div>-->
        <category-cascader :catelogPath.sync="dataForm.catelogIds"></category-cascader>
      </el-form-item>
    </el-form>
    <span slot="footer" class="dialog-footer">
      <el-button @click="flush()">取消</el-button>
      <el-button type="primary" @click="dataFormSubmit()">确定</el-button>
    </span>
  </el-dialog>
</template>

<script>
import SingleUpload from '@/components/upload/singleUpload.vue'
import CategoryCascader from '../common/category-cascader'
export default {
  components: {SingleUpload, CategoryCascader},
  data () {
    return {
      defaultProps: {
        children: 'children',
        value: 'catId',
        label: 'name'
      },
      options: [],
      visible: false,
      dataForm: {
        attrGroupId: 0,
        attrGroupName: '',
        sort: '',
        descript: '',
        icon: '',
        catelogId: 0,
        catelogIds: []
      },
      dataRule: {
        attrGroupName: [
          {required: true, message: '组名不能为空', trigger: 'blur'}
        ],
        sort: [
          {required: true, message: '排序不能为空', trigger: 'blur'}
        ],
        descript: [
          {required: true, message: '描述不能为空', trigger: 'blur'}
        ],
        icon: [
          {required: true, message: '组图标不能为空', trigger: 'blur'}
        ],
        catelogId: [
          {required: true, message: '所属分类id不能为空', trigger: 'blur'}
        ]
      }
    }
  },
  methods: {
    // 处理上传回调
    handleUploaded (url) {
      console.log('Received URL in parent:', url)
      // 在这里处理接收到的 logo，例如保存到状态或进行其他操作
      this.dataForm.icon = url
    },
    init (id) {
      this.dataForm.attrGroupId = id || 0
      this.visible = true
      this.$nextTick(() => {
        this.$refs['dataForm'].resetFields()
        if (this.dataForm.attrGroupId) {
          this.$http({
            url: this.$http.adornUrl(`/product/attrgroup/info/${this.dataForm.attrGroupId}`),
            method: 'get',
            params: this.$http.adornParams()
          }).then(({data}) => {
            if (data && data.code === 0) {
              this.dataForm.attrGroupName = data.attrGroup.attrGroupName
              this.dataForm.sort = data.attrGroup.sort
              this.dataForm.descript = data.attrGroup.descript
              this.dataForm.icon = data.attrGroup.icon
              this.dataForm.catelogId = data.attrGroup.catelogId
              this.findCategoryPath(this.options, this.dataForm.catelogId)
              // 反转数组顺序
              this.dataForm.catelogIds = this.dataForm.catelogIds.reverse()
              console.log('dataForm.catelogIds', this.dataForm.catelogIds)
            }
          })
        }
      })
    },
    // 递归查找整条分类路径
    findCategoryPath (options, targetId) {
      if (options == null) return false

      // 检查是否是数组，如果是数组则遍历每一个子节点
      const isArray = Array.isArray(options)
      const nodes = isArray ? options : [options]

      for (let i = 0; i < nodes.length; i++) {
        const node = nodes[i]

        // 检查当前节点的 ID
        if (node.catId === targetId) {
          this.dataForm.catelogIds.push(node.catId)
          return true
        }

        // 如果当前节点有子节点，进行递归查找
        if (node.children != null && this.findCategoryPath(node.children, targetId)) {
          this.dataForm.catelogIds.push(node.catId)
          return true
        }
      }

      return false // 如果未找到目标 ID，返回 false
    },
    // 表单提交
    dataFormSubmit () {
      this.$refs['dataForm'].validate((valid) => {
        if (valid) {
          this.$http({
            url: this.$http.adornUrl(`/product/attrgroup/${!this.dataForm.attrGroupId ? 'save' : 'update'}`),
            method: 'post',
            data: this.$http.adornData({
              'attrGroupId': this.dataForm.attrGroupId || undefined,
              'attrGroupName': this.dataForm.attrGroupName,
              'sort': this.dataForm.sort,
              'descript': this.dataForm.descript,
              'icon': this.dataForm.icon,
              'catelogId': this.dataForm.catelogIds[this.dataForm.catelogIds.length - 1]
            })
          }).then(({data}) => {
            if (data && data.code === 0) {
              this.$message({
                message: '操作成功',
                type: 'success',
                duration: 1500,
                onClose: () => {
                  this.$emit('refreshDataList')
                }
              })
            } else {
              this.$message.error(data.msg)
            }
          })
        }
      })
      this.flush()
    },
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
      this.dataForm.catelogIds = []
      this.visible = false
    }
  },
  created () {
    this.getCategoryList()
  }
}
</script>
