# 📊 BÁO CÁO PHÂN CÔNG NHIỆM VỤ & TIẾN ĐỘ PHÁT TRIỂN HỆ THỐNG
## DỰ ÁN: WEBSITE HỖ TRỢ THỰC HÀNH GIAO TIẾP TIẾNG ANH TRỰC TUYẾN (ỨNG DỤNG LEATAL)

> **ĐƠN VỊ:** ĐẠI HỌC ĐÀ NẴNG — TRƯỜNG ĐẠI HỌC SƯ PHẠM — KHOA TOÁN - TIN  
> **HỌC PHẦN:** THIẾT KẾ LẬP TRÌNH WEB  
> **GIẢNG VIÊN HƯỚNG DẪN:** TS. Đặng Hùng Vĩ  
> **NHÓM SINH VIÊN THỰC HIỆN:** Nhóm CTRL C (Lớp 24SPT & 24CNTT)  
> **MỐC THỜI GIAN THỰC HIỆN:** 02/12/2026 – 22/12/2026  

---

## PHẦN 1: PHÂN CÔNG NHIỆM VỤ CHI TIẾT 4 THÀNH VIÊN
### (Phủ kín 100% 70/70 Mô Đun IPO & 18/18 Luồng Dữ Liệu DF-01 đến DF-18)

### 1.1. Bảng Tổng Hợp Phân Công Trách Nhiệm

| STT | Thành Viên | MSSV – Lớp | Vai Trò Chính | Số Lượng & Mã Mô Đun IPO | Luồng Dữ Liệu | Nhánh Tính Năng (PR) & Thư Mục Đóng Góp |
|:---:|:---|:---|:---|:---:|:---:|:---|
| **1** | **Nguyễn Xuân Lợi** | `3120124015` – 24SPT | **Trưởng nhóm & Kiến trúc sư trưởng (Core & Admin)** | **27 mô đun:**<br>`TK-01-01` đến `TK-06-01` (17)<br>`PQ-00-01` đến `PQ-04-04` (10) | `DF-01`, `DF-02`, `DF-03`, `DF-16`, `DF-17` | `feature/loi-core-auth-admin`<br>• `core/` & `templates/base_*.html`<br>• `modules/account/`, `modules/admin_rbac/` |
| **2** | **Nguyễn Tấn Tài** | `3120124026` – 24SPT | **Phát triển Ghép cặp & Mạng xã hội** | **11 mô đun:**<br>`KN-01-01` đến `KN-05-01` (11) | `DF-04`, `DF-05`, `DF-09` | `feature/tantai-matching-social`<br>• `modules/matching_social/`<br>• Thuật toán Matching & Chat 1-1 |
| **3** | **Nguyễn Lê Hữu Chinh** | `3120224019` – 24CNTT | **Phát triển WebRTC & Phân tích Thống kê** | **14 mô đun:**<br>`TT-01-01` đến `TT-03-03` (9)<br>`TKE-01-01` đến `TKE-04-01` (5) | `DF-06`, `DF-07`, `DF-08`, `DF-18` | `feature/chinh-call-analytics`<br>• `modules/live_call/`<br>• `modules/analytics/` |
| **4** | **Bùi Trọng Tuấn Tài** | `3120124025` – 24SPT | **An toàn người dùng, Kiểm duyệt & Hỗ trợ** | **18 mô đun:**<br>`BV-01-01` đến `BV-05-01` (6)<br>`KD-01-01` đến `KD-07-01` (8)<br>`HT-01-01` đến `HT-04-01` (4) | `DF-10`, `DF-11`, `DF-12`, `DF-13`, `DF-14`, `DF-15` | `feature/tuantai-safety-mod`<br>• `modules/safety_support/`<br>• `modules/moderation/`, `modules/support_desk/` |

> 🎯 **DÒNG TỔNG KẾT ĐỐI CHIẾU NGHIỆP VỤ:**  
> **Tổng cộng: 27 + 11 + 14 + 18 = 70/70 mô đun IPO & 18/18 luồng dữ liệu chính (DF-01 – DF-18).**  
> *Cam kết: Phủ kín 100% chức năng Mục 4, phân tách thư mục độc lập theo mô hình Python MVC, không chồng chéo trách nhiệm.*

---

### 1.2. Mô Tả Chi Tiết Nhiệm Vụ & Sản Phẩm Đóng Góp Của Từng Thành Viên

