# CourseHub Week 07 - Release Candidate

## Spec / Implementation
- Branch: week07-release-candidate
- PR / reviewer / commit: Lâm
- Feature: lọc `GET /sections` bằng `available_only` và `course_code`; checkbox React gọi API có tham số. Spec: `docs/feature_spec_week07.md`
- AC1..AC6 (PASS/FAIL):
  - AC1 PASS: `GET /api/sections` trả đủ 5 lớp (cả lớp remaining=0), thứ tự theo class_id.
  - AC2 PASS: `?available_only=true` chỉ trả WEB-01, WEB-02; RACE-01 (remaining=0) bị loại.
  - AC3 PASS: `?course_code=int2204` và `?course_code=%20int2204%20&available_only=true` lọc đúng, không phân biệt hoa/thường, bỏ khoảng trắng.
  - AC4 PASS: `?course_code=INT9999` trả `[]` với HTTP 200.
  - AC5 PASS: POST 201 / DELETE 204 / 404 / 409 vẫn đúng (xem Regression); không đổi schema, view, POST/DELETE.
  - AC6: tick checkbox -> Network có `sections?available_only=true` (PASS, ảnh 01). Bỏ tick -> `sections` không tham số: PASS
- Diff quan trọng và cách tự kiểm chứng:
  - `backend/app/main.py`: thêm `course_code`, đưa kết quả qua `filter_sections`; giữ nguyên SQL, POST/DELETE.
  - `frontend/src/App.jsx`: `onlyAvailable` vào dependency Effect; request `/sections?available_only=true`; bỏ lọc local `remaining > 0`.
  - Kiểm chứng: 6 unit test + curl/Network + `scripts/smoke_release.py`.

## Testing
- `pytest backend/tests -q`: 9 passed (3 contract cũ + 6 mới), 1 warning Pydantic không liên quan.
- `npm test`: 11/11 pass. `npm run build`: thành công (35 modules transformed).
- Compose / smoke script (`python scripts/smoke_release.py`): PASS GET /api/health; PASS GET /api/sections?available_only=true (2 lớp).
- Bài 2 (đột biến `> 0` -> `>= 0`): dự đoán 2 test đỏ (`test_available_only_excludes_full_sections`, `test_combined_filters`); kết quả chạy thật: đúng 2 test đỏ đó, 7 passed (ảnh 04); đã khôi phục: có, chạy lại 9 passed (ảnh 05).
- Regression (sinh viên 22000004):
  - DELETE /api/enrollments/22000004/WEB-02 -> 204; event 100012 CANCELLED (10:37:29).
  - POST WEB-02 -> 201; event 100013 CREATED (10:44:53); dữ liệu về trạng thái ban đầu.
  - POST RACE-01 -> 409 "Lop hoc phan da het cho"; không có event mới.
  - GET /api/students/99999999/enrollments -> 404 "Khong tim thay sinh vien".
  - SQL: `SELECT ... FROM enrollment_events WHERE student_id='22000004' ORDER BY id DESC LIMIT 5;` (ảnh 03).
  - Lưu ý: lần POST đầu bị 422 do PowerShell làm mất dấu `\"` trong JSON (lỗi phía client); đã gửi lại bằng `--data-binary "@file.json"`.

## Một luồng HTTP -> log -> SQL -> UI (Bài 3)
- Request: GET /api/sections?available_only=true (Network khi tick checkbox, ảnh 01)
- Log (`docker compose logs`): Nginx nhận `GET /api/sections?course_code=%20int2204%20&available_only=true` từ 172.20.0.1 (curl ngoài); Backend nhận `GET /sections?course_code=%20int2204%20&available_only=true` 200 từ 172.20.0.3 (container Nginx), đã bỏ tiền tố /api.
- SQL đối chiếu: `SELECT class_id, remaining FROM v_section_summary WHERE remaining > 0 ORDER BY class_id;` -> WEB-01 = 1, WEB-02 = 2 (ảnh 02). Ảnh 02 chụp sau khi DELETE WEB-02 (10:37) nên WEB-02 còn 2 chỗ; ảnh 01 chụp trước DELETE (WEB-02 còn 1). Sau khi đăng ký lại, WEB-02 còn 1.
- UI: bảng hiển thị WEB-01, WEB-02 và ẩn RACE-01, khớp với Response (ảnh 01).

## AI / Security
- 1 đề xuất AI đã sử dụng và test xác minh:
- 1 đề xuất AI đã từ chối và vì sao: 
- Demo có auth? Không. Read-only? Không (chỉ local). Dữ liệu giả? Có (sinh viên 22000001-22000004 là dữ liệu thực hành). Không public Internet với dữ liệu thật.

## Release / Demo
- URL local: http://127.0.0.1:8080
- Public URL (nếu có): không (deploy là điểm cộng, không bắt buộc)
- CI (backend/frontend/docker): xanh
- Known issues / giới hạn / lệnh dựng lại:
  - PostgreSQL vẫn chạy trên máy host; cần `backend/.env.docker`.
  - Lọc `course_code` bằng Python, chưa đẩy xuống SQL.
  - Không có authentication/authorization.
  - Dựng lại: `docker compose up --build`, rồi `python scripts/smoke_release.py`.

## Ảnh minh chứng (docs/imgs/)
1. week07_01_tick_available_only_network.png: tick checkbox, Network `sections?available_only=true`, ẩn RACE-01
2. week07_02_sql_v_section_summary.png: SQL đối chiếu lớp còn chỗ
3. week07_03_sql_enrollment_events.png: event CANCELLED -> CREATED (204 / 201)
4. week07_04_dot_bien_2_test_do.png: đột biến `>= 0`, 2 test đỏ
5. week07_05_khoi_phuc_9_passed.png: khôi phục, 9 passed
6. week07_06_bo_tick_network.png: bỏ tick, request không tham số
7. week07_07_ci_xanh_pr.png: CI xanh trên PR