# 📘 Tiến độ Lab — Spring Data JPA (Chương 4)

> File này ghi lại: **đang học gì · làm tới đâu · bước tiếp theo**.
> Cập nhật lần cuối: 2026-07-11 — ✅ **HOÀN THÀNH TOÀN BỘ + đã test E2E**

---

## 🎯 Mục tiêu tổng thể
Xây dựng ứng dụng Spring Boot kết nối MySQL bằng **Spring Data JPA**: tạo project →
cấu hình DB → Entity → Repository → REST Controller → test CRUD qua HTTP.

**Project:** `D:\demo\demo` (artifactId: `ch4-lab-spring-jpa`)
**Package gốc:** `vn.edu.gdu.springjpalab`
**Spring Boot:** 3.5.16 · **Java:** 21 (JDK máy: 23) · **DB:** MySQL 8 (`gdu_jpa_lab`)

---

## ✅ Đã hoàn thành (tất cả các bài)

| Bài | Nội dung | Trạng thái |
|-----|----------|-----------|
| 1 | Khởi tạo project + tạo DB `gdu_jpa_lab` (utf8mb4) | ✅ |
| 2 | Cấu hình `application.properties` (DataSource + JPA) | ✅ (mật khẩu đã điền) |
| 3 | Entity `Product` (@Entity/@Table/@Id/@GeneratedValue/@Column) | ✅ |
| 4 | `ProductRepository extends JpaRepository<Product, Long>` | ✅ |
| 5 | `ProductController` — 6 REST API CRUD | ✅ test E2E |
| 6 | Test API bằng cURL + quan sát SQL log | ✅ |
| 7 | Entity `Student` + Repository + Controller (tự luyện) | ✅ test E2E |
| Câu 6 (ôn tập) | Thêm `description` → quan sát `ALTER TABLE` | ✅ |

### Kết quả test E2E đã kiểm chứng
- **Product**: POST 3 SP → 201 · GET all/by-id/count · PUT (đổi tên+giá) → 200 · DELETE → 204.
- **Student**: POST 3 SV (kể cả `gpa`/`enrollmentDate` = null) → 201 · GET all · count = 3.
- **Kiểm tra MySQL**: dữ liệu trong bảng khớp 100% thao tác API; cấu trúc cột khớp annotation.
- **Câu 6**: `ddl-auto=update` sinh `alter table products add column description varchar(500)`
  — thêm cột mà KHÔNG mất dữ liệu cũ.

---

## 🧠 Kiến thức chính đã đi qua
- **ORM vs JDBC**: Hibernate tự ánh xạ Object ↔ Row, khỏi viết SQL thủ công.
- **Kiến trúc 4 tầng**: Spring Data JPA → JPA (đặc tả) → Hibernate (provider) → JDBC.
- **Entity**: `@Entity` = 1 bảng; thuộc tính = cột; cần **constructor rỗng** (Reflection).
- **Khóa chính tự tăng**: `@Id` + `@GeneratedValue(IDENTITY)` (uỷ quyền AUTO_INCREMENT của MySQL).
- **`@Column`**: `name`, `nullable`, `unique`, `length`, `precision/scale`.
- **`BigDecimal`** cho tiền tệ (tránh sai số nhị phân của `double`/`float`).
- **Repository**: chỉ khai báo `interface` kế thừa `JpaRepository`, Spring tự sinh code lúc runtime.
- **`ddl-auto`**: `update` (dev, giữ data) vs `create/create-drop` (test, mất data) vs `none/validate` (prod).

---

## 🗂️ Cấu trúc dự án hiện tại
```
demo/  (ch4-lab-spring-jpa)
├── pom.xml
├── sql/create_database.sql
├── DAP-AN-CAU-HOI-ON-TAP.md      ← đáp án phần 5 (câu 1–6)
├── TIEN-DO-HOC.md                ← file này
└── src/main
    ├── java/vn/edu/gdu/springjpalab
    │   ├── SpringJpaLabApplication.java
    │   ├── entity/       Product.java · Student.java
    │   ├── repository/   ProductRepository.java · StudentRepository.java
    │   └── controller/   ProductController.java · StudentController.java
    └── resources/application.properties
```

---

## ▶️ Cách chạy lại
```
& "D:\demo\demo\mvnw.cmd" -DskipTests spring-boot:run
```
App chạy ở http://localhost:8080 — API: `/api/products`, `/api/students`.

## ⚠️ Lưu ý
- Mật khẩu MySQL `root` đã được reset về `Dao666999` (khớp `application.properties`).
- File tạm để reset mật khẩu nằm ở `D:\demo\reset_mysql.sql` và `D:\demo\reset_mysql_password.ps1`
  — có thể xóa nếu không cần nữa.
