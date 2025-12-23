<template>
  <el-upload
    :before-upload="beforeAvatarUpload"
    :data="uploadData"
    :on-success="handleAvatarSuccess"
    :show-file-list="false"
    :action="uploadAction"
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

<style scoped lang="scss">

</style>
