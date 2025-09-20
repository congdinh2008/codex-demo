# Tài liệu Đặc tả Yêu cầu Phần mềm (SRS)

**Sản phẩm:** Ứng dụng Todo List
**Phiên bản:** 1.0
**Ngày soạn:** 20/09/2025
**Tác giả:** (điền tên nhóm)

---

## 1. Giới thiệu

### 1.1. Mục đích

Tài liệu SRS này mô tả đầy đủ yêu cầu chức năng và phi chức năng cho ứng dụng Todo List nhằm thống nhất hiểu biết giữa các bên liên quan (PO, BA, Dev, QA, UI/UX, vận hành).

### 1.2. Phạm vi

Ứng dụng Todo List giúp người dùng tạo, quản lý và theo dõi công việc cá nhân/nhóm trên nền tảng Web và Mobile (iOS/Android). Sản phẩm hướng đến cá nhân, nhóm nhỏ, và doanh nghiệp vừa.

### 1.3. Đối tượng độc giả

* **Chủ sản phẩm/Quản lý dự án:** theo dõi phạm vi & ưu tiên.
* **Kỹ sư phát triển/kiến trúc:** thiết kế và hiện thực hoá.
* **Kiểm thử:** xây dựng test cases & tiêu chí chấp nhận.
* **Thiết kế UI/UX:** thiết kế luồng và giao diện.
* **Vận hành/DevOps/Bảo mật:** triển khai, giám sát và bảo mật.

### 1.4. Định nghĩa & viết tắt

* **Todo:** mục công việc.
* **Task:** đồng nghĩa Todo.
* **List/Project:** nhóm các công việc theo chủ đề/mục tiêu.
* **Label/Tag:** nhãn phân loại.
* **Priority:** mức ưu tiên (Low/Medium/High/Urgent).
* **Due date:** hạn chót.
* **Subtask:** công việc con.
* **Assignee:** người được giao.
* **SLA:** Service Level Agreement.
* **SLO/SI:** Service Level Objective/Indicator.

### 1.5. Tài liệu tham chiếu

* Quy ước đặt tên, guideline UI, checklist bảo mật OWASP ASVS, OWASP Top 10.

---

## 2. Tổng quan hệ thống

### 2.1. Ngữ cảnh

Ứng dụng gồm **Frontend** (Web/React, Mobile/Flutter hoặc React Native) và **Backend** (REST/GraphQL API), **Database** (PostgreSQL), **Message Queue** (tuỳ chọn cho thông báo & đồng bộ), **Cache** (Redis), **Notification Service** (email, push, webhook).

### 2.2. Giả định & Ràng buộc

* Hỗ trợ offline-first ở mức cơ bản (lưu cục bộ, đồng bộ khi online).
* Triển khai cloud (AWS/Azure/GCP), hạ tầng IaC.
* Ngân sách & thời gian hạn chế: phiên bản v1 ưu tiên cốt lõi.

---

## 3. Yêu cầu chức năng

### 3.1. Quản lý tài khoản & xác thực

1. Đăng ký bằng email + mật khẩu, đăng nhập, đăng xuất.
2. Đăng nhập xã hội (Google/Apple/LinkedIn) – v1.1.
3. Quên/đổi mật khẩu, xác minh email.
4. Quản lý hồ sơ (tên, avatar, ngôn ngữ, múi giờ).
5. Phiên & refresh token (JWT/OAuth2).

### 3.2. Quản lý danh sách (List/Project)

1. Tạo/sửa/xoá List.
2. Thuộc tính: tên, mô tả, màu, icon, quyền riêng tư (private/shared/team), thứ tự sắp xếp.
3. Chia sẻ: mời qua email/link, phân quyền (Owner/Admin/Editor/Viewer).

### 3.3. Quản lý công việc (Task)

