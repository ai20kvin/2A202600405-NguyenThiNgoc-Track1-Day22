# Territorial Scope — TrustLayer AI
**Date:** 08/05/2026

---

# 1. Product Context

## Product
TrustLayer AI — lớp “Trust Infrastructure” cho hệ thống RAG / Enterprise Search doanh nghiệp.

Hệ thống hoạt động như:
- AI QA layer
- hallucination detection
- trust scoring
- retrieval validation
- root-cause analysis
- human review routing

## Mục tiêu chính
Giúp doanh nghiệp biết:
- khi nào KHÔNG nên tin AI
- response nào có rủi ro cao
- lỗi nằm ở retrieval / prompt / source data
- cách giảm operational risk & compliance risk sau deployment

---

# 2. Customer / Segment Context

## Khách hàng mục tiêu
Doanh nghiệp regulated / high-risk:
- ngân hàng
- bảo hiểm
- healthcare
- bất động sản

đã triển khai:
- chatbot nội bộ
- enterprise search
- RAG systems

## Người mua chính
- Head of AI
- CIO Office

## Người duyệt ngân sách
- Chief Risk Officer
- Compliance Head

## Đặc điểm compliance quan trọng
Đây là nhóm khách hàng:
- heavily regulated
- có audit requirement
- có data governance
- có operational risk management
- có internal compliance workflow

=> mức scrutiny pháp lý & vendor risk assessment rất cao.

---

# 3. Câu hỏi 1: User EU?

## User EU hiện tại
- Chưa có evidence về EU users
- Current SOM tập trung:
  - ngân hàng VN
  - bảo hiểm VN

## Kế hoạch mở rộng EU 12 tháng
- Chưa thấy trong roadmap hiện tại
- Focus hiện tại = Việt Nam regulated enterprises

## Kết luận
### EU AI Act áp dụng hiện tại:
NO (giai đoạn hiện tại)

### Tuy nhiên có risk tương lai:
Nếu:
- khách hàng có nhân viên EU
- chatbot phục vụ EU residents
- hệ thống monitor AI outputs liên quan EU users

thì EU AI Act có thể áp dụng theo extraterritorial scope.

### Đánh giá mức độ:
- Current risk: Thấp
- Future expansion risk: Trung bình

---

# 4. Câu hỏi 2: Dữ liệu Việt Nam?

## Loại dữ liệu cá nhân đang xử lý

### 1. Thông tin định danh
- tên
- email doanh nghiệp
- user ID
- phòng ban

### 2. Dữ liệu hành vi
- search query
- click logs
- chatbot interaction history
- usage analytics

### 3. Metadata hệ thống
- IP address
- device info
- access logs
- session data

### 4. Dữ liệu nghiệp vụ nội bộ
Có thể chứa:
- quy trình nghiệp vụ
- tài liệu nội bộ
- tri thức doanh nghiệp
- policy documents

### 5. Dữ liệu nhạy cảm tiềm năng
Theo ngành khách hàng:
- banking data
- insurance claim information
- healthcare information
- compliance reports

---

## Có chuyển dữ liệu ra nước ngoài?
YES

## Dấu hiệu cross-border transfer

### AI inference
- OpenAI API (GPT-4o mini)
- Anthropic/OpenAI tương lai

### Cloud infrastructure
Có khả năng:
- AWS
- Azure
- GCP

nằm ngoài Việt Nam.

### Log processing / monitoring
Có thể lưu:
- prompts
- responses
- embeddings
- logs

ngoài Việt Nam.

---

## Kết luận PDPL

### PDPL áp dụng:
YES (gần như chắc chắn)

### CTIA / hồ sơ đánh giá tác động chuyển dữ liệu:
CÓ KHẢ NĂNG YES

Đặc biệt vì:
- xử lý dữ liệu doanh nghiệp regulated
- có khả năng cross-border processing
- dùng external AI providers
- có audit/compliance implication

---

## Mức độ rủi ro dữ liệu

| Thành phần | Mức |
|---|---|
| Cross-border transfer | Cao |
| Enterprise confidential data | Cao |
| Personal data exposure | Trung bình |
| AI-generated incorrect output | Cao |
| Compliance impact | Cao |