#### 1. Nguyễn Xuân Lợi (`3120124015`) — Trưởng Nhóm & Kiến Trúc Sư Trưởng
- **Phạm vi phụ trách:** Dựng khung kiến trúc Python MVC (Flask/Django Blueprints), cấu hình kết nối Microsoft SQL Server (`pyodbc` + `SQLAlchemy`), khởi tạo 47 bảng CSDL từ Mục 6, xây dựng `BaseModel`, middleware phân quyền RBAC và layout giao diện gốc.
- **Mô đun IPO trực tiếp phát triển (27/70 mô đun):**
  - Nhóm Tài khoản & Hồ sơ (`TK-01` đến `TK-06`): Đăng ký đủ 18 tuổi, xác minh OTP email, đăng nhập/liên kết Google OAuth2, đồng ý điều khoản, hồ sơ bắt buộc, chủ đề quan tâm, ảnh đại diện, phiên đăng nhập duy nhất, quên/đổi mật khẩu, quyền riêng tư, ngôn ngữ Vi/En, chờ xóa 90 ngày/khôi phục và lịch sử luyện tập.
  - Nhóm Quản trị phân quyền (`PQ-00` đến `PQ-04`): Cổng Admin Portal, quản lý tài khoản Admin, ma trận phân công quyền, nhật ký kiểm toán bất biến (Audit Log), quản trị danh mục, từ khóa cấm, tham số hệ thống và phiên bản điều khoản.
- **Luồng dữ liệu phụ trách (5 luồng):** `DF-01`, `DF-02`, `DF-03`, `DF-16`, `DF-17`.
- **Quản trị mã nguồn:** Quản lý nhánh `main` và `develop`, Review và Merge toàn bộ Pull Request từ các thành viên.

#### 2. Nguyễn Tấn Tài (`3120124026`) — Phát Triển Ghép Cặp & Mạng Xã Hội
- **Phạm vi phụ trách:** Xây dựng toàn bộ phân hệ Kết nối người học, cơ chế hàng chờ ghép cặp (Matching Queue) và hệ thống tương tác bạn bè.
- **Mô đun IPO trực tiếp phát triển (11/70 mô đun):**
  - `KN-01-01`, `KN-01-02`: Thiết lập tiêu chí lọc đối tác, kiểm tra và xem trước Camera/Microphone.
  - `KN-02-01`, `KN-02-02`, `KN-02-03`: Vào/hủy hàng chờ, đề xuất mở rộng tiêu chí sau 60 giây, lọc loại trừ (chặn/vừa Next 30 phút), chấm điểm tương thích 2 chiều và tự động tạo phiên gọi.
  - `KN-03-01` đến `KN-03-03`: Gửi, chấp nhận, từ chối, thu hồi lời mời kết bạn; danh sách bạn bè và hủy kết bạn.
  - `KN-04-01`, `KN-04-02`, `KN-05-01`: Nhắn tin 1-1 (văn bản, cảm xúc, tệp hợp lệ), trạng thái đã xem, tải phân trang và tìm kiếm người học.
- **Luồng dữ liệu phụ trách (3 luồng):** `DF-04`, `DF-05`, `DF-09`.

#### 3. Nguyễn Lê Hữu Chinh (`3120224019`) — Phát Triển WebRTC & Phân Tích Thống Kê
- **Phạm vi phụ trách:** Xây dựng phòng gọi Video/Audio thời gian thực và hệ thống Dashboard tổng hợp số liệu vận hành cho Phân tích viên.
- **Mô đun IPO trực tiếp phát triển (14/70 mô đun):**
  - Nhóm Kết nối trực tuyến (`TT-01` đến `TT-03`): Truyền phát WebRTC, hiển thị hồ sơ & câu hỏi mở đầu (Ice-breaker), nút Next & thẻ hậu cuộc gọi 60s, tự kết nối lại 15s, gọi trực tiếp bạn bè (chuông 30s), bật/tắt Mic/Cam & hiệu ứng nền, chia sẻ màn hình, chat tạm (bộ đệm 50 tin/72h) và kết thúc cuộc gọi.
  - Nhóm Thống kê hệ thống (`TKE-01` đến `TKE-04`): Tăng trưởng & cơ cấu nhân khẩu học, hiệu suất ghép cặp & thời lượng phiên, hành vi rời phiên & mức dùng tính năng, tỷ lệ ngừng hoạt động (Churn Rate) và phễu xóa/khôi phục tài khoản 90 ngày.
