---
author: Tran Cuong
pubDatetime: 2026-12-11T10:15:00.000+07:00
modDatetime:
title: "Harness cho agent thời nay: vẽ boundary, đặt gate, rồi để model tự làm"
featured: false
draft: false
tags: ["ai-agents", "llm", "claude-code"]
description: "Model đủ tự chủ rồi, khỏi dặn từng bước. Giữ boundary, soft gate, hard gate và review harness thật nhanh"
---

Hồi trước, harness cho agent giống một kịch bản: bước 1 đọc file này, bước 2 viết kế hoạch trong thẻ `<plan>`, bước 3 kiểm tra lại, chữ IMPORTANT rải khắp prompt. Model còn yếu thì cách đó có ích. Model bây giờ tự lên kế hoạch, tự kiểm tra và tự chia việc, nên kịch bản kiểu đó lại thành cái trần.

Giờ tôi viết harness cho agent theo cách khác. Tôi thôi dặn từng bước. Tôi vẽ boundary, đặt soft gate và hard gate cho chắc, rồi để LLM tự làm trong vùng an toàn đó.

```mermaid
flowchart LR
  G["Mục tiêu, lý do, tiêu chí xong"] --> A
  subgraph B["Boundary: worktree riêng, tool được phép, không có secret"]
    A["Agent tự chọn cách làm"] --> S{"Soft gate: style, skill, lint, review"}
    S -->|góp ý| A
  end
  S --> H{"Hard gate: test, type check, CI, hook"}
  H -->|fail kèm lý do| A
  H -->|fail quá N lần| P["Người quyết"]
  H -->|pass| D["Merge hoặc publish"]
  D --> L["Log: gate nào chặn, vì sao"]
  L --> R["Review harness: bỏ rule thừa, giữ gate"]
  R -.-> G
```

### Vì sao không cần ràng từng bước nữa

Bài [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) của Anthropic có mấy con số đáng nhớ. Với Opus 5 và Fable 5, Claude Code bỏ hơn 80% system prompt, gồm nhiều rule cố định, mà điểm eval coding không giảm. Trong một benchmark support desk, thêm một reviewer soi từng tool call làm chi phí mỗi ticket tăng khoảng 89% mà độ chính xác vẫn vậy. Chỉ một câu "Be extra careful on every ticket" cũng đẩy chi phí lên khoảng 11%.

Mỗi rule viết sẵn là một quyết định đưa ra trước khi thấy bài toán. Rule cũ "mặc định không viết comment" sai ngay với codebase có docstring kỹ. Bản thay thế chỉ bảo model theo mật độ comment, cách đặt tên và lối viết của code xung quanh.

### Ba lớp tôi vẫn giữ

| Lớp       | Làm gì                                        | Ví dụ                                                                                          |
| --------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Boundary  | Vùng agent không với ra được, dù có muốn      | worktree riêng cho mỗi task, secret inject lúc gọi nên không nằm trong context, allowlist tool |
| Soft gate | Góp ý để agent tự sửa, không chặn             | style guide, skill, cảnh báo lint, review comment, mục tiêu kèm lý do                          |
| Hard gate | Code chạy ngoài model, chỉ trả pass hoặc fail | test, type check, pre-commit hook, required check trong CI                                     |

Boundary nằm ở môi trường. Agent không làm lộ secret được vì secret chưa bao giờ vào context, prompt khỏi phải dặn.

Hard gate thì phải nhỏ, đọc là hiểu. Commit guard trong [wtguard](/posts/wtguard-parallel-agents/) chỉ là một hàm thuần quyết định chặn hay cho qua:

```go
func Decide(r Rule) Decision {
	if r.BypassEnv {
		return Decision{Block: false, Reason: "bypass env set"}
	}
	if !slices.Contains(r.ProtectedList, r.Branch) {
		return Decision{Block: false, Reason: fmt.Sprintf("branch %q not protected", r.Branch)}
	}
	// ...
	case config.PolicyWorktreeActive:
		if r.Worktrees > 1 {
			return Decision{
				Block: true,
				Reason: fmt.Sprintf("%d active worktree(s) — commit there instead",
					r.Worktrees-1),
			}
		}
	// ...
}
```

Agent không cần thuộc luật này để làm đúng. Cứ commit, gặp gate thì đọc `Reason` rồi chuyển sang worktree. Studio làm video ngắn của tôi cũng vậy: agent tự viết script, chọn style, render, còn lệnh publish từ chối nếu render gate chưa pass hoặc video đã đổi sau lần gate chạy. Loại gate này tôi viết kỹ hơn trong [LLM bất định cần cổng kiểm tra tất định](/posts/llm-bat-dinh-cong-kiem-tra-tat-dinh/).

### Harness cũng phải được review

Rule hợp lý hôm nay có thể thành gánh nặng khi model mới ra. Bài viết kể một ca: ngân sách 6.000 token kèm đồng hồ đếm ngược làm Claude dừng sớm, chỉ xử lý được 41% số ticket cuối ca, trong khi với 40.000 token là 100%. Chẳng có gì ép giới hạn đó, chỉ riêng con số đếm ngược đã đủ làm model chùn tay.

Nên tôi coi harness như code: review đều đặn, và review phải nhanh, chậm thì sẽ chẳng ai làm.

```mermaid
flowchart TD
  T["Model mới ra, hoặc hết tuần"] --> L["Đọc log gate: chặn gì, bao nhiêu lần"]
  L --> A["Chạy audit: /doctor prompt-audit, /claude-api harness-audit"]
  A --> E["Eval trước và sau: điểm và chi phí"]
  E --> K{"Rule còn đáng giữ?"}
  K -->|không| X["Xóa rule"]
  K -->|có| W["Ghi rõ khi nào áp dụng và vì sao"]
```

- **Rule nào cũng ghi lý do và lúc áp dụng.** Rule không có lý do thì xóa trước tiên.
- **Soft gate mà agent đã tự làm đúng thì bỏ.** "Double-check your work" là một ví dụ: từ Opus 5, Claude tự kiểm tra mà không cần nhắc.
- **Hard gate thì giữ làm backstop**, kể cả khi lâu rồi nó chưa chặn gì. Gate chỉ cần trả lỗi cụ thể và giới hạn số lần retry.
- **Để máy audit trước.** Claude Code có `/doctor prompt-audit` cho `CLAUDE.md` và skill, còn `/claude-api harness-audit` soi code harness. Trong thử nghiệm của Anthropic, audit cắt chi phí mỗi ticket khoảng 23% và đưa độ chính xác từ 99,1% lên 99,9%, dù tám anti-pattern ở đó do chính họ cài vào.
- **Đo bằng eval trước và sau mỗi lần sửa**, so cả điểm lẫn chi phí. Không đo thì xóa rule cũng chỉ là đoán.

Phần tôi còn giữ chặt là boundary và gate. Phần còn lại, để model tự làm, rồi đọc log xem gate nói gì.

_English version: [Agent harnesses now: draw the boundary, set the gates, step aside](/posts/agent-harness-boundaries-and-gates/)._
