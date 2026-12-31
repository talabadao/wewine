# 05. Sản phẩm

## Quy tắc chọn chai

1. Tra trong `data/san-pham.csv`. Không có trong đó thì không gợi ý.
2. Chỉ dùng chai có `trang_thai_url = song`. Các trạng thái khác:
   - `loi_404`: trang đã mất, có thể đã ngừng bán. Không dùng.
   - `chuyen_huong`: URL đã đổi. Tìm URL mới trước khi dùng.
   - `chua_xac_minh`: có trong danh mục nhưng không thấy khi quét website. Phải mở trang kiểm tra.
3. Dùng **đúng tên trên trang sản phẩm**, không tự rút gọn hay đổi cách viết.
4. Mô tả hương vị phải lấy từ chính trang của chai đó. Lỗi đã gặp: dán mô tả vang trắng cho vang hồng, dán hương chanh bưởi cho vang đỏ.
5. Giá trong file là **giá tham khảo tại thời điểm xuất dữ liệu**. Ghi "Giá tham khảo" và nhắc người duyệt kiểm lại.
6. File không có thông tin tồn kho. Với chai cao cấp hoặc bài quà tặng, nhờ khách xác nhận còn hàng.

```bash
# Tìm vang đỏ Ý, trang còn sống
grep -i "Đỏ" data/san-pham.csv | grep ",Ý," | grep ",song$"
```

Các dòng có `nhan = chi_co_trong_sitemap` chỉ có tên và URL (lấy từ sitemap), cần mở trang để lấy thông tin.

## Chai chủ lực

Ưu tiên giới thiệu ở vị trí 1–2 và luôn gắn link, **khi hợp chủ đề**:

| Chai | Đặc điểm | Giá tham khảo | URL |
|---|---|---|---|
| Castillo de Monseran "30 Year Old Vines" Garnacha | Vang đỏ Tây Ban Nha, vị trái cây nổi bật, ít chát, dễ uống | 825.000đ | `/castillo-de-monseran-30-year-old-vines-garnacha/` |
| Le Grand Noir Les Reserves Rouge | Vang đỏ Pháp, Grenache và Syrah, việt quất, mâm xôi, mận chín. Khách gợi ý cho người nhận quà trẻ, cá tính | 1.045.000đ | `/le-grand-noir-les-reserves-rouge/` |
| Due Palme Selvarossa | Vang đỏ Ý, Negroamaro và Malvasia Nera, đậm đà, mứt anh đào, vani, cam thảo | 1.760.000đ | `/due-palme-selvarossa/` |

Cả ba đều là vang đỏ. Không cài vào bài hải sản sống, món cay, tráng miệng ngọt, hay bài "dưới 1 triệu" (chỉ Castillo hợp).

**Các chỉ định khác của khách:**

- Cabernet Sauvignon cho người mới: **Chateau Haut Madrac** (`/chateau-haut-madrac/`)
- New Zealand Sauvignon Blanc: **Nobilo Regional Collection** (`/nobilo-regional-collection/`), thay cho Astrolabe
- Mỹ: **Raymond R Collection Cabernet Sauvignon**, để đa dạng ngoài DeLoach. Quà cao cấp trên 6 triệu: Raymond Generations Cabernet Sauvignon
- Úc cao cấp: **St Hallett Old Block Shiraz**. Quà và tiếp khách: Tatachilla Shiraz Cabernet
- Danh sách nhà rượu tiêu biểu: Albert Bichot, Borie-Manoux, Tarapaca, Due Palme

**Opus One** (05–06/2026): khách báo niên vụ 2009 đã hết, 2013 còn nhiều, có thêm 2021 và 2013 chai 37,5 cl, giá thấp nhất khoảng 28.600.000đ. Luôn hỏi lại trước khi viết. Opus One là vang Mỹ, không đặt trong bài của nước khác.

## Không dùng

### Chai và nhãn WeWine không bán

Khách đã bắt lỗi: **Montes Alpha, Errazuriz, Casillero del Diablo, Frontera, Alamos, Trapiche, Santa Julia, Portillo, Argento, Finca Altamira, Liberty School.**

Vocab Library ghi không có: **Trivento** (đúng, không có trong danh mục) và Dona Paula Estate. Riêng Dona Paula Estate lại có 2 chai trong danh mục (Malbec, Pinot Noir), nên hỏi lại khách trước khi dùng. Các dòng Dona Paula khác như Los Cardos vẫn dùng bình thường.

Có trong brief lỗi, khách chưa nhắc nhưng cũng không thấy trong danh mục: Catena Zapata, Wind Racer, Treana, Austin Hope, Sadie Columella. "Robert Mondavi" là tên người, không phải dòng rượu để gợi ý.

### Vùng và giống nho không có hàng

| Nước | Không nhắc trong phần gợi ý | Dùng thay |
|---|---|---|
| Nam Phi | Pinotage (xóa hết), Stellenbosch, Swartland, Franschhoek, hạng "Reserve" | Simonsberg-Paarl (nhà Glen Carlou, nhà Nam Phi duy nhất) |
| Úc | Hunter, Eden, Clare, Yarra | Riverland (Banrock Station), McLaren Vale (Tatachilla), Barossa (St Hallett), Margaret River (Leeuwin Estate) |
| Argentina | Salta, Patagonia, San Juan, Bonarda | Mendoza (Norton, Dona Paula) |
| Tây Ban Nha | Priorat | Cariñena (Castillo de Monseran), Ribera del Duero (Protos), Rioja (La Rioja Alta) |
| Mỹ | Sonoma, Lodi nói chung | Napa, California, Russian River Valley (Raymond, DeLoach) |

Trang `/khu-vuc/` trên web có thể vẫn liệt kê vài vùng trên. Danh sách này theo lời khách, chụp ở thời điểm 05/2026. Danh mục có thể đã đổi, tra CSV để chắc chắn.

### Hạn chế

- **Domaine Faiveley:** khách gỡ khỏi bài 2 lần. Không chủ động gợi ý (xem mục F trong `03-feedback-khach-hang.md`).
- **Vang bịch (BIB):** hợp tiệc đông người, dã ngoại. Không dùng cho quà tặng hay tiếp khách.
- **Petaluma Evans Vineyard:** gần hết hàng từ 05/2026.
- **Vang Port:** không thấy trong danh mục. Có thể nhắc như kiến thức, vang ngọt cường hóa gợi ý Domaine Cazes Muscat de Rivesaltes.

## Khoảng giá

| Phân khúc | Mức giá |
|---|---|
| Phổ thông | 600.000–1.000.000đ |
| Trung bình | 1.000.000–3.000.000đ |
| Cao cấp | trên 3.000.000đ |

- Mốc thấp nhất trong bảng giá là **"dưới 600.000đ"**. Không ghi "dưới 500.000đ" hay "từ 300.000đ" (khách đã sửa).
- Cách viết thống nhất: `1.045.000đ`. Bài cũ trộn VND, VNĐ, ₫, "500k".
- Tính nhanh theo CSV: khoảng 55 sản phẩm dưới 600.000đ (gồm cả chai nhỏ và phụ kiện), giá trung vị khoảng 1,2 triệu.

## Quà tặng

- Người nhận trẻ, cá tính: Le Grand Noir.
- Sếp, đối tác: vang Pháp được chuộng cho mục đích này. Nên chọn chai có câu chuyện nhà rượu rõ ràng.
- Hộp quà của chai chủ lực thiết kế riêng nhưng **mua thêm**, không tặng kèm.
- Chọn theo **khẩu vị người nhận**, không theo giới tính.