1. Tạo/sửa/xoá task trong List.
2. Thuộc tính: tiêu đề (bắt buộc), mô tả, trạng thái (Open/In Progress/Done/Archived), priority, due date, start date, estimation (giờ), reminder, lặp (recurrence), checklist/subtask, file đính kèm, tags, assignee, người theo dõi (watchers).
3. Kéo-thả sắp xếp, chuyển List.
4. Lịch sử hoạt động (audit trail) cho mỗi task.

### 3.4. Tìm kiếm & lọc

* Tìm kiếm toàn văn theo tiêu đề/mô tả.
* Bộ lọc: trạng thái, ưu tiên, hạn chót, nhãn, người giao/nhận, List.
* Lưu bộ lọc ưa thích.

### 3.5. Nhắc việc & thông báo

* Nhắc việc theo due date/time, trước hạn theo cấu hình.
* Kênh: push (mobile/web), email; webhook cho tích hợp.
* Tần suất: tức thời, digest hằng ngày/tuần.

### 3.6. Lịch & hiển thị

* View theo **List**, **Hôm nay**, **Sắp tới**, **Lịch** (month/week/day).
* Kéo thả trong lịch để đổi ngày.
* Đồng bộ 1 chiều iCal/Google Calendar (v1.1).

### 3.7. Cộng tác nhóm

* Giao việc cho người khác, @mention trong bình luận.
* Bình luận theo luồng trong task, đính kèm file.
* Nhật ký hoạt động List/Project.

### 3.8. Mẫu (Templates)

* Tạo template cho List/Task; dùng lại để khởi tạo nhanh.

### 3.9. Ngoại tuyến (Offline)

* Lưu thao tác vào storage cục bộ; đồng bộ khi online với chiến lược merge (last-write-wins + versioning).

### 3.10. Quốc tế hoá (i18n)

* Hỗ trợ tối thiểu: Tiếng Việt, Tiếng Anh; định dạng ngày/giờ theo locale/múi giờ người dùng.

### 3.11. Quản trị

* Bảng điều khiển admin: người dùng, List public/team, báo cáo sử dụng, gỡ nội dung vi phạm.

---

## 4. Yêu cầu phi chức năng

### 4.1. Khả dụng & hiệu năng

* **SLA** mục tiêu v1: 99.5% uptime; v2: 99.9%.
* P95 thời gian phản hồi API < 300ms cho truy vấn đọc, < 600ms cho ghi (tải bình thường).
* Hỗ trợ 100K người dùng đăng ký, 10K MAU, 1K DAU trong v1; scale tuyến tính bằng auto-scaling.

### 4.2. Bảo mật

* Mật khẩu băm bằng Argon2/bcrypt; TLS 1.2+.
* JWT ngắn hạn + refresh token, bảo vệ CSRF/XSS/SQLi.
* Phân quyền theo vai trò (RBAC), kiểm tra quyền trên mỗi API.
* Mã hoá dữ liệu nhạy cảm at-rest (KMS).
* Nhật ký bảo mật, phát hiện bất thường (IDS cơ bản v1.1).
* Tuân thủ OWASP Top 10, ASVS L2.

### 4.3. Khả năng mở rộng & bảo trì

* Kiến trúc service-oriented (monolith modular v1, hướng microservices v2).
* Tách lớp: API, domain, repo, infra; test tự động (unit/integration/e2e).
* Migration DB có phiên bản; feature flags; quan sát (metrics, tracing, logging).

### 4.4. Khả dụng đa nền tảng & truy cập

* Responsive Web; PWA (v1.1).
* Tiêu chuẩn **Accessibility**: WCAG 2.1 AA (keyboard, contrast, ARIA).

### 4.5. Tuân thủ & riêng tư

* Chính sách quyền riêng tư; thời hạn lưu trữ & xoá dữ liệu (GDPR-ready).

---

## 5. Trường hợp sử dụng (Use Cases)

### UC-01: Đăng ký/đăng nhập

