<template>
  <div class="min-h-screen grid place-items-center bg-gray-900 p-6">
    <div class="w-full max-w-6xl px-8 py-6 bg-white rounded-xl shadow-xl">
      <h2 class="text-3xl font-bold mb-6 text-center text-gray-800">
        Danh Sách Người Dùng
      </h2>

      <!-- Bảng người dùng -->
      <a-table
        :columns="columns"
        :data-source="userData"
        :loading="loading"
        :pagination="{ pageSize: 5 }"
        bordered
      />

      <!-- Nút thao tác -->
      <div class="flex justify-end mt-6 space-x-2">
        <a-button type="default" @click="goToVercel">Khám phá ngay</a-button>
        <a-button type="primary" @click="exportPDF">
          <template #icon><i class="fa-solid fa-file-pdf"></i></template>
          Xuất PDF
        </a-button>
      </div>
    </div>

    <!-- Modal chỉnh sửa -->
    <a-modal
      v-model:open="isEditOpen"
      title="Chỉnh sửa người dùng"
      @ok="handleUpdate"
      ok-text="Cập nhật"
      cancel-text="Hủy"
    >
      <a-form layout="vertical">
        <a-form-item label="Họ tên">
          <a-input v-model:value="editUser.fullName" />
        </a-form-item>
        <a-form-item label="Email">
          <a-input v-model:value="editUser.email" disabled />
        </a-form-item>
        <a-form-item label="Số điện thoại">
          <a-input v-model:value="editUser.phone" />
        </a-form-item>
        <a-form-item label="Vai trò">
          <a-select v-model:value="editUser.role">
            <a-select-option value="USER">USER</a-select-option>
            <a-select-option value="ADMIN">ADMIN</a-select-option>
          </a-select>
        </a-form-item>

        <a-form-item label="Ảnh đại diện">
          <a-upload
            name="avatar"
            list-type="picture-card"
            :show-upload-list="false"
            :before-upload="beforeUpload"
          >
            <img
              v-if="editUser.avatar"
              :src="editUser.avatar"
              alt="avatar"
              style="width: 100px; height: 100px; border-radius: 50%"
            />
            <div v-else>
              <plus-outlined />
              <div style="margin-top: 8px">Upload</div>
            </div>
          </a-upload>
        </a-form-item>
      </a-form>
    </a-modal>
  </div>
</template>

<script setup>
import { ref, onMounted, h } from "vue";
import { Tag, message, Modal } from "ant-design-vue";
import { EditOutlined, DeleteOutlined, PlusOutlined } from "@ant-design/icons-vue";
import axios from "axios";
import jsPDF from "jspdf";
import "jspdf-autotable";
import "@fontsource/roboto"; 

const userData = ref([]);
const loading = ref(false);
const isEditOpen = ref(false);
const editUser = ref({});

onMounted(() => {
  fetchUsers();
});

// ✅ Lấy danh sách user
async function fetchUsers() {
  try {
    loading.value = true;
    const token = localStorage.getItem("access_token");
    if (!token) {
      message.error("Bạn chưa đăng nhập!");
      return;
    }

    jsPDF.API.events.push([
      "addFonts",
      function () {
        this.addFileToVFS("Roboto-Regular.ttf", Roboto);
        this.addFont("Roboto-Regular.ttf", "Roboto", "normal");
      },
    ]);

    const res = await axios.get("http://localhost:8080/api/v1/user", {
      headers: { Authorization: `Bearer ${token}` },
    });

    const avatarMap = JSON.parse(localStorage.getItem("user_avatars") || "{}");

    if (res.data && Array.isArray(res.data.data)) {
      userData.value = res.data.data.map((user, index) => ({
        key: user._id || index,
        id: user._id,
        fullName: user.fullName || "Không có tên",
        email: user.email || "Không có email",
        phone: user.phone || "Không có số",
        role: user.role || "USER",
        avatar: avatarMap[user._id] || "",
        isActive: user.isActive ? "Hoạt động" : "Không hoạt động",
      }));
    }
  } catch (error) {
    console.error("❌ Lỗi khi lấy danh sách user:", error);
    message.error("Không thể kết nối tới máy chủ");
  } finally {
    loading.value = false;
  }
}

// ✅ Khi bấm nút chỉnh sửa
function handleEdit(record) {
  editUser.value = { ...record };
  isEditOpen.value = true;
}

// ✅ Upload avatar tạm thời (base64)
function beforeUpload(file) {
  const reader = new FileReader();
  reader.onload = (e) => {
    editUser.value.avatar = e.target.result;
    const avatarMap = JSON.parse(localStorage.getItem("user_avatars") || "{}");
    avatarMap[editUser.value.id] = e.target.result;
    localStorage.setItem("user_avatars", JSON.stringify(avatarMap));
    const target = userData.value.find((u) => u.id === editUser.value.id);
    if (target) target.avatar = e.target.result;
  };
  reader.readAsDataURL(file);
  return false;
}

// ✅ Cập nhật người dùng
async function handleUpdate() {
  try {
    const token = localStorage.getItem("access_token");
    const payload = {
      _id: editUser.value.id,
      fullName: editUser.value.fullName,
      phone: editUser.value.phone,
      role: editUser.value.role,
    };

    const res = await axios.put("http://localhost:8080/api/v1/user", payload, {
      headers: { Authorization: `Bearer ${token}` },
    });

    if (res.status === 200 && res.data?.data?.modifiedCount >= 1) {
      message.success("Cập nhật người dùng thành công!");
      isEditOpen.value = false;
      fetchUsers();
    } else {
      message.warning("Không có thay đổi nào được ghi nhận.");
    }
  } catch (error) {
    console.error("❌ Lỗi cập nhật:", error);
    message.error("Không thể cập nhật người dùng!");
  }
}

