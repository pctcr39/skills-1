# Curated skills cho VIETERP

Bộ 25 skill open-source được chọn để lấp khoảng trống trong 5 repo skill hiện có, phục vụ việc xây VIETERP (ERP đa app cho SME Việt Nam): **UX/UI**, **research**, **vẽ diagram và kiến trúc**, và **giúp agent làm việc hiệu quả**.

Mỗi skill được copy nguyên vẹn từ upstream, kèm `LICENSE.txt` (license gốc) và `SOURCE.md` (link upstream + commit). Không sửa nội dung skill nào. Cài qua plugin `vieterp-curated-skills` trong `.claude-plugin/marketplace.json`, hoặc copy từng thư mục vào `~/.claude/skills/`:

```
/plugin marketplace add pctcr39/skills-1
/plugin install vieterp-curated-skills --marketplace pctcr39/skills-1
```

## Đã có sẵn ở các repo khác (không thêm lại)

| Nhu cầu | Skill sẵn có | Repo |
|---|---|---|
| Frontend đẹp, theme, canvas | `frontend-design`, `theme-factory`, `canvas-design`, `web-artifacts-builder`, `webapp-testing` | skills-1 |
| Lên kế hoạch, brainstorm, chạy song song | `brainstorming`, `writing-plans`, `executing-plans`, `dispatching-parallel-agents`, `subagent-driven-development`, `verification-before-completion` | superpowers |
| Domain model, spec, research code, handoff | `domain-modeling`, `to-spec`, `research`, `grill-me`, `handoff`, `tdd` | skills / mattpocock-skills-zh-CN |

## 1. UX/UI (`ux-ui/`)

| Skill | Dùng khi | Nguồn | License |
|---|---|---|---|
| [ui-ux-pro-max](./ux-ui/ui-ux-pro-max/SKILL.md) | Thiết kế, build, review giao diện: style, palette, font, 141 UX guideline, chart, có script tìm kiếm local (Python) | nextlevelbuilder/ui-ux-pro-max-skill | MIT |
| [design-system](./ux-ui/design-system/SKILL.md) | Audit, viết tài liệu, mở rộng design system và token | anthropics/knowledge-work-plugins | Apache-2.0 |
| [design-critique](./ux-ui/design-critique/SKILL.md) | Góp ý có cấu trúc về usability, hierarchy, consistency của màn hình | anthropics/knowledge-work-plugins | Apache-2.0 |
| [accessibility-review](./ux-ui/accessibility-review/SKILL.md) | Audit WCAG 2.1 AA: contrast, bàn phím, screen reader | anthropics/knowledge-work-plugins | Apache-2.0 |
| [ux-copy](./ux-ui/ux-copy/SKILL.md) | Viết/review microcopy, thông báo lỗi, empty state, CTA | anthropics/knowledge-work-plugins | Apache-2.0 |
| [design-handoff](./ux-ui/design-handoff/SKILL.md) | Chuyển thiết kế sang spec cho dev: token, props, state, breakpoint | anthropics/knowledge-work-plugins | Apache-2.0 |

## 2. Research và yêu cầu (`research/`)

| Skill | Dùng khi | Nguồn | License |
|---|---|---|---|
| [user-research](./research/user-research/SKILL.md) | Lập kế hoạch phỏng vấn, usability test, khảo sát kế toán/thủ kho SME | anthropics/knowledge-work-plugins | Apache-2.0 |
| [research-synthesis](./research/research-synthesis/SKILL.md) | Tổng hợp transcript, khảo sát thành theme, insight, ưu tiên | anthropics/knowledge-work-plugins | Apache-2.0 |
| [competitive-brief](./research/competitive-brief/SKILL.md) | Phân tích đối thủ (Odoo, Bravo, MISA...) theo tính năng, định vị | anthropics/knowledge-work-plugins | Apache-2.0 |
| [write-spec](./research/write-spec/SKILL.md) | Viết PRD/spec: mục tiêu, non-goal, metric, acceptance criteria | anthropics/knowledge-work-plugins | Apache-2.0 |
| [requirements-clarity](./research/requirements-clarity/SKILL.md) | Làm rõ yêu cầu mơ hồ trước khi code (YAGNI, KISS) | softaworks/agent-toolkit | MIT |

