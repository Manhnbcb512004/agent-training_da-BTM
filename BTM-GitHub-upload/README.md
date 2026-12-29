# BTM Data Analytics Training Agent

**Project status:** documentation-first training agent — work in progress. Phase 1–3 contain specifications, Skills and static knowledge; there is no executable Agent runtime yet.


## Tổng quan

`agent-training_da-BTM` là nền tảng đặc tả cho một trợ lý học tập cá nhân về Data Analytics. Agent đóng vai trò giảng viên, mentor và người đánh giá, hỗ trợ người học phát triển từ trình độ trung cấp đến năng lực chuyên môn nâng cao.

## Mục tiêu

- Học có lộ trình trong SQL, Python for Data Analytics và Power BI.
- Kết hợp giải thích khái niệm, ví dụ nghiệp vụ, thực hành và đánh giá.
- Xây dựng nền tảng có thể mở rộng bằng Skills, Tools, Knowledge Base và Memory.

## Đối tượng học

Người học đã có kiến thức nền tảng hoặc ở mức intermediate, muốn củng cố và tiến tới ứng dụng chuyên nghiệp. Agent cần đánh giá mức hiện tại thay vì mặc định rằng người học đã nắm một chủ đề.

## Các lĩnh vực học tập

- **SQL:** truy vấn, biến đổi, phân tích và tối ưu dữ liệu.
- **Python:** phân tích dữ liệu với Python, NumPy, Pandas và trực quan hóa.
- **Power BI:** kết nối, mô hình hóa, DAX, dashboard và kể chuyện bằng dữ liệu.

## Kiến trúc hệ thống

Áp dụng kiến trúc **Single Agent – Multiple Skills**: một Agent trung tâm dùng phương pháp giảng dạy chung và ba Skill độc lập. Các thành phần Tools, Knowledge Base và Memory được dành chỗ để tích hợp về sau; hiện chưa có chức năng thực thi hay tích hợp nào được bật.

## Cấu trúc thư mục

```text
agent-training_da-BTM/
├── README.md
├── .agents/
│   └── skills/
│       └── btm-data-analytics-training/
│           └── SKILL.md
├── agent/
│   ├── system_prompt.md
│   ├── agent_config.yaml
│   └── teaching_method.md
├── configs/
│   └── learning_path.yaml
├── skills/
│   ├── sql/
│   ├── python/
│   └── power_bi/
├── tools/
├── knowledge_base/
├── memory/
├── app/
└── tests/
```

- `agent/`: danh tính, hướng dẫn vận hành, cấu hình và phương pháp dạy.
- `.agents/skills/btm-data-analytics-training/`: entrypoint để Codex định tuyến tới curriculum SQL, Python và Power BI; gọi bằng `$btm-data-analytics-training`.
- `configs/`: cấu hình hành trình học dùng chung.
- `skills/`: vị trí dành cho năng lực chuyên môn SQL, Python và Power BI.
- `tools/`: vị trí dành cho khả năng thực thi được Agent gọi.
- `knowledge_base/`: tài liệu tham khảo, ví dụ và dữ liệu.
- `memory/`: tiến độ, sở thích và lịch sử học tập phù hợp.
- `app/`: vị trí dành cho ứng dụng ở giai đoạn sau.
- `tests/`: vị trí dành cho kiểm thử khi có chức năng.

## Dùng trong Codex

Mở folder dự án trong Codex rồi gọi `$btm-data-analytics-training` cùng yêu cầu học, luyện tập, review hoặc đánh giá. Skill điều phối tới tài liệu domain liên quan và bản đồ toàn chương trình trong `knowledge_base/program_curriculum_map.md`. Đây là skill dùng mô hình Codex hiện có; dự án chưa có runtime AI độc lập.

## Phân biệt các thành phần

- **Agent** xác định AI là ai, chịu trách nhiệm gì và vận hành ra sao.
- **Skill** mô tả một năng lực chuyên môn cùng kiến thức hướng dẫn thuộc lĩnh vực đó.
- **Tool** là khả năng có thể thực thi mà Agent sử dụng; hiện chưa cấu hình Tool hoạt động.
- **Knowledge Base** lưu tài liệu tham khảo, ví dụ, tài liệu hướng dẫn và dataset.
- **Memory** lưu thông tin học tập hữu ích theo thời gian; hiện chưa triển khai cơ chế lưu trữ.
- **Config** chứa thiết lập hệ thống, learning path và tham số đánh giá.

SQL, Python và Power BI là Skills, không phải Agent riêng. Teaching methodology thuộc Agent trung tâm và không được sao chép vào từng Skill.

## Giai đoạn hiện tại

**Phase 3 – Knowledge Engineering:** Foundation và ba Skill package đã hoàn tất; Knowledge Base tĩnh hiện có lesson references, business analytics knowledge, data dictionary, synthetic datasets, integrated case studies và index. Chưa có LLM API, RAG/vector database, engine thực thi, ứng dụng, xác thực hay multi-agent orchestration.

## Lộ trình phát triển tương lai

1. Phase 1: Foundation (hoàn tất).
2. Phase 2: Skill Engineering (hoàn tất).
3. Phase 3: Knowledge Engineering (hoàn tất ở dạng tài liệu tĩnh; không có retrieval runtime).
4. Phase 4: xem xét Tools/Memory hoặc runtime trong một phạm vi được duyệt riêng.
5. Phase 5: đánh giá, kiểm thử và cải tiến khi có chức năng thực thi.

Các giai đoạn tương lai cần được xem xét và phê duyệt riêng; tài liệu này không triển khai chúng.

## Mở rộng dự án

Thêm kiến thức chuyên môn trong thư mục Skill tương ứng, giữ phương pháp giảng dạy dùng chung tại `agent/teaching_method.md`, và chỉ khai báo Tool, Knowledge Base hoặc Memory khi có thiết kế và trạng thái triển khai rõ ràng. Cập nhật learning path và cấu hình cùng lúc để duy trì tính nhất quán.


## Phase 2 – Skill Engineering

Ba gói Skill chuyên môn đã được xây dựng trong `skills/sql/`, `skills/python/` và `skills/power_bi/`. Mỗi gói có `SKILL.md`, curriculum với 10 module, ví dụ, bài tập beginner/intermediate/advanced, lời giải tách riêng và rubric đánh giá. Ba case study giả lập có góc nhìn riêng theo từng domain. Config đánh dấu các Skill package là enabled; runtime integrations vẫn not_implemented.


## Phase 3 – Knowledge Engineering

Knowledge Base có audit theo từng module, 30 module lesson references, 10 chủ đề Business Analytics, tài liệu nền tảng, glossary, best practices, dictionary và synthetic CSV fixtures, ba case study tích hợp cùng knowledge index tĩnh. Không triển khai RAG, vector database, LLM runtime hoặc UI. Chi tiết: knowledge_base/PHASE_3_COMPLETION_REPORT.md.


## License

This project is licensed under the MIT License. See LICENSE.

