# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: 1
- Thành viên và ngành: Nguyễn Trần Tú Trân — Giáo dục / AI tutor; Phạm Thị Hồng Ngọc — Y tế / symptom checker / health assistant

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Giáo dục / AI tutor (Nguyễn Trần Tú Trân) | Cao — tác động trực tiếp đến điểm số, kỷ luật học thuật và cơ hội xét tuyển đại học; thuộc 6 lĩnh vực rủi ro cao theo QĐ 33/2026 | Opportunity loss (mất điểm, cơ hội xét tuyển) · Dignity loss (bị nghi oan gian lận, bất công) · Misinformation | Model (có căn cứ: chỉ số perplexity ở case GPT detectors, dữ liệu lịch sử trường và quy tắc lớp <15 học sinh ở case Ofqual); Giao diện UX và Safety system (giả thuyết ở case GPT detectors; có căn cứ một phần về thiếu bước chuyển người ở case Ofqual) | Cao — giáo viên, giảng viên hoặc hội đồng khảo thí phải rà soát bài gốc và có quyền gạt kết quả AI trước khi chốt điểm, kỷ luật hay xét tuyển |
| Y tế / symptom checker / health assistant (Phạm Thị Hồng Ngọc) | Cao — ảnh hưởng trực tiếp đến phân luồng chăm sóc, chẩn đoán và sức khỏe/tính mạng bệnh nhân; thuộc 6 lĩnh vực rủi ro cao theo QĐ 33/2026 | Injury (nguy cơ chậm trễ điều trị, suy giảm sức khỏe) · Opportunity loss (mất quyền tiếp cận chương trình chăm sóc chuyên sâu) · Misinformation | Model và dữ liệu huấn luyện (có căn cứ: dùng biến proxy chi phí y tế lịch sử thay cho nhu cầu sức khỏe thực tế); Giao diện UX và Safety system (giả thuyết: thiếu cảnh báo sai lệch giữa các nhóm bệnh nhân và thiếu bước kiểm tra lại bởi bác sĩ) | Rất cao — bác sĩ và nhân viên y tế phải trực tiếp thăm khám, xác nhận trước mọi quyết định phân luồng, chẩn đoán hoặc loại trừ bệnh nhân khỏi chương trình chăm sóc |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai ngành đều ở mức Cao (và đều nằm trong danh mục lĩnh vực rủi ro cao theo QĐ 33/2026), nhưng Y tế có mức độ rủi ro cấp bách và khó đảo ngược hơn vì chạm trực tiếp đến sức khỏe và tính mạng bệnh nhân; trong khi ở Giáo dục, một số sai sót vẫn có thể điều chỉnh lại sau công bố (như Ofqual đảo ngược điểm sau 4 ngày) dù vẫn gây tổn thương tâm lý lớn. | Thuật toán phân loại rủi ro y tế Optum (Phạm Thị Hồng Ngọc — Y tế / symptom checker / health assistant); Thuật toán chuẩn hóa điểm A-level của Ofqual 2020 (Nguyễn Trần Tú Trân — Giáo dục / AI tutor) |
| Harm nào hay lặp lại? | Opportunity loss (mất cơ hội tiếp cận nguồn lực chăm sóc y tế, điểm số hoặc xét tuyển đại học) và thiên lệch có hệ thống giữa các nhóm dân cư lặp lại ở cả hai ngành, dù người chịu hại đều không phải người trực tiếp vận hành hệ thống AI. | Công cụ phát hiện văn bản AI thiên lệch với người không phải bản ngữ (Nguyễn Trần Tú Trân — Giáo dục / AI tutor); Thuật toán phân loại rủi ro y tế Optum (Phạm Thị Hồng Ngọc — Y tế / symptom checker / health assistant) |
| Layer nào hay bắt đầu lỗi? | Model và dữ liệu/biến đại diện (proxy) là lớp có căn cứ rõ nhất trong các case của bàn (chỉ số perplexity, điểm lịch sử của trường, chi phí y tế lịch sử). Giao diện UX và Safety system cũng lặp lại nhưng phần lớn ở mức giả thuyết (do nguồn không công bố chi tiết thiết kế giao diện) hoặc thiếu ngưỡng chuyển người trước khi ban hành quyết định. | Công cụ phát hiện văn bản AI (Nguyễn Trần Tú Trân — Giáo dục / AI tutor); Thuật toán chuẩn hóa điểm A-level của Ofqual 2020 (Nguyễn Trần Tú Trân — Giáo dục / AI tutor); Thuật toán phân loại rủi ro y tế Optum (Phạm Thị Hồng Ngọc — Y tế / symptom checker / health assistant) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần human-in-the-loop và guardrail chặt nhất vì sai sót một lần có thể gây tổn hại sức khỏe khó khắc phục; đồng thời Giáo dục cũng bắt buộc phải có bước con người rà soát trước khi kỷ luật đạo văn hoặc hạ điểm hàng loạt để tránh đẩy gánh nặng khiếu nại sang học sinh và giáo viên. | Thuật toán phân loại rủi ro y tế Optum (Phạm Thị Hồng Ngọc — Y tế / symptom checker / health assistant); Thuật toán chuẩn hóa điểm A-level của Ofqual 2020 và Công cụ phát hiện văn bản AI (Nguyễn Trần Tú Trân — Giáo dục / AI tutor) |
