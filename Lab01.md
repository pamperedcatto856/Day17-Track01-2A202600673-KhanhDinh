# Day17-Track01-2A202600673-KhanhDinh

So sánh codebase hiện tại với 3 cách test rẻ
Ba cách rẻ tập trung vào một câu hỏi: “Tách AI khỏi tính tiền có giải quyết đúng nỗi đau không?”
Codebase SMEvent AI Copilot trả lời câu đó bằng sản phẩm chạy được end-to-end, không chỉ bằng thí nghiệm.

Bản đồ nhanh: codebase đã “nuốt” phần nào của 3 cách rẻ?

\begin{table}[]
\begin{tabular}{lllll}
Thành phần                     & Cách 1: Sheet + VLOOKUP & Cách 2: Concierge        & Cách 3: Batch LLM vs rule & Codebase hiện tại                                    \\
Engine tính tiền deterministic & Công thức Sheet         & calc\_service.py qua CLI & Không cần                 & calc\_service.py + test\_calc.py                     \\
Parse yêu cầu tự nhiên         & Nhập tay                & Người đọc + nhập         & So sánh parser            & ai\_service.py (LLM + fallback\_rule\_based\_parser) \\
Giao diện sales                & Sheet                   & Zalo + copy-paste        & Scripts                   & Streamlit + frontend-web                             \\
Luồng đặt sảnh                 & Không có                & Không có                 & Không có                  & Tab booking + SQLite                                 \\
Chứng minh cho stakeholder     & Bảng số                 & Email/PDF thủ công       & Bảng accuracy             & EVAL\_EVIDENCES.md + screenshot                     
\end{tabular}
\end{table}

Codebase đã tích hợp ý tưởng của cả 3 cách (đặc biệt Cách 1 và 3), nhưng mở rộng thành sản phẩm thay vì dừng ở bài test.

1. So với Cách 1: Spreadsheet + VLOOKUP
Codebase đang làm gì tương đương
calc_service.py về bản chất là Sheet đã code hóa:

Tra giá từ data/nguyendinh_flat_prices.json (tương đương VLOOKUP)
Phụ thu dưới 10 mâm, VAT 8%, chiết khấu — logic nghiệp vụ giống công thức Excel
test_calc.py khóa từng con số (8 mâm → phụ thu 500k, v.v.)
Ưu điểm codebase so với Sheet
Ưu điểm	Giải thích
Tự động hóa end-to-end
Sales không cần mở Sheet, tra bảng, copy số — chat → báo giá → PDF/HTML trong một luồng.
Giảm lỗi thao tác
Sheet vẫn sai nếu chọn sai dòng menu hoặc gõ nhầm công thức; engine chỉ nhận JSON đã parse và luôn chạy cùng một logic.
Chỉnh sửa có kiểm soát
Tab báo giá + recalculate_quote — sửa số lượng/chiết khấu rồi backend tính lại, không phải sửa công thức tay.
Mở rộng nghiệp vụ
Booking sảnh, capacity check, lưu proposal SQLite — Sheet không làm được mà không thêm nhiều tab/macros.
Có test tự động
test_calc.py, test_api.py chạy lại được; Sheet phụ thuộc người kiểm tra tay.
Nhược điểm codebase so với Sheet
Nhược điểm	Giải thích
Chi phí build & vận hành cao hơn nhiều
FastAPI + Streamlit + DB + (tuỳ chọn) LLM API — Sheet là 1–2 ngày, ~0đ.
Chậm hơn khi validate giả thuyết thuần tài chính
Nếu nghi ngờ chỉ là “sales có tin số máy tính ra không?”, Sheet đủ trả lời trong tuần đầu; codebase mất vài tuần mới có demo tương đương.
Sales/admin khó tự sửa giá
Sheet: sửa một ô là xong. Codebase: phải sửa JSON hoặc chờ dev — PRD có Admin Panel nhưng chưa có UI quản lý giá thực sự.
Over-engineering cho MVP
Phần lớn giá trị của giả thuyết Hybrid nằm ở calc_service; phần Streamlit/booking/RAG (trong doc) chưa chắc cần ngay để chứng minh giả thuyết.
Kết luận ngắn: Codebase thắng Sheet về sản phẩm và tự động hóa; thua Sheet về tốc độ/chi phí khi mục tiêu chỉ là test “deterministic pricing có đúng không?”.

2. So với Cách 2: Concierge / Wizard of Oz
Codebase đang làm gì tương đương
Concierge = người chạy backend thay sales. Codebase tự động hóa vai người đó:

POST /api/proposal/generate (test_api.py đã cover)
Streamlit: nhập text → spinner → preview
Xuất HTML/PDF, lưu/khôi phục proposal, đặt lịch sảnh
Team đã có sẵn lớp concierge trong code: fallback_rule_based_parser chạy khi không có API key — tức là có thể vận hành kiểu “máy tính phía sau” mà không cần LLM.