**Diễn viên:** Người dùng
**Tiền điều kiện:** N/A
**Luồng chính:** nhập email/mật khẩu → xác minh → đăng nhập.
**Ngoại lệ:** email tồn tại, mật khẩu yếu, token hết hạn.
**Tiêu chí chấp nhận:** email xác minh được gửi; vào màn hình Dashboard.

### UC-02: Tạo List

**Diễn viên:** Người dùng
**Luồng:** "Tạo List" → nhập tên/màu → lưu.
**Tiêu chí:** List hiển thị ở sidebar, có thể sắp xếp.

### UC-03: Tạo Task

**Luồng:** chọn List → "Thêm task" → nhập tiêu đề, due date, priority → lưu.
**Tiêu chí:** task xuất hiện trên đầu danh sách theo quy tắc sắp xếp.

### UC-04: Giao việc & nhắc việc

**Luồng:** mở task → gán assignee → đặt reminder trước 1h → lưu.
**Tiêu chí:** assignee nhận thông báo, reminder bắn đúng giờ múi giờ người dùng.

### UC-05: Hoàn thành & báo cáo

**Luồng:** đánh dấu Done → vào màn Tổng quan → xem số task hoàn thành theo ngày/tuần.
**Tiêu chí:** biểu đồ phản ánh đúng dữ liệu, có thể lọc theo List.

---

## 6. Mô hình dữ liệu (phác thảo)

**User**(id, email, password\_hash, name, avatar\_url, locale, timezone, created\_at, updated\_at)
**List**(id, owner\_id, name, description, color, icon, visibility, sort\_order, created\_at, updated\_at)
**ListMember**(list\_id, user\_id, role, invited\_at, joined\_at)
**Task**(id, list\_id, creator\_id, assignee\_id, title, description, status, priority, due\_at, start\_at, estimate\_hours, recurrence\_rule, reminder\_at, position, created\_at, updated\_at, archived\_at)
**TaskTag**(id, name, color, created\_by)
**TaskTagMap**(task\_id, tag\_id)
**Subtask**(id, task\_id, title, is\_done, position)
**Comment**(id, task\_id, author\_id, body, attachments, created\_at)
**ActivityLog**(id, entity\_type, entity\_id, actor\_id, action, payload\_json, created\_at)
**Notification**(id, user\_id, channel, type, payload\_json, sent\_at, status)

Ràng buộc & chỉ mục:

* Index: Task(list\_id, status, due\_at), Task(assignee\_id, status), TaskTagMap(task\_id), ActivityLog(entity\_type, entity\_id).
* Khoá ngoại đầy đủ, cascade xoá hợp lý (không xoá cứng lịch sử).

---

## 7. API (REST phác thảo)

* `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`
* `GET/POST/PATCH/DELETE /lists`
* `GET/POST/PATCH/DELETE /lists/:listId/tasks`
* `PATCH /tasks/:taskId/status`
* `POST /tasks/:taskId/comments`
* `GET /search?query=...&filters=...`
* `POST /webhooks` (đăng ký webhook)
* **Bảo mật:** Bearer JWT; rate limit theo IP/người dùng; ETag/If-None-Match; pagination cursor.

**Ví dụ**

```http
POST /lists
{
  "name": "Việc trong tuần",
  "color": "#4F46E5",
  "visibility": "private"
}
```

---

## 8. UI/UX & luồng người dùng

### 8.1. Màn hình chính (Web/Mobile)

* Sidebar: Lists, Tags, bộ lọc.
* Thanh trên: ô tìm kiếm, nút tạo nhanh, avatar người dùng.
* Vùng nội dung: bảng task (title, due, priority, assignee, tags, actions).
* Trạng thái rỗng (empty state) với CTA rõ ràng.
* Shortcut bàn phím (Web): N (task mới), L (List mới), / (tìm kiếm).

### 8.2. Tạo/Chỉnh sửa Task