- **Luồng dữ liệu phụ trách (4 luồng):** `DF-06`, `DF-07`, `DF-08`, `DF-18`.

#### 4. Bùi Trọng Tuấn Tài (`3120124025`) — An Toàn Người Dùng, Kiểm Duyệt & Hỗ Trợ
- **Phạm vi phụ trách:** Xây dựng cơ chế bảo vệ cộng đồng, quy trình kiểm duyệt vi phạm, giải quyết khiếu nại độc lập và trung tâm hỗ trợ/FAQ.
- **Mô đun IPO trực tiếp phát triển (18/70 mô đun):**
  - Nhóm Bảo vệ & Hỗ trợ (`BV-01` đến `BV-05`): Gửi/theo dõi báo cáo (không ngắt gọi, trích xuất bằng chứng SHA-256), chặn/bỏ chặn (tự Next nếu đang gọi ghép), thông báo thời gian thực, gửi phiếu hỗ trợ/khiếu nại và tra cứu FAQ.
  - Nhóm Kiểm duyệt (`KD-01` đến `KD-07`): Giám sát hạn chế ghép 24h, hàng chờ kiểm duyệt 24h, kiểm tra bằng chứng, áp dụng chế tài (khóa vĩnh viễn cần 2 người xác nhận), mở khóa, xét khiếu nại độc lập, Audit Log bất biến và thống kê kiểm duyệt.
  - Nhóm Xử lý hỗ trợ (`HT-01` đến `HT-04`): Hàng chờ phiếu hỗ trợ, phản hồi & chuyển tiếp khiếu nại sang Kiểm duyệt, thống kê hỗ trợ và quản lý bài viết FAQ.
- **Luồng dữ liệu phụ trách (6 luồng):** `DF-10`, `DF-11`, `DF-12`, `DF-13`, `DF-14`, `DF-15`.

---

## PHẦN 2: CHI TIẾT 5 CHẶNG PHÁT TRIỂN TOÀN DIỆN
### (Từ ngày 02/12/2026 đến ngày 22/12/2026)

```text
+---------------------------------------------------------------------------------------------------+
|                            TIẾN TRÌNH 5 CHẶNG PHÁT TRIỂN DỰ ÁN LEATAL                             |
+-------------------+-------------------+-------------------+-------------------+-------------------+
|  CHẶNG 1          |  CHẶNG 2          |  CHẶNG 3          |  CHẶNG 4          |  CHẶNG 5          |
|  (02/12 - 05/12)  |  (06/12 - 09/12)  |  (10/12 - 13/12)  |  (14/12 - 18/12)  |  (19/12 - 22/12)  |
|  • Khung MVC Core |  • Tài khoản &    |  • Ghép cặp 60s   |  • Báo cáo & Chặn |  • Tích hợp E2E   |
|  • 47 bảng SQL    |    Google OAuth2  |  • WebRTC Call &  |  • Kiểm duyệt 24h |  • Fix bug & UI   |
|    Server         |  • Admin Portal   |    Ice-breaker    |  • Hỗ trợ & FAQ   |  • Release GitHub |
|  • Layout chung   |    & RBAC         |  • Bạn bè & Chat  |  • Thống kê TKE   |  • Báo cáo cuối kỳ|
+-------------------+-------------------+-------------------+-------------------+-------------------+
```

### 📅 Chặng 1: Khởi Tạo Kiến Trúc MVC, CSDL SQL Server & Quy Chuẩn Git (02/12 – 05/12/2026)
- **Mục tiêu:** Hoàn thiện hạ tầng dùng chung trên nhánh `develop` để 4 thành viên lập trình song song trên Local.
- **Công việc chính:**
  1. Nguyễn Xuân Lợi khởi tạo repository Python MVC, kết nối SQL Server (`core/database.py`), `BaseModel`, middleware phân quyền và layout `base_user.html`, `base_admin.html`.
  2. Triển khai script SQL Server tạo đủ 47 bảng và dữ liệu danh mục mẫu (Trình độ A1–C2, Nhóm tuổi, Chủ đề, Lý do báo cáo).
  3. Toàn bộ 4 thành viên clone repository trên VSCode, cấu hình `.env` local và tạo nhánh tính năng riêng.

