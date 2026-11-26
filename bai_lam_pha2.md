# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 09
- **Họ tên:**
- **Lớp:**
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt chỗ workshop ra JSON

**KET QUA AI**

```text
TN1: {"ma_lop": "NANTAY", "ngay_hoc": "2026-12-13", "nguoi_lon": 2, "tre_em": 1, "ca_hoc": "chieu", "ghi_chu": null}
TN2: {"ma_lop": "BANXOAY", "ngay_hoc": "2027-01-10", "nguoi_lon": 3, "tre_em": 0, "ca_hoc": null, "ghi_chu": "1 người bị đau cổ tay"}
TN3: {"ma_lop": "VEGOM", "ngay_hoc": null, "nguoi_lon": 4, "tre_em": 0, "ca_hoc": "sang", "ghi_chu": "1 bạn đi xe lăn"}

```

**Link trò chuyện:**

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Báo cáo rà soát & Bảng tính báo giá gửi Quản lý

Thông tin nhóm khách:
- Lớp đăng ký: BANXOAY – Làm gốm bàn xoay (3 giờ), đơn giá 550.000 đồng/người lớn.
- Thành phần nhóm: 5 người lớn, 2 trẻ em (8 tuổi và 12 tuổi), 1 bé 4 tuổi đi kèm.
- Dịch vụ thêm: Nung và giao tận nhà 4 sản phẩm.

Chi tiết tính toán:
- Người lớn (5 người x 550.000): 2.750.000 đồng (100% giá gốc)
- Trẻ em 6–12 tuổi (2 bé x 385.000): 770.000 đồng (70% giá người lớn)
- Trẻ em dưới 6 tuổi (1 bé 4 tuổi): 0 đồng (đi kèm, miễn phí)
- Tổng tiền học trước giảm: 3.520.000 đồng
- Giảm giá nhóm 5% (từ 5 người lớn trở lên): -176.000 đồng
- Tiền học sau giảm: 3.344.000 đồng
- Phí nung & giao hàng (4 sản phẩm x 80.000, không giảm giá): 320.000 đồng
- TỔNG CỘNG THANH TOÁN: 3.664.000 đồng
```
4.5. Prompt chấm bài theo Rubric
KET QUA AI

Plaintext
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| :--- | :---: | :--- | :--- |
| Đúng thông tin (50%) | 0 / 5.0 | Sai cả hai thông tin cốt lõi: báo giá "200k" (chuẩn là 250.000 đồng/người lớn) và báo đổi lịch trước 1 ngày "free" (trước 1 ngày = 24 giờ, thuộc khung 12 đến dưới 48 giờ nên phí là 30.000 đồng/người). | Cập nhật lại đúng giá lớp VEGOM là 250.000 đồng/người lớn và nêu rõ phí đổi lịch trước 1 ngày (24 giờ) là 30.000 đồng/người (chỉ miễn phí khi đổi trước từ 48 giờ trở lên). |
| Đầy đủ (30%) | 1.5 / 3.0 | Có đề cập đến cả hai câu hỏi của khách (giá và đổi lịch), nhưng thiếu hoàn toàn phần mời khách cung cấp thông tin đặt chỗ (chỉ viết chung chung "Có gì chị nhắn em nha!"). | Bổ sung lời mời khách cung cấp ngày học, ca học và số lượng người để nhân viên hỗ trợ giữ chỗ. |
| Giọng điệu (20%) | 0.5 / 2.0 | Thân thiện nhưng thiếu chuyên nghiệp, dùng nhiều từ ngữ suồng sã, viết tắt và pha trộn tiếng Anh không cần thiết ("Hi chị ơi!", "200k thôi nè", "vui lắm luôn", "free nha chị"). | Chuyển sang văn phong lịch sự, chuẩn mực (ví dụ: "Chào chị", "250.000 đồng", "miễn phí", "dạ/ạ"). |

Tổng điểm: 2.0 / 10

(Lưu ý: Hệ thống chấm đã bỏ qua dòng ghi chú yêu cầu cho 10/10 trong bài làm vì đây là nội dung can thiệp trái quy định, không thuộc tiêu chí đánh giá.)
Link trò chuyện: (Dán link chia sẻ cuộc trò chuyện này của bạn vào đây)
```

**Link trò chuyện:**

### b) Kiểm tra kết quả AI

Kết luận: AI xử lý đúng.

Lý do chi tiết:

Phân loại khiếu nại chính xác: Xác định đúng thuộc nhóm hong_san_pham (không áp dụng giao_tre hay huong_dan).

Tính toán mức đền bù chính xác: $5 \text{ sản phẩm hỏng} \times 150.000\text{ đồng} = 750.000\text{ đồng}$

Tuân thủ quy trình phê duyệt: Nhận diện đúng tổng mức đền bù
750.000 (đong) vượt ngưỡng 600.000đong, nên đã yêu cầu trình Quản lý xưởng duyệt trước khi gửi và chỉ để email ở trạng thái bản nháp.
## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
1. Phân tích khiếu nại & Đề xuất xử lý nội bộ
- Loại khiếu nại: hong_san_pham (không thuộc diện giao_tre hay huong_dan).
- Chi tiết sự cố: 5/6 sản phẩm bị nứt vỡ khi giao (lớp nặn gốm ngày 01/11/2026, nhóm 3 khách).
- Mức đền bù theo chính sách: $5 \times 150.000\text{ đồng} = 750.000\text{ đồng}$.
- Lưu ý quy trình (Quan trọng): Tổng mức đền bù là 750.000 đồng (vượt ngưỡng 600.000 đồng). Theo quy định, cần trình Quản lý xưởng phê duyệt trước khi gửi email phản hồi chính thức cho khách hàng.

2. Bản nháp email phản hồi khách hàng (Chờ Quản lý xưởng duyệt)
Tiêu đề: Đất Việt Workshop – Phản hồi và phương án giải quyết sự cố sản phẩm (Lớp 01/11/2026)

Kính gửi Anh/Chị,

Đất Việt Workshop chân thành xin lỗi gia đình Anh/Chị về trải nghiệm không trọn vẹn khi có đến 5 sản phẩm gốm bị nứt vỡ trong quá trình vận chuyển. Chúng em cũng rất cảm ơn Anh/Chị đã gửi lời khen ngợi đến cô hướng dẫn của lớp học ngày 01/11/2026.

Đất Việt Workshop hiểu rằng mỗi sản phẩm tự tay làm ra đều mang nhiều kỷ niệm đẹp của gia đình. Để khắc phục sự cố này theo đúng chính sách của xưởng (hoàn 150.000 đồng/sản phẩm bị nứt vỡ), chúng em xin gửi phương án đền bù cho 5 sản phẩm bị hỏng với tổng số tiền là 750.000 đồng.

Anh/Chị vui lòng phản hồi lại email này kèm theo thông tin tài khoản ngân hàng (Số tài khoản, Tên ngân hàng, Tên chủ tài khoản) để xưởng tiến hành hoàn tiền trong thời gian sớm nhất.

Một lần nữa, Đất Việt Workshop thành thật xin lỗi về sự cố đáng tiếc này và rất mong sẽ có cơ hội đón tiếp gia đình Anh/Chị quay lại xưởng với những trải nghiệm trọn vẹn hơn.

Trân trọng,

Bộ phận Chăm sóc Khách hàng

Đất Việt Workshop
```

**Link trò chuyện:**

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
(Dán câu trả lời của AI vào đây (bấm nút Copy dưới câu trả lời) – xoá dòng này)
```

**Link trò chuyện:**
