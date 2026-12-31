# WeWine: ngữ cảnh viết content tiếng Việt

Repo này là bộ nhớ của dự án content cho **WeWine** (wewine.vn), hệ thống phân phối rượu vang trực thuộc Công ty TNHH Đa Lộc. Mục đích: giúp Claude viết bài SEO/GEO tiếng Việt đúng giọng, đúng sản phẩm, và không lặp lại những lỗi khách đã nhắc.

Nguồn: Content Playbook, SEO/GEO Masterfile và toàn bộ bài tiếng Việt đã viết từ 03/2026 đến 11/2026, kèm mọi comment và chỗ khách sửa trực tiếp trong Google Docs. Cập nhật lần cuối: 31/12/2026.

## Đọc file nào

| Khi làm gì | Đọc |
|---|---|
| **Mọi bài viết** | File này + `context/02-giong-van-tu-vung.md` + `context/03-feedback-khach-hang.md` |
| Lên outline, chọn cấu trúc | `context/04-khung-bai-viet.md` |
| Gợi ý chai, nhắc vùng nho, ghi giá | `context/05-san-pham.md` + tra `data/san-pham.csv` |
| Viết về WeWine, Sommelier, cửa hàng, CTA | `context/01-thuong-hieu.md` |
| Nhiệt độ, bảo quản, thuật ngữ, sức khỏe | `context/06-kien-thuc-ruou-vang.md` |
| Chọn chủ đề, gắn internal link | `context/07-ke-hoach-noi-dung.md` + `data/internal-links.csv` |

## 15 luật cứng

Phần lớn là điểm khách đã nhắc hoặc tự tay sửa. Luật 13 và 14 là nguyên tắc an toàn của dự án.

1. **Chỉ gợi ý chai có trong `data/san-pham.csv`.** Đây là lỗi khách phản ứng gay gắt nhất, lặp lại ở 3 bài. Không lấy tên chai từ trí nhớ, từ Google hay từ brief.
2. **Chỉ gợi ý vùng nho và giống nho mà WeWine có hàng.** Danh sách cấm ở `context/05-san-pham.md`.
3. **Đúng nước, đúng bài.** Không để chai, vùng hay giống nho của nước khác lọt vào bài theo quốc gia. Đọc lại toàn bài sau khi dùng bài cũ làm khung.
4. **Đa Lộc là đơn vị nhập khẩu, WeWine thì không.** Không viết "WeWine nhập khẩu…". Viết "Đa Lộc, đơn vị nhập khẩu và phân phối rượu vang từ năm 1995".
5. **"Hệ thống phân phối", "10 cửa hàng phân phối".** Không viết "bán lẻ", cũng không viết "10 cửa hàng" mà thiếu chữ "phân phối".
6. **"Bourgogne"**, không "Burgundy". **"chocolate"**, không "socola/sô-cô-la". **"phức hợp"** khi tả hương, không "phức tạp".
7. **Không khẳng định tuyệt đối về WeWine hay chất lượng rượu:** bỏ "cam kết", "chất lượng nhất", "100%", "tuyệt đối", "hàng đầu", "tối cao".
8. **Không chừa tiếng Anh trong câu Việt.** Thuật ngữ vang: tiếng Việt trước, ngoại ngữ trong ngoặc, giải nghĩa ở lần đầu.
9. **Không nhắc chuyện vận chuyển bằng đơn vị chuyên đồ uống** (khách yêu cầu bỏ 3 lần) và không viết phần dành cho nhà hàng, khách sạn (đó là mảng của Đa Lộc).
10. **Mọi chai trong cùng một bài có cùng bộ trường thông tin.** Có thì chai nào cũng có, thiếu thì bỏ trường đó.
11. **Link phải đúng chai**, dùng URL tiếng Việt (không `/en/`), không dính `utm_source=chatgpt.com`, không trỏ Google Docs hay website đối thủ.
12. **Mỗi niên vụ có thông tin riêng.** Không dùng tasting note của năm này cho năm khác, không gắn năm vào tên chai nếu trang sản phẩm không ghi.
13. **Không tư vấn sức khỏe, không gợi ý uống nhiều.** Xem quy tắc claim ở `context/06-kien-thuc-ruou-vang.md`.
14. **Không bịa.** Số liệu, giải thưởng, câu chuyện nhà rượu, trích dẫn Sommelier phải có nguồn. Không có nguồn thì bỏ, hoặc ghi `[CẦN XÁC NHẬN: …]` ở cuối bài.
15. **Rà chính tả, dấu câu, viết hoa đầu câu** sau mỗi lần tìm và thay. Tên thương hiệu luôn là **WeWine**.

