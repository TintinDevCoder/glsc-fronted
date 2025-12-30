<template>
  <div class="multi-upload-container">
    <!-- 上传按钮区域，固定大小 -->
    <el-upload
      :action="uploadAction"
      :before-upload="beforeAvatarUpload"
      :data="uploadData"
      :on-success="handleAvatarSuccess"
      :show-file-list="false"
      class="avatar-uploader"
      multiple
    >
      <i class="el-icon-plus avatar-uploader-icon"></i>
    </el-upload>
    
    <!-- 图片展示区域，独立显示 -->
    <div v-if="fileList.length" class="uploaded-images-container">
      <div
        v-for="(item, index) in fileList"
        :key="index"
        class="image-item"
      >
        <img
          :src="item.url"
          class="avatar"
        />
        <i class="el-icon-close delete-icon" @click="removeImage(index)"></i>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    value: {  // v-model 绑定的 prop
      type: Array,
      default: () => []
    },
    prefix: String
  },
  data () {
    return {
      fileList: this.value // 将传入的 URL 列表赋给 fileList
    }
  },
  watch: {
    // 监听内部 fileList 变化，同步到父组件
    fileList (newFileList) {
      this.$emit('input', newFileList) // 当 fileList 变化时，触发 input 事件更新父组件
    },
    // 监听外部 value 变化，同步到内部 fileList
    value: {
      handler (newVal) {
        this.fileList = newVal || []
      },
      immediate: true,
      deep: true
    }
  },
  methods: {
    // 上传成功回调
    handleAvatarSuccess (res, file) {
      const url = file.response.data.url // 获取新上传的 URL
      this.fileList.push({url}) // 将新 URL 添加到 fileList
      // 触发 input 事件，更新父组件
      this.$emit('input', this.fileList)
    },
    // 上传前验证
    beforeAvatarUpload (file) {
      const isLt2M = file.size / 1024 / 1024 < 2
      if (!isLt2M) {
        this.$message.error('上传头像图片大小不能超过 2MB!')
      }
      return isLt2M
    },
    // 删除图片
    removeImage (index) {
      this.fileList.splice(index, 1)
      // 触发 input 事件，更新父组件
      this.$emit('input', this.fileList)
    }
  },
  computed: {
    uploadData () {
      return {
        prefixName: this.prefix
      }
    },
    uploadAction () {
      return window.SITE_CONFIG.baseUrl + '/thirdparty/file/picture/upload'
    }
  }
}
</script>

<style>
/* 容器样式 */
.multi-upload-container {
  display: flex;
  flex-direction: column;
}

/* 上传按钮区域，固定大小 */
.avatar-uploader {
  display: inline-block;
}

.avatar-uploader .el-upload {
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  width: 178px;
  height: 178px;
  display: inline-block;
}

.avatar-uploader .el-upload:hover {
  border-color: #409EFF;
}

.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 178px;
  height: 178px;
  line-height: 178px;
  text-align: center;
  display: block;
}

/* 图片展示区域，独立显示 */
.uploaded-images-container {
  display: flex;
  flex-wrap: wrap;
  margin-top: 10px;
}

.uploaded-images-container .image-item {
  margin-right: 10px;
  margin-bottom: 10px;
}

.uploaded-images-container .image-item:last-child {
  margin-right: 0;
}

.image-item {
  position: relative;
  width: 178px;
  height: 178px;
  border: 1px solid #d9d9d9;
  border-radius: 6px;
  overflow: hidden;
}

.image-item:hover .delete-icon {
  display: block;
}

.avatar {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.delete-icon {
  position: absolute;
  top: 0;
  right: 0;
  background-color: rgba(0, 0, 0, 0.5);
  color: #fff;
  width: 20px;
  height: 20px;
  line-height: 20px;
  text-align: center;
  cursor: pointer;
  display: none;
  border-radius: 0 0 0 6px;
}

.delete-icon:hover {
  background-color: rgba(255, 0, 0, 0.7);
}
</style>