// ✅ Xóa người dùng
function handleDelete(record) {
  Modal.confirm({
    title: "Xóa người dùng",
    content: `Bạn có chắc chắn muốn xóa ${record.fullName}?`,
    okText: "Xóa",
    cancelText: "Hủy",
    async onOk() {
      try {
        const token = localStorage.getItem("access_token");
        await axios.delete(`http://localhost:8080/api/v1/user/${record.id}`, {
          headers: { Authorization: `Bearer ${token}` },
        });
        message.success("Xóa người dùng thành công!");
        fetchUsers();
      } catch (error) {
        console.error("❌ Lỗi xóa:", error);
        message.error("Không thể xóa người dùng!");
      }
    },
  });
}

// ✅ Mở trang vercel
function goToVercel() {
  window.open("https://phone-project-theta.vercel.app/", "_blank");
}

// ✅ Xuất file PDF toàn bộ danh sách (có ảnh, hỗ trợ tiếng Việt)
function exportPDF() {
  if (!userData.value.length) {
    message.warning("Không có dữ liệu để xuất PDF!");
    return;
  }

  const doc = new jsPDF();
  doc.setFont("Roboto", "normal");
  doc.setFontSize(18);
  doc.text("Danh Sách Người Dùng", 70, 15);

  let y = 30;
  userData.value.forEach((u, index) => {
    doc.setFontSize(12);
    doc.text(`Họ tên: ${u.fullName}`, 20, y);
    doc.text(`Email: ${u.email}`, 20, y + 8);
    doc.text(`Số điện thoại: ${u.phone}`, 20, y + 16);
    doc.text(`Vai trò: ${u.role}`, 20, y + 24);
    doc.text(`Trạng thái: ${u.isActive}`, 20, y + 32);

    if (u.avatar) {
      try {
        doc.addImage(u.avatar, "JPEG", 150, y, 30, 30);
      } catch {
        // tránh lỗi ảnh hỏng
      }
    }

    y += 45;
    if (y > 270) {
      doc.addPage();
      y = 20;
    }
  });

  doc.save("DanhSachNguoiDung.pdf");
  message.success("Xuất file PDF thành công!");
}

// ✅ Xuất file PDF cho từng user
function exportUserPDF(record) {
  if (!record) {
    message.warning("Không có người dùng được chọn!");
    return;
  }

  const doc = new jsPDF();
  doc.setFont("Roboto", "normal");
  doc.setFontSize(18);
  doc.text(`Thông Tin Người Dùng: ${record.fullName}`, 20, 20);

  doc.setFontSize(12);
  doc.text(`Email: ${record.email}`, 20, 30);
  doc.text(`Số điện thoại: ${record.phone}`, 20, 40);
  doc.text(`Vai trò: ${record.role}`, 20, 50);
  doc.text(`Trạng thái: ${record.isActive}`, 20, 60);

  if (record.avatar) {
    try {
      doc.addImage(record.avatar, "JPEG", 150, 20, 40, 40);
    } catch {}
  }

  const fileName = record.fullName.replace(/\s+/g, "_").toLowerCase() || "user_info";
  doc.save(`${fileName}.pdf`);
  message.success(`Xuất PDF cho ${record.fullName} thành công!`);
}

// ✅ Cấu hình bảng
const columns = [
  { title: "ID", dataIndex: "id", key: "id" },
  { title: "Họ tên", dataIndex: "fullName", key: "fullName" },
  { title: "Email", dataIndex: "email", key: "email" },
  { title: "Số điện thoại", dataIndex: "phone", key: "phone" },
  {
    title: "Ảnh đại diện",
    key: "avatar",
    dataIndex: "avatar",
    customRender: ({ record }) =>
      record.avatar
        ? h("img", {
            src: record.avatar,
            style: "width:40px;height:40px;border-radius:50%",
          })
        : "Không có",
  },
  {
    title: "Vai trò",
    key: "role",
    dataIndex: "role",
    customRender: ({ record }) =>
      h(Tag, { color: record.role === "ADMIN" ? "red" : "blue" }, () =>
        record.role.toUpperCase()
      ),
  },
  { title: "Trạng thái", dataIndex: "isActive", key: "isActive" },
  {
    title: "Hành động",
    key: "action",
    customRender: ({ record }) =>
      h("div", { class: "flex space-x-3" }, [
        h(EditOutlined, {
          style: "color:blue;cursor:pointer;font-size:18px",
          onClick: () => handleEdit(record),
        }),
        h(DeleteOutlined, {
          style: "color:red;cursor:pointer;font-size:18px",
          onClick: () => handleDelete(record),
        }),
        h(
          "a-button",
          {
            type: "primary",
            size: "small",
            icon: h("i", { class: "fa-solid fa-file-pdf" }),
            onClick: () => exportUserPDF(record),
          },
          "Xuất PDF"
        ),
      ]),
  },
];
</script>

<style scoped>
.ant-modal-body {
  max-height: 70vh;
  overflow-y: auto;
}
</style>