Ưu điểm codebase so với Concierge
Ưu điểm	Giải thích
Scale được
Concierge 1 người/phòng sales; app phục vụ nhiều sales song song.
Thời gian phản hồi
PRD hướng tới ~30 giây; concierge thực tế thường 5–15 phút (đọc, nhập, gửi lại).
Nhất quán
Cùng parser + cùng engine → cùng quy tắc; concierge dễ áp dụng khác nhau giữa ca.
Bằng chứng sản phẩm
Investor/khách hàng thấy UI, tab, guardrail (Test Case 5 trong EVAL_EVIDENCES.md) — khó demo bằng Zalo + PDF gửi tay.
Tích hợp dữ liệu
Lưu proposal, booking conflict, capacity — concierge phải mở thêm Sheet/Calendar.
Nhược điểm codebase so với Concierge
Nhược điểm	Giải thích
Chưa validate workflow trước khi build
Concierge test “sales có dùng lại không?” với ~0 frontend. Codebase giả định workflow đúng rồi mới build UI — nếu sales không tin chatbot, đã lỡ đầu tư Streamlit.
Khó lấy feedback qualitative sớm
Concierge nghe trực tiếp: “số này sai vì khách VIP”, “cần thêm dòng X”. App chỉ thu feedback qua bug report hoặc demo có cấu trúc.
Phụ thuộc hạ tầng
Backend + frontend + DB phải chạy; concierge chỉ cần Python script + Zalo.
LLM = chi phí & rủi ro không cần thiết sớm
Concierge phase 1 thường dùng rule-based; codebase mặc định ưu tiên Gemini/OpenAI — tốn tiền và thêm biến số trước khi biết rule-based đã đủ chưa.
Kết luận ngắn: Codebase thắng khi cần sản ph�ẩm demo/pilot thật; thua nếu mục tiêu chỉ là học sales có adopt workflow mới không trước khi viết UI.

3. So với Cách 3: Batch so sánh LLM vs rule-based
Codebase đang làm gì tương đương
Codebase đã có cả hai parser trong ai_service.py:

LLM (Gemini / OpenAI / Anthropic)
fallback_rule_based_parser khi LLM fail hoặc không có key
Nhưng chưa có bài test có hệ thống như Cách 3:

Không có bộ ~20 câu gold standard
Không có script so % field đúng LLM vs rule-based
test_api.py chỉ assert subtotal > 0, không assert parse đúng từng field
Không đo chi phí API / câu
Ưu điểm codebase so với batch test thuần
Ưu điểm	Giải thích
LLM gắn vào luồng thật
Batch test chỉ so JSON; codebase còn timeline, bot_response, venue suggestion, recalculate, export — LLM phục vụ trải nghiệm, không chỉ accuracy bảng.
Fallback production-ready
Cách 3 là thí nghiệm offline; codebase đã wiring fallback vào parse_client_request — app vẫn chạy khi hết API key.
Hội thoại nhiều lượt
chat_history, previous_state, “thêm 10 mâm” — batch test thường chỉ câu đơn; codebase test hành vi chat thực tế hơn (qua E2E manual).
Guardrail thực chiến
Test Case 5 (prompt ngoài phạm vi) — batch parser comparison không cover an toàn sản phẩm.
Nhược điểm codebase so với batch test
Nhược điểm	Giải thích
Không biết LLM có đáng tiền không
Cách 3 trả lời rõ: “rule-based đủ 80% case → chưa cần trả API”. Codebase đã build LLM path mà thiếu số liệu so sánh.
Khó debug regression parse
Một thay đổi prompt/model làm hỏng parse — không có gold dataset thì chỉ phát hiện qua demo tay (EVAL_EVIDENCES.md).
Chi phí ẩn
Mỗi lần dev test trên Streamlit = gọi LLM thật; batch test kiểm soát 20 câu × vài model rồi mới scale.
Doc vs thực tế
PROJECT_SUMMARY.md nói RAG/ChromaDB; grep backend không có Chroma — một phần “AI phức tạp” trong doc chưa được validate bằng cách rẻ tương ứng.
Kết luận ngắn: Codebase thắng về tích hợp và fallback; thua về bằng chứng khoa học cho quyết định “có cần LLM ngay không?”.

Tổng hợp: codebase so với 3 cách rẻ
⚠️
Mermaid Syntax Error
Tiêu chí	3 cách rẻ (trung bình)	Codebase SMEvent
Thời gian tới insight đầu tiên
0.5–5 ngày
Vài tuần
Chi phí vận hành
~0–thấp
LLM API + dev + hosting
Chứng minh tính tiền đúng
✅ Rất rõ (Cách 1)
✅ Rất rõ (test_calc.py)
Chứng minh LLM cần thiết
✅ Rõ (Cách 3)
⚠️ Chưa có số liệu
Chứng minh sales adopt
✅ Rõ (Cách 2)
⚠️ Chỉ qua 5 case manual
Demo cho investor/khách
⚠️ Yếu
✅ Mạnh (UI + E2E + ảnh)
Tự phục vụ sau pilot
❌
✅ (nếu ổn định)
Admin tự cập nhật giá
✅ Sheet thắng
❌ Chưa có admin UI
Đánh giá thẳng: codebase đang ở đâu?
Điểm mạnh chiến lược

Giả thuyết Hybrid được implement đúng kiến trúc: parse (ai_service) tách khỏi tính tiền (calc_service) — không phải ChatGPT wrapper bịa giá.
Có lớp bảo v� tài chính (unit test + recalculate + capacity booking).
Có bằng chứng demo (EVAL_EVIDENCES.md) vượt xa 3 cách rẻ về mặt “nhìn thấy được sản phẩm”.
Điểm yếu so với quy trình lean

Team nhảy thẳng tới sản phẩm trong khi 3 cách rẻ vẫn có thể chạy song song trên cùng repo (calc_service + fallback_rule_based_parser đã sẵn).
Thiếu evaluation harness (Cách 3) → khó biết LLM/RAG có justify chi phí không.
Một phần scope doc (RAG, Supabase multi-tenant, PDF native) vượt mức cần để validate giả thypothesis ban đầu → rủi ro over-build.
