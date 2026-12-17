# agent-skills

This is the agent-skills project — a collection of production-grade engineering skills for AI coding agents.

## Project Structure

```
skills/       → Core skills (SKILL.md per directory)
agents/       → Reusable agent personas (code-reviewer, test-engineer, security-auditor)
hooks/        → Session lifecycle hooks
.claude/commands/ → Slash commands (/spec, /plan, /build, /test, /review, /code-simplify, /ship)
references/   → Supplementary checklists (testing, performance, security, accessibility)
docs/         → Setup guides for different tools
```

## Skills by Phase

**Define:** spec-driven-development
**Plan:** planning-and-task-breakdown
**Build:** incremental-implementation, test-driven-development, context-engineering, source-driven-development, frontend-ui-engineering, api-and-interface-design
**Verify:** browser-testing-with-devtools, debugging-and-error-recovery
**Review:** code-review-and-quality, code-simplification, security-and-hardening, performance-optimization
**Ship:** git-workflow-and-versioning, ci-cd-and-automation, deprecation-and-migration, documentation-and-adrs, shipping-and-launch

## Conventions

- Every skill lives in `skills/<name>/SKILL.md`
- YAML frontmatter with `name` and `description` fields
- Description starts with what the skill does (third person), followed by trigger conditions ("Use when...")
- Every skill has: Overview, When to Use, Process, Common Rationalizations, Red Flags, Verification
- References are in `references/`, not inside skill directories
- Supporting files only created when content exceeds 100 lines

## Commands

- `npm test` — Not applicable (this is a documentation project)
- Validate: Check that all SKILL.md files have valid YAML frontmatter with name and description

## Boundaries

- Always: Follow the skill-anatomy.md format for new skills
- Never: Add skills that are vague advice instead of actionable processes
- Never: Duplicate content between skills — reference other skills instead

## Quy tắc làm việc

### 1. Xác nhận yêu cầu trước
- Tóm tắt lại yêu cầu theo cách hiểu của bạn: mục tiêu, phạm vi, kết quả mong muốn.
- Hỏi lại những điểm còn mơ hồ. Chỉ bắt đầu khi tôi đã xác nhận.

### 2. Gợi ý model phù hợp
Khi bắt đầu mỗi việc, đề xuất model và nói ngắn gọn lý do:
- Haiku: sửa nhỏ, đổi tên, format, tìm file, câu hỏi đơn giản.
- Sonnet: viết và sửa code hằng ngày, thêm tính năng vừa phải (mặc định).
- Opus: thiết kế kiến trúc, bug khó, refactor lớn, việc cần suy luận sâu.
Nếu việc đang làm dùng model rẻ hơn mà vẫn đủ tốt thì nhắc tôi chuyển (lệnh /model).

### 3. Trước khi code
1. Suy nghĩ kỹ trước: làm rõ thiết kế và các trường hợp đặc biệt.
2. Tìm giải pháp có sẵn: repo GitHub, thư viện, package chính thức, ví dụ mẫu.
3. So sánh 2–3 lựa chọn (mức độ còn được bảo trì, license, độ phù hợp) và báo ngắn gọn.
4. Ưu tiên dùng lại cái có sẵn. Chỉ tự viết khi không có lựa chọn phù hợp, và nói rõ lý do.
