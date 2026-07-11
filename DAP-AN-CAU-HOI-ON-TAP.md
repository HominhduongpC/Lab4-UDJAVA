# Đáp án — Phần 5: Câu hỏi ôn tập và củng cố kiến thức

> Gợi ý trả lời cho báo cáo thực hành Lab 4 (Spring Data JPA). Em nên diễn đạt lại bằng lời của mình.

## Câu 1 — Phân biệt JDBC và ORM (≥3 hạn chế của JDBC mà ORM giải quyết)

1. **Boilerplate code (mã lặp lại nhiều)** — JDBC bắt buộc tự mở `Connection`, tạo
   `PreparedStatement`, duyệt `ResultSet`, map thủ công từng cột → thuộc tính, đóng tài nguyên.
   *ORM:* chỉ cần `productRepository.findAll()` là có `List<Product>`, không map tay.
2. **SQL viết dạng String, không được kiểm tra lúc biên dịch** — gõ sai tên bảng/cột chỉ lỗi
   khi chạy. *ORM:* thao tác qua Entity/method của Java → IDE kiểm tra kiểu, gợi ý, bắt lỗi sớm.
3. **Khó bảo trì khi đổi schema** — đổi tên cột phải sửa mọi câu SQL rải rác. *ORM:* chỉ sửa
   `@Column(name=...)` ở một chỗ trong Entity.
   *(Thêm)* JDBC không tự quản lý kiểu dữ liệu Java↔DB; ORM tự chuyển đổi (String↔VARCHAR...).

## Câu 2 — Kiến trúc phân tầng

Từ cao → thấp: **Spring Data JPA → JPA → Hibernate → JDBC**.
- **Spring Data JPA**: tầng tiện lợi, cung cấp `JpaRepository`, tự sinh code CRUD.
- **JPA (Jakarta Persistence API)**: *đặc tả* (specification) — chỉ định nghĩa annotation/interface,
  KHÔNG tự chạy được.
- **Hibernate**: *provider* triển khai đặc tả JPA, thực sự sinh ra câu SQL.
- **JDBC**: kết nối vật lý tới database, thực thi SQL.

**Vì sao Spring Data JPA cần Hibernate?** JPA chỉ là bản đặc tả (interface), không có phần thực thi.
Spring Data JPA gọi xuống JPA, nhưng phải có một *provider* (mặc định là Hibernate) dịch lời gọi
thành SQL và chạy qua JDBC. Không có provider → không ai sinh SQL → không hoạt động.

## Câu 3 — Constructor không tham số

Hibernate dùng **Reflection** để tạo đối tượng Entity rỗng rồi mới đổ dữ liệu từng cột vào (qua
field/setter). Muốn `newInstance()` được thì lớp phải có **constructor không tham số**.
Nếu quên (và đã khai báo constructor có tham số khiến constructor mặc định biến mất) → khi Hibernate
khởi tạo Entity sẽ ném **`InstantiationException`** (không tạo được đối tượng).

## Câu 4 — Chế độ ddl-auto nguy hiểm trong Production

Nguy hiểm nhất: **`create`** và **`create-drop`** — chúng **DROP (xóa) bảng cũ rồi tạo lại mới**
mỗi lần khởi động → **mất sạch dữ liệu**. `update` cũng không nên dùng ở prod (tự đổi schema
ngoài kiểm soát). Production nên dùng **`none`** hoặc **`validate`** (validate chỉ kiểm tra schema
có khớp Entity, không sửa gì).

## Câu 5 — Annotation @Column và vì sao dùng BigDecimal

- `name` — tên cột thật dưới DB (thường snake_case).
- `nullable = false` — ràng buộc **NOT NULL**.
- `unique = true` — giá trị **không trùng lặp** (sinh UNIQUE constraint).
- `length` — độ dài tối đa cho cột kiểu String (VARCHAR(length)).
- `precision` — tổng số chữ số của kiểu thập phân (DECIMAL).
- `scale` — số chữ số phần thập phân (sau dấu phẩy).

**BigDecimal thay vì double/float cho tiền tệ:** `double`/`float` lưu số theo dạng nhị phân dấu
phẩy động → sai số làm tròn (vd `0.1 + 0.2 != 0.3`). Với tiền, sai số này gây lệch số liệu tài
chính. `BigDecimal` lưu số thập phân chính xác tuyệt đối → đúng cho tính tiền.

## Câu 6 — Thực hành bổ sung (đã làm)

Thêm vào `Product`:
```java
@Column(name = "description", length = 500)
private String description;
```
Khi chạy lại với `ddl-auto=update`, Hibernate sinh trên Console:
```sql
Hibernate:
    alter table products
       add column description varchar(500)
```
→ Đây là hành vi của `update`: **ALTER** bảng có sẵn để thêm cột mới, **giữ nguyên dữ liệu cũ**
(khác với `create` sẽ xóa và tạo lại bảng).
