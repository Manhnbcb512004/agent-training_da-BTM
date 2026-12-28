# Đóng góp cho BTM Data Analytics Training Agent

## Trạng thái dự án

Đây là dự án documentation-first, đang phát triển (work in progress). Agent chưa có runtime, ứng dụng, API, database hay cơ chế retrieval tự động.

## Cách đề xuất thay đổi

- Nêu mục tiêu học tập và Skill/module liên quan.
- Viết nội dung giảng dạy chủ yếu bằng tiếng Việt; giữ thuật ngữ kỹ thuật English khi phù hợp.
- Với SQL, ghi rõ database/dialect. Với Power BI, phân biệt Power Query M và DAX, đồng thời nêu giới hạn license/tenant khi cần.
- Ví dụ cần có schema/input, expected result, reasoning, edge cases và business interpretation.
- Tách prompt bài tập khỏi lời giải; ghi rõ nếu code chưa được thực thi.
- Cập nhật knowledge index khi thêm tài liệu Knowledge Base.
- Không commit credentials, dữ liệu cá nhân, database backup hoặc file lớn không cần thiết.

## Kiểm tra trước khi gửi thay đổi

- Kiểm tra Markdown links và relative paths.
- Parse YAML bằng YAML parser nếu môi trường có sẵn; không ghi là đã validate nếu chỉ xem bằng mắt.
- Đối chiếu module IDs, Skill IDs và mức competency.
- Xác minh các product features thay đổi theo thời gian bằng tài liệu chính thức.
- Nêu rõ phần nào đã chạy thực tế và phần nào chỉ review tĩnh.