### 📅 Chặng 2: Phát Triển Lõi Tài Khoản, Hồ Sơ & Cổng Quản Trị Admin (06/12 – 09/12/2026)
- **Mục tiêu:** Hoàn thiện xác thực người dùng, phân quyền quản trị và các dịch vụ dùng chung.
- **Công việc chính:**
  1. Nguyễn Xuân Lợi hoàn thiện phân hệ `account` (`TK-01`–`TK-06`) và `admin_rbac` (`PQ-00`–`PQ-04`).
  2. Bùi Trọng Tuấn Tài xây dựng trước hàm dịch vụ `is_blocked()` và `get_active_sanction()` để tích hợp vào luồng đăng nhập và ghép cặp.
  3. Nguyễn Tấn Tài hoàn thiện giao diện thiết lập tiêu chí lọc và kiểm tra Mic/Cam (`KN-01`).

### 📅 Chặng 3: Phát Triển Ghép Cặp Thông Minh, WebRTC Call & Chat Bạn Bè (10/12 – 13/12/2026)
- **Mục tiêu:** Vận hành trơn tru luồng cốt lõi từ tìm đối tác đến gọi video thời gian thực và kết bạn.
- **Công việc chính:**
  1. Nguyễn Tấn Tài hoàn thiện hàng chờ ghép cặp, đề xuất mở rộng sau 60s, kết bạn và nhắn tin phân trang (`KN-02`–`KN-05`).
  2. Nguyễn Lê Hữu Chinh hoàn thiện phòng gọi WebRTC, câu hỏi mở đầu, nút Next, thẻ hậu cuộc gọi 60s, tự kết nối lại 15s, gọi bạn bè 30s và chat tạm (`TT-01`–`TT-03`).
  3. Tích hợp luồng chuyển tiếp `session_id` từ hàng chờ ghép cặp vào phòng gọi.

### 📅 Chặng 4: Hoàn Thiện Bảo Vệ Người Dùng, Kiểm Duyệt, Hỗ Trợ & Thống Kê (14/12 – 18/12/2026)
- **Mục tiêu:** Đảm bảo an toàn cộng đồng, vận hành kiểm duyệt 24h và trực quan hóa dữ liệu hệ thống.
- **Công việc chính:**
  1. Bùi Trọng Tuấn Tài hoàn thiện báo cáo vi phạm, chặn, thông báo, hàng chờ kiểm duyệt, xét khiếu nại độc lập và xử lý phiếu hỗ trợ/FAQ (`BV`, `KD`, `HT`).
  2. Nguyễn Lê Hữu Chinh hoàn thiện 5 mô đun thống kê hệ thống (`TKE-01`–`TKE-04`) cho Phân tích viên.

### 📅 Chặng 5: Kiểm Thử Tích Hợp E2E, Tối Ưu Giao Diện & Đóng Gói Phát Hành (19/12 – 22/12/2026)
- **Mục tiêu:** Đảm bảo 100% mô đun hoạt động đồng bộ, không lỗi phân quyền và sẵn sàng bảo vệ đồ án.
- **Công việc chính:**
  1. Merge toàn bộ các nhánh tính năng vào `develop`, chạy kiểm thử tích hợp 18 luồng dữ liệu (`DF-01` đến `DF-18`).
  2. Rà soát bảo mật phân quyền giữa 5 vai trò (Người dùng, Super Admin, Kiểm duyệt viên, Nhân viên hỗ trợ, Phân tích viên).
  3. Merge `develop` vào `main`, gắn tag Release `v1.0.0` trên GitHub và hoàn thiện hồ sơ báo cáo cuối kỳ.

---

## 🏆 KẾT LUẬN & CAM KẾT CHẤT LƯỢNG
- **Độ phủ chức năng:** Phân công phủ kín **70/70 mô đun IPO** và **18/18 luồng dữ liệu** theo đúng báo cáo giữa kỳ.
- **Kỷ luật Git & Local:** Mỗi thành viên phát triển độc lập trên thư mục module riêng, đẩy code qua Pull Request trên VSCode và tuân thủ quy trình review của Trưởng nhóm.

---
*Tài liệu kế hoạch & theo dõi tiến độ Nhóm CTRL C — Cập nhật tháng 12/2026.*