---

## Nghĩa vụ compliance dự kiến

### Cần chuẩn bị:
- Privacy Notice
- Data Processing Agreement (DPA)
- Data retention policy
- Vendor/subprocessor disclosure
- Incident response process
- Human oversight policy
- Audit logging

### Enterprise khách hàng sẽ hỏi:
- dữ liệu lưu ở đâu?
- OpenAI có train model không?
- retention bao lâu?
- có transfer ra US không?
- ai chịu trách nhiệm khi AI sai?
- có audit trail không?
- có human approval workflow không?

---

# 5. Câu hỏi 3: Tầng rủi ro Luật AI VN?

## Phân loại
TRUNG BÌNH → GẦN CAO

---

## Lập luận

TrustLayer AI không trực tiếp:
- chẩn đoán y tế
- quyết định tín dụng
- tuyển dụng
- hành pháp

nên chưa thuộc nhóm “high-risk AI core decision systems”.

Tuy nhiên hệ thống:
- hoạt động trong ngành regulated
- monitor AI outputs
- ảnh hưởng operational decisions
- tham gia compliance workflow
- xử lý dữ liệu nhạy cảm doanh nghiệp
- ảnh hưởng trust & deployment decisions

Ngoài ra:
- Human Review routing
- compliance accountability
- audit traceability

khiến hệ thống có mức governance impact cao.

---

## Đánh giá theo use-case

| Use case | Tầng |
|---|---|
| Banking RAG monitoring | Gần Cao |
| Insurance AI governance | Gần Cao |
| Enterprise chatbot QA | Trung bình |
| Internal observability | Trung bình |

---

## Nghĩa vụ tương ứng dự kiến

### Governance
- AI risk management
- model evaluation records
- incident management

### Transparency
- explainability
- audit trail
- logging

### Human oversight
- escalation workflow
- human approval
- review queue

### Technical controls
- hallucination detection
- monitoring
- rollback capability

### Compliance controls
- retention policy
- access control
- security review

---

# 6. Procurement & Vendor Risk Reality

## Enterprise concern lớn nhất

Khách hàng regulated sẽ đánh giá:

| Câu hỏi | Tại sao quan trọng |
|---|---|
| Có pháp nhân VN không? | legal enforceability |
| Có local support không? | incident response |
| Dữ liệu có ra nước ngoài không? | PDPL risk |
| Có audit trail không? | compliance |
| Có human oversight không? | operational accountability |
| Có AI governance framework không? | regulatory readiness |

---

## Risk lớn nhất commercial

TrustLayer AI có thể bị reject không phải vì:
- model quality

mà vì:
- legal review
- procurement
- vendor onboarding
- data transfer concerns
- security assessment

---

# 7. Recommended Compliance Roadmap

## 0–30 ngày
- Data flow mapping
- Privacy Notice
- DPA draft
- Vendor inventory
- OpenAI transfer documentation

## 30–90 ngày
- AI governance policy
- Human oversight SOP
- Incident logging
- Audit trail
- Security questionnaire package

## 90–180 ngày
- Local legal entity / partner
- Cross-border transfer assessment
- Compliance reporting layer
- Enterprise-ready audit package

---

# 8. 4 deadlines đã note vào Notion

- [ ] 1/1/2026 — PDPL + DTI Law hiệu lực
- [ ] 1/3/2026 — Luật AI VN hiệu lực
- [ ] 2/8/2026 — EU AI Act high-risk obligations
- [ ] 1/3/2027 — Hết giai đoạn ân hạn

---

# 9. Executive Summary

## Territorial Scope hiện tại

| Framework | Áp dụng |
|---|---|
| PDPL Việt Nam | YES |
| Cross-border transfer obligations | LIKELY YES |
| EU AI Act | NOT YET |
| VN AI Law | YES |
| Enterprise AI Governance obligations | YES |

## Overall compliance risk
TRUNG BÌNH → CAO

## Vì sao?
Không phải vì TrustLayer trực tiếp ra quyết định thay con người,
mà vì:
- phục vụ ngành regulated
- tham gia governance workflow
- xử lý enterprise AI risk
- liên quan audit & accountability
- có cross-border AI processing