* Form gọn, hỗ trợ markdown cơ bản trong mô tả, kéo-thả đính kèm.
* Chọn nhãn, gán người, đặt lịch lặp (RRULE), reminder theo múi giờ.

### 8.3. Lịch & báo cáo

* Lịch kéo-thả; bộ lọc theo List/assignee/tag.
* Báo cáo: biểu đồ số task Done/Overdue theo ngày/tuần/tháng.

---

## 9. Logic nghiệp vụ chính

* **Sắp xếp:** mặc định theo priority desc → due date asc → position.
* **Quy tắc overdue:** task quá hạn khi `now > due_at` và status != Done.
* **Recurrence:** tạo bản thể hiện mới khi đánh dấu Done (option).
* **Nhắc việc:** gửi trước `reminder_at` (hoặc X phút trước due).
* **Chia sẻ:** quyền Editor có thể CRUD task; Viewer chỉ đọc; Admin quản lý thành viên.

---

## 10. Kiểm thử & tiêu chí chấp nhận

* **Unit:** coverage ≥ 70% v1.
* **Integration:** API happy/edge paths; auth; quyền.
* **E2E:** luồng UC-01..05.
* **Hiệu năng:** tải 1K người dùng đồng thời (read-heavy).
* **Bảo mật:** kiểm thử XSS/CSRF/SQLi, kiểm soát truy cập theo vai trò.
* **UAT:** kịch bản của PO; không còn blocker/critical.

---

## 11. Vận hành & giám sát

* **Triển khai:** CI/CD, migration tự động, blue/green hoặc rolling.
* **Logging:** JSON cấu trúc; retention 30-90 ngày.
* **Metrics:** RPS, p95 latency, error rate, job queue lag, push success.
* **Alerting:** ngưỡng SLO (latency, error, uptime).
* **Sao lưu:** snapshot DB hằng ngày; khôi phục kiểm thử hàng quý.

---

## 12. Rủi ro & phụ thuộc

* Chậm trễ xác minh email/push từ bên thứ ba.
* Đồng bộ offline phức tạp → giới hạn v1.
* Quyền riêng tư & tuân thủ theo khu vực (GDPR/CCPA) cần rà soát.

---

## 13. Lộ trình phát triển (Roadmap gợi ý)

* **v1.0:** cốt lõi task/list, nhắc việc, tìm kiếm, cộng tác cơ bản.
* **v1.1:** SSO xã hội, Calendar sync, PWA, thông báo webhook, i18n đầy đủ.
* **v1.2:** Tự động hoá (rules), tích hợp bên thứ ba (Slack, Jira), widget desktop.
* **v2.0:** Microservices, AI gợi ý lịch, NLP tạo task, báo cáo nâng cao.

---

## 14. Phụ lục

### 14.1. Ma trận quyền

| Vai trò | List | Task | Thành viên                        |
| ------- | ---- | ---- | --------------------------------- |
| Owner   | Full | Full | Quản lý mọi quyền                 |
| Admin   | CRUD | CRUD | Thêm/xoá, đổi vai trò (trừ Owner) |
| Editor  | CRUD | CRUD | Không quản lý vai trò             |
| Viewer  | R    | R    | Không                             |

### 14.2. Quy tắc đặt tên API & lỗi

* Mã lỗi chuẩn hoá: `ERR_AUTH_INVALID`, `ERR_FORBIDDEN`, `ERR_VALIDATION`, `ERR_NOT_FOUND`, `ERR_RATE_LIMIT`.
* HTTP status: 2xx thành công; 4xx lỗi client; 5xx lỗi server.
* Thông điệp lỗi thân thiện, không lộ thông tin nhạy cảm.

### 14.3. KPI & chỉ số sản phẩm

* Tỷ lệ duy trì 7/30 ngày, số task tạo/người dùng, % task hoàn thành, % overdue, thời gian từ tạo đến hoàn thành (cycle time), tỷ lệ DAU/MAU.