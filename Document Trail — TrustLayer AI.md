# Document Trail — TrustLayer AI
**Date:** 08/05/2026

---

# Bảng đối chiếu 5 loại hồ sơ

| # | Loại | Status | Link/Path | Deadline build |
|---|------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI | ✗ | `/compliance/ai_claim_testing_log.md` | 15/05/2026 |
| 2 | Hồ sơ rà soát điều khoản vendor | ✗ | `/legal/vendor_terms_review.md` | 18/05/2026 |
| 3 | Nhật ký giám sát giao dịch bất thường | ✗ | `/risk/abnormal_activity_monitoring.md` | 25/05/2026 |
| 4 | DPIA / CTIA | ✗ | `/privacy/dpia_ctia_v1.md` | 20/05/2026 |
| 5 | Phê duyệt nội dung marketing | ✗ | `/marketing/claim_approval_log.md` | 12/05/2026 |

---

# Giải thích từng loại hồ sơ

## 1. Nhật ký kiểm thử claim AI
### Mục đích
Chứng minh founder:
- đã kiểm thử claim trước khi public
- không cố tình quảng cáo sai khả năng AI
- có evidence kiểm chứng accuracy

### Liên quan rủi ro
- misleading AI claims
- exaggerated hallucination detection claims
- “AI phát hiện 100% hallucination”
- “fully compliant AI”

### Với TrustLayer AI đặc biệt quan trọng vì:
Sản phẩm đang bán:
- trust
- reliability
- hallucination detection
- compliance risk reduction

=> nếu claim vượt khả năng thực tế rất dễ thành legal risk.

---

## 2. Hồ sơ rà soát điều khoản vendor

### Vendor hiện tại có khả năng gồm:
- OpenAI
- Anthropic
- AWS/Azure/GCP
- monitoring tools
- vector DB providers

### Mục tiêu
Chứng minh:
- founder đã review vendor risk
- hiểu dữ liệu có ra nước ngoài không
- hiểu liability limitation
- hiểu data retention policy

### Risk thực tế
Vendor thay policy nhưng startup:
- không biết
- không update customer disclosure
- vẫn marketing sai

---

## 3. Nhật ký giám sát giao dịch bất thường

### Với TrustLayer AI:
Không phải AML trực tiếp như crypto/Pips,
nhưng vẫn nên có:
- abnormal usage monitoring
- suspicious prompt activity
- mass export/download
- unusual admin access
- abuse detection

### Vì sao cần?
Enterprise AI governance tools rất dễ:
- bị prompt injection
- bị misuse
- bị internal abuse
- bị data exfiltration

---

## 4. DPIA / CTIA

## Mục tiêu
Chứng minh:
- startup hiểu data flow
- biết có cross-border transfer
- đã đánh giá impact privacy

### Với TrustLayer AI:
Rủi ro cao vì:
- dùng OpenAI API
- enterprise confidential data
- regulated sectors
- possible sensitive information

### Đây gần như chắc chắn sẽ bị hỏi khi scale enterprise.

---

## 5. Phê duyệt nội dung marketing

## Mục tiêu
Tránh:
- founder livestream claim quá mức
- sales deck oversell
- website wording misleading

### Đặc biệt nguy hiểm với AI startup:
Vì AI rất dễ:
- demo đẹp
- production fail
- accuracy biến động theo context

### Risk phrase cần tránh:
- “100% accurate”
- “fully compliant”
- “eliminate hallucination”
- “guaranteed safe AI”

---

# TOP 1 ưu tiên

## Loại:
#1 — Nhật ký kiểm thử claim AI

## Lý do:
TrustLayer AI đang bán “niềm tin” và “độ an toàn AI”; nếu claim vượt khả năng thực tế mà không có evidence testing thì đây là legal/compliance risk lớn nhất hiện tại.

---

# Template build trong 1 tuần

## Người chịu trách nhiệm:
- Founder / Product Lead
- AI Engineer
- Compliance Reviewer (part-time/advisor)

---

## Tần suất cập nhật:
- Mỗi feature AI mới
- Mỗi lần đổi model
- Hằng quý
- Trước launch lớn / demo enterprise

---

# Sample 3-5 dòng

```markdown
## AI Claim Testing Record

Feature: Hallucination Detection v1
Date tested: 08/05/2026
Model used: GPT-4o mini
Dataset: 500 enterprise QA samples
Observed accuracy: 87.4%
Known limitations:
- weak on domain-specific abbreviations
- confidence score unstable on short answers

Approved marketing wording:
“Helps identify high-risk AI responses”
NOT allowed:
“Detects all hallucinations”