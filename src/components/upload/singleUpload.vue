<template>
  <el-upload
    :action="uploadAction"
    :before-upload="beforeAvatarUpload"
    :data="uploadData"
    :on-success="handleAvatarSuccess"
    :show-file-list="false"
    class="avatar-uploader">
    <img v-if="url" :src="url" class="avatar">
    <i v-else class="el-icon-plus avatar-uploader-icon"></i>
  </el-upload>
</template>

<script>
export default {
  props: {
    url: String,
    prefix: String
  },
  data () {
    return {}
  },
  methods: {
    handleAvatarSuccess (res, file) {
      const Url = file.response.data.url // 获取新上传的 URL
      this.url = Url // 更新 localValue
      this.$emit('url-uploaded', Url) // 触发 input 事件，更新父组件
    },
    beforeAvatarUpload (file) {
      const isLt2M = file.size / 1024 / 1024 < 2
      if (!isLt2M) {
        this.$message.error('上传头像图片大小不能超过 2MB!')
      }
      return isLt2M
    }
  },
  computed: {
    uploadData () {
      return {
        fileUrl: this.url,
        prefixName: this.prefix
      }
    },
    uploadAction () {
      return window.SITE_CONFIG.baseUrl + '/thirdparty/file/picture/upload'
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
.avatar-uploader .el-upload {
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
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
}

.avatar {
  width: 178px;
  height: 178px;
  display: block;
}
</style>