## 3. Diagram và kiến trúc (`diagram-architecture/`)

| Skill | Dùng khi | Nguồn | License |
|---|---|---|---|
| [mermaid-diagrams](./diagram-architecture/mermaid-diagrams/SKILL.md) | Vẽ class, sequence, flowchart, ERD, state bằng Mermaid | softaworks/agent-toolkit | MIT |
| [c4-architecture](./diagram-architecture/c4-architecture/SKILL.md) | Tài liệu kiến trúc theo C4 (context, container, component, deployment) | softaworks/agent-toolkit | MIT |
| [draw-io](./diagram-architecture/draw-io/SKILL.md) | Tạo/sửa file `.drawio`, xuất PNG, chỉnh layout | softaworks/agent-toolkit | MIT |
| [database-schema-designer](./diagram-architecture/database-schema-designer/SKILL.md) | Thiết kế schema SQL: chuẩn hóa, index, constraint, migration | softaworks/agent-toolkit | MIT |
| [architecture](./diagram-architecture/architecture/SKILL.md) | Viết/đánh giá ADR khi chọn công nghệ | anthropics/knowledge-work-plugins | Apache-2.0 |
| [system-design](./diagram-architecture/system-design/SKILL.md) | Thiết kế hệ thống, API, ranh giới service | anthropics/knowledge-work-plugins | Apache-2.0 |

## 4. Agent hoạt động hiệu quả (`agent-effectiveness/`)

Tất cả từ muratcankoylan/Agent-Skills-for-Context-Engineering (MIT).

| Skill | Dùng khi |
|---|---|
| [context-fundamentals](./agent-effectiveness/context-fundamentals/SKILL.md) | Hiểu context window, attention, vì sao chất lượng context quan trọng hơn độ dài |
| [context-degradation](./agent-effectiveness/context-degradation/SKILL.md) | Chẩn đoán agent "lú" do lost-in-middle, context poisoning, xung đột |
| [context-optimization](./agent-effectiveness/context-optimization/SKILL.md) | Giảm token, cache prefix, chia context, giới hạn retrieval |
| [filesystem-context](./agent-effectiveness/filesystem-context/SKILL.md) | Scratchpad, offload output ra file, handoff giữa agent qua file |
| [memory-systems](./agent-effectiveness/memory-systems/SKILL.md) | Bộ nhớ dài hạn xuyên phiên cho agent |
| [multi-agent-patterns](./agent-effectiveness/multi-agent-patterns/SKILL.md) | Khi nào dùng nhiều agent, supervisor/swarm, handoff, chạy song song |
| [tool-design](./agent-effectiveness/tool-design/SKILL.md) | Viết tool description, schema, error message, MCP server cho agent |
| [evaluation](./agent-effectiveness/evaluation/SKILL.md) | Xây eval, regression suite, quality gate cho pipeline agent |

## Luồng gợi ý cho một module VIETERP (ví dụ: Kho)

1. `competitive-brief` (Odoo/Bravo làm thế nào) và `user-research` (phỏng vấn thủ kho), rồi `research-synthesis`.
2. `requirements-clarity`, rồi `write-spec` cho PRD module.
3. `database-schema-designer` + `mermaid-diagrams` (ERD), `c4-architecture` cho container/component, `architecture` ghi ADR.
4. `ui-ux-pro-max` + `design-system` cho màn hình, `ux-copy` cho câu chữ tiếng Việt, `accessibility-review` và `design-critique` trước khi chốt, `design-handoff` cho dev.
5. Khi agent chạy dài hoặc nhiều agent: `filesystem-context`, `multi-agent-patterns`, `evaluation`.

## Lưu ý

- Skill từ knowledge-work-plugins dùng placeholder `~~category`; xem [CONNECTORS.md](./CONNECTORS.md).
- `ui-ux-pro-max` có script Python (chỉ đọc dữ liệu CSV local; `preview.py` sinh HTML có link Google Fonts). Không gọi mạng khi tìm kiếm.
- Cập nhật từ upstream: xem commit trong `SOURCE.md` của từng skill, copy lại thư mục và giữ nguyên `LICENSE.txt`.