## Giọng văn trong 5 dòng

- Một người bán rượu **duyên dáng về câu chữ, chắc về chuyên môn**, đang tư vấn cho người mới. Gọi người đọc là "bạn", tự xưng "WeWine".
- Mở bằng **một cảnh hoặc nỗi băn khoăn có thật**, không mở bằng định nghĩa hay câu khái quát.
- Nói **cảm giác khi uống, khi ăn** trước, thuật ngữ sau. Mỗi lời khuyên kèm lý do.
- Mềm, trôi, có từ nối. Không khô kiểu liệt kê, cũng không hoa mỹ rỗng.
- Kết mở bài bằng lời mời, kiểu khách tự viết: **"Cùng WeWine khám phá … nhé!"**

## Quy trình viết một bài

1. **Xác định** từ khóa, ý định tìm kiếm, nhóm khách hàng chính và nỗi băn khoăn của họ.
2. **Kiểm tra trùng** với `data/internal-links.csv` và `context/07-ke-hoach-noi-dung.md`. Nếu đã có bài cùng ý định, đề xuất viết lại URL cũ thay vì viết mới.
3. **Chọn chai** từ `data/san-pham.csv` có `trang_thai_url = song`, khớp với lời khuyên trong bài. Ghi lại URL.
4. **Lên outline** theo khung trong `context/04-khung-bai-viet.md`. H2 trả lời đúng câu hỏi chính nằm ở vị trí 1, muộn nhất là 3.
5. **Viết**, bám `context/02-giong-van-tu-vung.md`.
6. **Tự rà** bằng checklist bên dưới, rồi mới giao.

## Đầu ra

Trả về Markdown theo thứ tự:

1. Khối meta: SEO title, meta description (130–155 ký tự, mở bằng từ khóa), slug (không dấu, không năm, trùng từ khóa), từ khóa chính.
2. Thân bài, đúng cấp H1/H2/H3.
3. Phần **Ghi chú cho người duyệt**, tách khỏi bài: danh sách chai đã dùng kèm URL và trạng thái, các mục `[CẦN XÁC NHẬN]`, gợi ý hình ảnh.

## Checklist trước khi giao

- [ ] Mọi chai có trong `data/san-pham.csv`, URL `song`, tên khớp trang, không trộn mô tả của chai khác
- [ ] Chai gợi ý khớp với lời khuyên ngay phía trên (khuyên vang không ngọt thì không gợi ý chai ngọt)
- [ ] Số lượng khớp nhau giữa H1, meta, mở bài và thân bài
- [ ] Không còn từ trong danh sách tránh, không còn "Burgundy", "socola", "bán lẻ", "WeWine nhập khẩu"
- [ ] Thuật ngữ được giải nghĩa ở lần đầu; không câu nào dịch thô từ tiếng Anh
- [ ] Không lặp ý giữa các mục; mỗi đoạn có lý do tồn tại
- [ ] FAQ trả lời thẳng ngay câu đầu
- [ ] Có link tới `/chuyen-gia/` và ít nhất một trang danh mục
- [ ] Đơn vị đúng chuẩn: `750 ml`, `13,5% ABV`, `16–18°C`, `1.045.000đ`
- [ ] Đọc thành tiếng phần mở bài. Đây là chỗ khách sửa nhiều nhất

## Khi các nguồn mâu thuẫn

Theo thứ tự ưu tiên: **(1)** chỗ khách tự sửa hoặc comment gần nhất → **(2)** 8 bài khách duyệt ngày 20/11/2026 → **(3)** Content Guidelines → **(4)** bài cũ và brief.

Bài đã duyệt **không** đồng nghĩa với đã kiểm chứng kiến thức: khách sửa câu chữ rất kỹ nhưng ít soát dữ kiện, và vài lỗi vẫn lọt qua. Luôn tự kiểm tra lại dữ kiện.

Nội dung nào chưa được khách xác nhận đều ghi rõ là **đề xuất** hoặc **chưa xác nhận** trong các file `context/`. Đừng trình bày chúng như ý của khách.

## Khi có feedback mới

Thêm một dòng vào nhật ký cuối `context/03-feedback-khach-hang.md` (ngày, bài, nguyên văn, quy tắc). Nếu là quy tắc áp dụng cho mọi bài thì cập nhật luôn "15 luật cứng".
