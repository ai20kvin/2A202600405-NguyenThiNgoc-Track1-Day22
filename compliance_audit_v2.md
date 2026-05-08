# Compliance Audit v2 — TrustLayerAI (RAG / Enterprise Search)
**Date:** 08/05/2026

---

## Product overview
TrustLayerAI is an enterprise AI governance platform for RAG and Enterprise Search. It provides:
- retrieval validation
- hallucination detection
- trust scoring
- audit logging
- human review routing
- governance controls for enterprise AI outputs

This audit focuses on legal and compliance risks in marketing, data handling, vendor positioning, and risk classification.

---

## VI PHẠM 1: Overclaim về "eliminate hallucination"
- Luật áp dụng: BLHS / Điều 198
- Điều: Điều 198 Khoản 2 (thu lợi bất chính, thông tin sai sự thật)
- Bằng chứng trong sản phẩm: “TrustLayerAI eliminates hallucination in enterprise AI.”
- Pattern khớp với: Kera
- Hành động sửa:
  1. Chuyển claim sang wording giảm rủi ro: “helps reduce hallucination using retrieval grounding and governance controls.”
  2. Thêm ghi chú disclaimer rõ ràng: “RAG improves grounding nhưng không loại bỏ hoàn toàn hallucination.”
  3. Bổ sung evidence testing cho claim trước khi public.
- Deadline: 12/05/2026

---

## VI PHẠM 2: Guarantee "100% accurate enterprise answers"
- Luật áp dụng: BLHS / Điều 198
- Điều: Điều 198 Khoản 2
- Bằng chứng trong sản phẩm: “100% accurate enterprise answers.”
- Pattern khớp với: Kera
- Hành động sửa:
  1. Điều chỉnh wording thành: “Answer quality depends on source data and retrieval configuration.”
  2. Cập nhật tài liệu marketing để ghi rõ điều kiện: “quality subject to connected data sources and enterprise configuration.”
  3. Chuẩn bị một bảng evidence cho khách hàng về accuracy bounds.
- Deadline: 12/05/2026

---

## VI PHẠM 3: Phát ngôn “AI understands your enterprise knowledge”
- Luật áp dụng: BLHS / Điều 198
- Điều: Điều 198 Khoản 2
- Bằng chứng trong sản phẩm: “AI understands your enterprise knowledge.”
- Pattern khớp với: Kera
- Hành động sửa:
  1. Thay bằng wording an toàn: “AI retrieves and synthesizes enterprise knowledge from connected systems.”
  2. Xây dựng bản lưu ý rõ ràng với đội sales/marketing về wording cần tránh.
  3. Kiểm tra lại toàn bộ nội dung deck và landing page để xoá wording anthropomorphic.
- Deadline: 12/05/2026

---

## VI PHẠM 4: Không có hồ sơ DPIA / CTIA cho cross-border data transfer
- Luật áp dụng: PDPL 91/2025/QH15
- Điều: Điều 30 + Điều 8
- Bằng chứng trong sản phẩm: dùng OpenAI/API nước ngoài và khả năng lưu prompt/response logs ngoài Việt Nam.
- Pattern khớp với: CIC
- Hành động sửa:
  1. Hoàn thiện DPIA cho toàn bộ luồng dữ liệu: từ user request đến model response và audit logs.
  2. Làm CTIA nếu sử dụng OpenAI/Anthropic hoặc cloud nước ngoài.
  3. Bổ sung điều khoản vendor/subprocessor trong DPA.
- Deadline: 20/05/2026

---

## VI PHẠM 5: Thiếu phân loại rủi ro AI theo Luật AI VN Điều 9
- Luật áp dụng: Luật AI VN 134/2025/QH15
- Điều: Điều 9
- Bằng chứng trong sản phẩm: hệ thống phục vụ banking/insurance/regtech nhưng hiện chưa phân loại tầng và chưa có kế hoạch thông báo Bộ KH&CN.
- Pattern khớp với: Luật AI VN áp dụng cho AI governance
- Hành động sửa:
  1. Xác định chính xác TrustLayerAI là hệ thống “trung bình” hoặc “gần cao” theo Điều 9.
  2. Chuẩn bị bản phân loại rủi ro và gửi thông báo cho Bộ KH&CN nếu cần.
  3. Ghi nhận quy trình đánh giá rủi ro AI định kỳ.
- Deadline: 15/05/2026

---

## VI PHẠM 6: Vendor risk / third-party provider due diligence chưa đủ
- Luật áp dụng: BLHS / Điều 324 + PDPL
- Điều: Điều 324 Khoản 1-2 (rửa tiền/thu lợi bất chính gián tiếp) và PDPL Điều 30
- Bằng chứng trong sản phẩm: dùng OpenAI / Anthropic / cloud provider nước ngoài mà không có review điều khoản vendor, liability, dữ liệu ra nước ngoài.
- Pattern khớp với: Pips/Shark Bình
- Hành động sửa:
  1. Thực hiện vendor terms review với focus vào cross-border data transfer, liability, data retention và auditability.
  2. Thiết lập vendor risk matrix cho nhà cung cấp AI và hạ tầng.
  3. Xây dựng quy trình cảnh báo nếu vendor có đổi chính sách hoặc bị báo cáo abuse.
- Deadline: 18/05/2026

---

## VI PHẠM 7: Quảng cáo “enterprise-ready security” mà chưa có chứng cứ đủ
- Luật áp dụng: BLHS / Điều 198
- Điều: Điều 198 Khoản 2
- Bằng chứng trong sản phẩm: “Enterprise-ready security.”, “Secure AI for all enterprise data.”
- Pattern khớp với: Kera
- Hành động sửa:
  1. Thay bằng wording thực tế: “Designed with enterprise security controls such as RBAC, audit logging, and access policies.”
  2. Chuẩn bị một security evidence pack gồm: controls, certifications, scope.
  3. Đánh giá gap security với enterprise requirements và chỉ claim trên phạm vi có chứng minh.
- Deadline: 12/05/2026

---

# TOP 5 nghiêm trọng nhất
1. Overclaim “eliminate hallucination”
   - Sửa wording, bổ sung evidence, đào tạo team marketing.
   - Đặt check approval marketing cho claim AI.
   - Kiểm toán nội bộ trước khi công bố.

2. Thiếu DPIA / CTIA
   - Hoàn thiện DPIA, CTIA, DPA vendor.
   - Làm documentation cho cross-border transfer.
   - Xác định data flow và lưu trữ.

3. Thiếu phân loại rủi ro AI Luật AI VN
   - Xác định tầng rủi ro.
   - Gửi thông báo Bộ KH&CN nếu required.
   - Lập kế hoạch review hàng quý.

4. Vendor risk chưa đủ
   - Review vendor terms.
   - Thiết lập vendor risk dashboard.
   - Cập nhật khi vendor đổi chính sách.

5. Claim security/compliance without evidence
   - Làm audit trail claim evidence.
   - Giới hạn wording trong marketing.
   - Ghi rõ scope và điều kiện sử dụng.

---

# Kết luận nhanh
- TrustLayerAI có sản phẩm phù hợp với regulated enterprise, nhưng vẫn đang ở giai đoạn “governance readiness” chứ chưa đủ để claim “enterprise-grade” hoặc “100% secure.”
- Ưu tiên xử lý: marketing claim, DPIA/CTIA, phân loại Luật AI VN, vendor due diligence.
- File này nên dùng làm checklist review cho founder, CIO, CPO, và advisor pháp lý.
