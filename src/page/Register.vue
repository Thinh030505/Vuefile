<template>
  <div class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <!-- Video nền -->
    <video
      autoplay
      muted
      loop
      playsinline
      class="absolute inset-0 w-full h-full object-cover"
    >
      <source
        src="https://gw.alipayobjects.com/v/huamei_gcee1x/afts/video/jXRBRK_VAwoAAAAAAAAAAAAAK4eUAQBr"
        type="video/mp4"
      />
    </video>

    <!-- Form đăng ký -->
    <div class="relative w-[400px] p-6 rounded-lg bg-transparent z-10">
      <h2 class="text-center text-[30px] font-semibold mb-4 text-white">Đăng Ký</h2>
      <a-form :model="form" :rules="rules" @finish="onFinish">
        <a-form-item name="fullName">
          <a-input v-model:value="form.fullName" placeholder="Họ tên" />
        </a-form-item>
        <a-form-item name="email">
          <a-input v-model:value="form.email" placeholder="Email" />
        </a-form-item>
        <a-form-item name="password">
          <a-input-password v-model:value="form.password" placeholder="Mật khẩu" />
        </a-form-item>
        <a-form-item name="phone">
          <a-input v-model:value="form.phone" placeholder="Số điện thoại" />
        </a-form-item>
        <a-button type="primary" html-type="submit" block :loading="loading">
          Đăng Ký
        </a-button>
      </a-form>
      <div class="text-center mt-4">
        <router-link to="/" class="text-blue-500 hover:underline">
          Đã có tài khoản? Đăng nhập
        </router-link>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import { message } from 'ant-design-vue'
import axios from 'axios'

const router = useRouter()
const loading = ref(false)

const form = reactive({
  fullName: '',
  email: '',
  password: '',
  phone: ''
})

const rules = {
  fullName: [{ required: true, message: 'Vui lòng nhập họ tên' }],
  email: [
    { required: true, message: 'Vui lòng nhập email' },
    { type: 'email', message: 'Email không hợp lệ' }
  ],
  password: [{ required: true, message: 'Vui lòng nhập mật khẩu' }],
  phone: [{ required: true, message: 'Vui lòng nhập số điện thoại' }]
}

const onFinish = async () => {
  loading.value = true
  try {
    const response = await axios.post('http://localhost:8080/api/v1/user/register', {
      fullName: form.fullName,
      email: form.email,
      password: form.password,
      phone: form.phone
    })

    const user = response.data?.user || {
      fullName: form.fullName,
      email: form.email,
      phone: form.phone
    }

    // ✅ Lưu thông tin user vào localStorage
    localStorage.setItem('current_user', JSON.stringify(user))

    message.success('Đăng ký thành công')
    router.push('/')
  } catch (error) {
    console.error("❌ Lỗi đăng ký:", error)
    if (error.response?.data?.message) {
      message.error(error.response.data.message)
    } else {
      message.error('Đăng ký thất bại')
    }
  } finally {
    loading.value = false
  }
}
</script>
