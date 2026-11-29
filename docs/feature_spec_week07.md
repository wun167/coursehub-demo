# Đặc tả tính năng – Buổi 7: lọc lớp học phần phía Backend

## 1. Bối cảnh
Giao diện CourseHub cần "Chỉ hiện lớp còn chỗ" thực hiện qua API thay vì chỉ lọc mảng đã tải trong React.
Hiện trạng repo (nhánh tiếp nối Buổi 6):
- `GET /sections` đọc view `v_section_summary`, trả `class_id, course_code, capacity, enrolled, remaining`, sắp xếp `ORDER BY class_id`.
- Route đã có tham số `available_only` (lọc bằng SQL `WHERE remaining > 0`) nhưng React chưa dùng.
- React lọc `onlyAvailable` ở client; dropdown "Học phần" lọc `courseFilter` ở client (giữ nguyên).

## 2. Contract
Thêm hai query parameter **tùy chọn** cho `GET /sections`; thiếu tham số thì hành vi y như cũ.

| Request | Mong đợi |
| --- | --- |
| `GET /sections` | Danh sách và thứ tự như trước; HTTP 200. |
| `GET /sections?available_only=true` | Chỉ các dòng `remaining > 0`; HTTP 200, có thể là `[]`. |
| `GET /sections?course_code=INT2204` | Chỉ lớp của INT2204; chấp nhận chữ thường và khoảng trắng đầu/cuối. |
| `GET /sections?course_code=INT2204&available_only=true` | Thỏa cả hai điều kiện; không đổi tên trường trả về. |
| `GET /sections?course_code=INT9999` | Không có lớp phù hợp: HTTP 200 và `[]` (không phải 404). |

## 3. Acceptance criteria
- AC1 – Không tham số: kết quả và thứ tự giữ nguyên.
- AC2 – `available_only=true`: không còn lớp `remaining = 0` hoặc âm.
- AC3 – `course_code` lọc đúng, không phân biệt hoa/thường, bỏ khoảng trắng đầu/cuối.
- AC4 – Kết quả rỗng là `[]` với HTTP 200.
- AC5 – Không thay đổi schema, view, dữ liệu, `POST /enrollments`, `DELETE /enrollments`, mã 409.
- AC6 – Tick checkbox ở React gửi `GET /api/sections?available_only=true` (Network), dữ liệu lấy mới từ server; bỏ tick gửi `GET /api/sections`.

## 4. Ví dụ input → expected output (viết trước khi nhờ AI)
```
INPUT: WEB-01 (INT2204, remaining=0)
       WEB-02 (INT2204, remaining=2)
       DM-01  (INT2205, remaining=1)

(không tham số)                 -> [WEB-01, WEB-02, DM-01]
available_only=true             -> [WEB-02, DM-01]
course_code=int2204             -> [WEB-01, WEB-02]
course_code=INT2204 + available -> [WEB-02]
course_code=INT9999             -> []
```

## 5. Thiết kế
- `backend/app/section_filters.py::filter_sections` là hàm thuần Python (không mở connection, không ghi DB, không sort, không sửa row).
- Route `GET /sections` giữ nguyên câu SQL (kể cả `WHERE remaining > 0` đã có) rồi đưa kết quả qua `filter_sections`; chỉ thêm tham số `course_code`.
- Frontend: `onlyAvailable` vào dependency của `useEffect`, request dùng `buildQuery` có sẵn; bỏ điều kiện lọc local `remaining > 0`. `courseFilter` và `search` giữ nguyên.

## 6. Ngoài phạm vi / giới hạn
- Không đổi POST/DELETE, transaction, row lock, schema, nginx, compose, CI.
- `course_code` lọc bằng Python sau khi đọc rows; đây không phải tối ưu truy vấn. Bảng lớn cần đẩy `WHERE` + phân trang xuống SQL với bind parameter.
- Chưa có authentication/authorization: không public với dữ liệu thật.
