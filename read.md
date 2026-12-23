# Game Quản Lý Nông Trại 3D — Tài Liệu Giới Thiệu & Concept

Tài liệu này tổng hợp ý tưởng, tính năng cốt lõi, hệ thống gameplay và trọn bộ **30 ảnh mô phỏng** của dự án game quản lý nông trại 3D. Toàn bộ ảnh gốc được lưu trữ tại thư mục Google Drive: [**ảnh mô phỏng game nông trại 3D**](https://drive.google.com/drive/folders/1Jps2IDHHsibhBrG5gOR0QlOeuJNfZU0g).

---

## 1. Tổng quan trò chơi

Người chơi bắt đầu từ một trang trại cũ kỹ (*Your Farm*) với bãi cỏ rậm, ngôi nhà gỗ, chuồng trại thủng mái và một chiếc máy kéo gỉ sét (Level 1, Day 1 - Spring, 500G). Thông qua các hoạt động canh tác, chăn nuôi, khai thác tài nguyên, chế biến nông sản, xây dựng mở rộng và giao thương với các khu vực lân cận (*Sunnyside Town*, *Whispering Woods*, *Rocky Mines*, *Coastal Pier*), người chơi từng bước phát triển trang trại thành một hệ thống nông nghiệp trù phú vận hành xuyên suốt **4 mùa (Xuân – Hạ – Thu – Đông)**.

## 2. Tính năng & Vòng lặp Gameplay cốt lõi

- **Trồng trọt & Quản lý đất đai:** Làm đất theo lưới ô vuông 3×3, gieo hạt, bón phân cải tạo đất (tăng +20% chất lượng nông sản), tưới nước thủ công hoặc dùng hệ thống vòi phun có hiển thị độ ẩm theo thời gian thực (*Soil Hydration*).
- **Chăn nuôi, Thủy cầm & Nuôi ong:** Chăm sóc bò sữa, cừu, gà, dê, vịt, ngỗng và nuôi ong lấy mật. Các chỉ số *Happiness*, *Comfort*, *Water Quality* và *Affection* ảnh hưởng trực tiếp đến năng suất và chất lượng sản phẩm (ví dụ: *Wildflower Honey - Gold Quality*, *Fine Wool*).
- **Cơ giới hóa & Mở rộng công trình:** Nâng cấp chuồng trại qua thợ mộc, đặt công trình mới bằng chế độ xây dựng lưới 3D có trục tọa độ và chế độ bắt dính (*Snapping grid*), đồng thời lái máy kéo kéo dàn cày 3 lưỡi trên cánh đồng rộng.
- **Nhà kính & Thích ứng thời tiết 4 mùa:** Vận hành nhà kính khung thép với hệ thống phun sương tự động, theo dõi nhiệt độ/độ ẩm (22°C–24°C, 65% humidity) và tiếp nhiên liệu cho lò sưởi sinh khối (*Biomass Heater*) để trồng cây trái vụ trong mùa đông tuyết rơi.
- **Khai thác, Hái lượm & Câu cá:** Chặt gỗ và hái quả trong rừng, đào quặng đồng/thạch anh trong hang mỏ nhiều tầng (*Mine Floor 4*), hoặc thư giãn câu cá hồi cầu vồng với mini-game giữ vùng xanh (*HOLD [Left Click] to Reel*).
- **Chế biến, Nấu ăn & Quản lý kho:** Ép hạt giống, làm phô mai, ủ mứt tại xưởng ngoài sân; nấu món ăn tăng thể lực (như *Pumpkin Soup* +75 Stamina) qua mini-game căn nhịp trong bếp; quản lý rương chứa đồ và balo với phím tắt sắp xếp/cất nhanh (`R`, `F`).
- **Kinh tế, Nhiệm vụ & Giao thương:** Bán hàng trực tiếp tại quầy *FARM FRESH* ở quảng trường hoặc bỏ nông sản vào thùng xuất hàng tổng kết cuối ngày; nhận nhiệm vụ từ bảng thông báo thị trấn; kết nối 5 tuyến giao thương trên bản đồ vùng.
- **Cộng đồng, Lễ hội & Cá nhân hóa:** Trò chuyện, tặng quà và nâng độ thân thiết với NPC (như thợ rèn Greg, thị trưởng Thomas, Lily); tham gia *Lễ Hội Thu Hoạch Mùa Thu*; nuôi thú cưng (chó Barnaby có kỹ năng *Fetch*), cưỡi ngựa lùa gia súc và tùy chỉnh trang phục/màu nhuộm kèm chỉ số cộng thêm.

## 3. Điểm nhấn hệ thống & Giao diện (UI / Engine 3D)

| Hệ thống | Chi tiết thiết kế thể hiện qua bộ ảnh |
| --- | --- |
| **Xây dựng lưới 3D** | Mô hình xem trước dạng hologram, trục tọa độ 3D, mũi tên xoay và bắt dính lưới (`[Q]`, `[E]`, `[Esc]`). |
| **Điều khiển tương tác** | Phím `E` tương tác bối cảnh (gieo hạt, vuốt ve, thu hoạch, cho ăn), `F` hành động phụ (huýt sáo lùa đàn, chơi cùng thú cưng, cất đồ), `W/A/S/D` lái máy kéo, `Space` căn nhịp nấu ăn. |
| **Thời tiết & Môi trường** | Chu kỳ 4 mùa rõ rệt, mưa lớn tạo vũng nước phản chiếu và đẩy độ ẩm đất lên 100%, tuyết phủ và mặt ao đóng băng vào mùa đông. |
| **Tiến trình nhân vật** | Hệ thống cấp độ, điểm kinh nghiệm (XP), cây kỹ năng & chuyên môn (*SKILLS & MASTERIES* với nhánh *Farming*, điểm *Skill Points*). |
| **HUD & Phản hồi trực quan** | Thanh năng lượng/máu, bản đồ nhỏ góc màn hình, đồng hồ mùa/ngày/tiền vàng, bảng thông tin vật nuôi/đất đai/nhà kính và thông báo cộng thưởng tức thời. |

## 4. Danh sách 30 ảnh mô phỏng

### Bộ 1: Các hoạt động cốt lõi (Ảnh 01–10)

1. **[01_Trang_Trai_Khoi_Dau.png](https://drive.google.com/file/d/1ZJRMFeYalpq2z5012tPzNpdOogtplkbT/view?usp=drivesdk)** — Nông dân đứng trước ngôi nhà gỗ, chuồng cũ thủng mái và máy kéo gỉ sét giữa bãi cỏ rậm. HUD: Level 1, Day 1 - Spring, 500G, nhiệm vụ dọn 10 bụi cỏ (0/10).
2. **[02_Gieo_Hat_Va_Tuoi_Cay.png](https://drive.google.com/file/d/1Bgg-PZxqDOIGRn6RAqp13qh2fx_wxSLQ/view?usp=drivesdk)** — Khu vườn ô vuông lưới sáng 3×3 trước nhà mái đỏ; Level 2, Spring 4, 720G, nhiệm vụ gieo cà rốt (3/6) và phím `E: Sow Seeds`.
3. **[03_Thu_Hoach_Nong_San.png](https://drive.google.com/file/d/15pti19UilO1OmcmHGoK8mu0qlECIsN0D/view?usp=drivesdk)** — Thu hoạch cà rốt phát sáng giữa vườn mùa hè (bí ngô, ngô, hoa hướng dương). HUD: Level 4, Day 12 - Summer, 2,450G, +50 XP, +20 Gold, đơn giao thị trưởng (12/15).
4. **[04_Chan_Nuoi_Gia_Suc.png](https://drive.google.com/file/d/1GdzyYXBQe6VdWhL0l32a_d127WC_sw2J/view?usp=drivesdk)** — Vuốt ve bò sữa Bessie giữa bãi cỏ rào gỗ cùng cừu và gà trước chuồng đỏ. HUD: Level 5, Spring 18, 4,800G, `Happiness: Max`, phím `E: Pet Bessie`.
5. **[05_Nang_Cap_Chuong_Trai.png](https://drive.google.com/file/d/1jGmp8_eSWDZe8oHGaSqgmCL0BiMW0JQO/view?usp=drivesdk)** — Nâng cấp *Large Barn (Level 2)* với giàn giáo và phần mái khung dây 3D trong suốt. Nguyên liệu: Wood 45/50, Stone 28/30, 2,000G / 2,500G.
6. **[06_Ban_Hang_Tai_Cho.png](https://drive.google.com/file/d/1ygmAZ2OlAngg61wZlAJA_WizVctCzbH9/view?usp=drivesdk)** — Quầy nông sản *FARM FRESH* tại quảng trường lát đá. HUD: 6,250G, tổng kết *TODAY'S SALES* (Carrot x15, Egg x10, Milk x3) và nút `Collect Earnings (+1,450G)`.
7. **[07_Nha_Kinh_Tu_Dong.png](https://drive.google.com/file/d/1sSzjhbExc9ZwsAkuUmaDAfDOHIE16TWE/view?usp=drivesdk)** — Nhà kính khung thép trồng dâu tây và quả mọng với giàn phun sương tự động (`Temp: 24°C - Humidity: 65% - Auto-water: ON`).
8. **[08_Khai_Thac_Khoang_San.png](https://drive.google.com/file/d/1O-eJGnRJfIHpc5BMtNleVaZWR6pXol-4/view?usp=drivesdk)** — Khai thác quặng đồng và thạch anh trong hang tối (*Mine Floor 4*). HUD: Level 7, thể lực 65/100, máu 90/100, +2 Copper Ore, +1 Quartz.
9. **[09_Cau_Ca_Thu_Gian.png](https://drive.google.com/file/d/1hCiFnjsz0B-thzBp83o_7nFpDWDCKfPV/view?usp=drivesdk)** — Câu cá hồi cầu vồng (*Rainbow Trout*) bên cầu gỗ lúc chiều vàng với thanh mini-game dọc (`HOLD [Left Click] to Reel`).
10. **[10_Le_Hoi_Thu_Hoach_Mua_Thu.png](https://drive.google.com/file/d/1njajmE4KDtKYplkz5rWO8z0PyiPw71hm/view?usp=drivesdk)** — Lễ hội thu hoạch ban đêm với đèn lồng, pháo hoa và bí ngô khổng lồ (*AUTUMN HARVEST FESTIVAL - 1st PLACE!*, thưởng +2,500G, Golden Trophy).

### Bộ 2: Hệ thống Gameplay & Engine 3D (Ảnh 11–30)

11. **[11_Che_Do_Xay_Dung_Luoi_3D.png](https://drive.google.com/file/d/1xARiljJ4BPXvKKfXQojY5jOPAcskk5tk/view?usp=drivesdk)** — Chế độ xây dựng *Chicken Coop (Tier 1)* dạng hologram trên mặt lưới xanh lá với trục tọa độ 3D và mũi tên xoay.
12. **[12_Thoi_Tiet_Mua_Va_He_Thong_Tuoi.png](https://drive.google.com/file/d/1NAWQxoqF8S8Wo6iBn5YQNrOQeACI9djf/view?usp=drivesdk)** — Ngày mưa lớn với vũng nước phản chiếu và 3 vòi phun tạo vòng xanh độ ẩm (*Heavy Rain - 100% Soil Hydration*).
13. **[13_Cay_Ky_Nang_Va_Chuyen_Mon.png](https://drive.google.com/file/d/151iSDiWr8YRdM1YrKEey625RF9BXnmGj/view?usp=drivesdk)** — Giao diện *SKILLS & MASTERIES* nhánh *Farming* (Level 8, XP 14,200/18,000, chọn *Master Cultivator* tăng 15% sản lượng cây hiếm).
14. **[14_Quan_Ly_Kho_Va_Tui_Do.png](https://drive.google.com/file/d/1N8bVUisNOrE4MKBQQwzMkO6vgieWRD3e/view?usp=drivesdk)** — Quản lý hai bảng lưới đồ (*FARM STORAGE CHEST #1* và *PLAYER BACKPACK*), xem vật phẩm *Golden Pumpkin* (180G), phím `R Sort`, `F Deposit All`, `Esc Close`.
15. **[15_Che_Bien_Va_Lam_Hat_Giong.png](https://drive.google.com/file/d/1gA_3nDwpruZKbcT3uXXuFbzauojSOhEJ/view?usp=drivesdk)** — Xưởng sân ngoài với máy ép hạt cà chua (00:25), máy ép phô mai và hũ ủ mứt.
16. **[16_Nau_An_Trong_Bep.png](https://drive.google.com/file/d/1qMTQtCb8YnLETyW8wOdc8h-gYBSBVkA6/view?usp=drivesdk)** — Giao diện *FARMHOUSE KITCHEN: COOKING* chế biến *Pumpkin Soup* (+75 Stamina) cùng thanh căn nhịp *Perfect!* (`Space Chop / Stir`).
17. **[17_Bang_Nhiem_Vu_Thi_Tran.png](https://drive.google.com/file/d/1acpp6kKIG4ChV4biirs-Jq6ruNfcsqnw/view?usp=drivesdk)** — Bảng *TOWN BULLETIN BOARD - REQUESTS* gồm 3 yêu cầu từ Mayor Thomas, thợ rèn Greg và Lily.
18. **[18_Giao_Tiep_NPC_Tho_Ren.png](https://drive.google.com/file/d/1J8beh72sYlW2hyOtUmkgvU9vBqg79Km9/view?usp=drivesdk)** — Hội thoại với thợ rèn Greg (độ thân thiết 3/5 tim), tặng bản thiết kế cuốc chim nâng cấp và nút `[G] Give Gift`.
19. **[19_Nuoi_Ong_Va_Thu_Hoach_Mat.png](https://drive.google.com/file/d/1Jtx1qOLOzSya8wCwIF_SkFasfsCPoPYK/view?usp=drivesdk)** — Thu hoạch khung sáp ong dưới tán cây táo và hoa anh đào (*+2 Wildflower Honey - Gold Quality*, hồi 4 ngày).
20. **[20_Lai_May_Cay_Tren_Dong.png](https://drive.google.com/file/d/1-jc6wy7mmLwzikQEMwEtxNr0TCBLqeYS/view?usp=drivesdk)** — Lái *Compact Tractor* kéo dàn cày 3 lưỡi (`Fuel: 78% | Durability: 92%`, điều khiển `W/A/S/D`).
21. **[21_Xen_Long_Cuu_Trong_Chuong.png](https://drive.google.com/file/d/1yo9IvQBPrwzo6pzlo_E3lkiMXwl_VcM5/view?usp=drivesdk)** — Xén lông cừu Cloudy trong chuồng gỗ hai tầng (`Shear 5 Sheep 3/5`, `Comfort: Max`, `+3 Fine Wool`).
22. **[22_Chat_Go_Va_Hai_Luom_Trong_Rung.png](https://drive.google.com/file/d/1sZ3xqLyZ0xsMSozPfa4-MYlowXn9scep/view?usp=drivesdk)** — Chặt thân thông đổ (*Pine Log 70/100 HP*, +4 Lumber, +1 Pine Resin) và hái quả mọng (`E Forage Wild Berries`).
23. **[23_Bon_Phan_Va_Cai_Tao_Dat.png](https://drive.google.com/file/d/1ReOOgw6vqhjPWS9EBeb5lxZIaiIduTnp/view?usp=drivesdk)** — Bón phân cải tạo đất với bảng *Soil inspection* (độ ẩm 80%, `Fertilized Quality +20%`, tiến độ 18/20 ô).
24. **[24_Thung_Xuat_Hang_Va_Tong_Ket_Ngay.png](https://drive.google.com/file/d/1QwXG363pHQwr9Jg5YCW3gtaF2cPIokGL/view?usp=drivesdk)** — Thùng xuất hàng buổi tối (8:30 PM) tổng kết Giant Pumpkin x5, Wildflower Honey x3, Egg x12 với doanh thu +2,500G!.
25. **[25_Suoi_Am_Nha_Kinh_Mua_Dong.png](https://drive.google.com/file/d/1dlRK5yAkWJhpfwdUnI8L10r4VXnWkpMY/view?usp=drivesdk)** — Tiếp củi cho lò sưởi *Biomass Heater* (`Fuel: 90% | Greenhouse Temp: 22°C`) cạnh nhà kính giữa mùa đông tuyết rơi.
26. **[26_Cuoi_Ngua_Chan_Dan_Gia_Suc.png](https://drive.google.com/file/d/1bl_4oZFCMsUQFVXfsA6B80nOzGwh-VZS/view?usp=drivesdk)** — Cưỡi ngựa nâu Chestnut lùa đàn bò cừu qua thảo nguyên (`Gallop Stamina`, `[F] Whistle (Herd)`).
27. **[27_Choi_Cung_Thu_Cung_Nong_Trai.png](https://drive.google.com/file/d/1M6AO-Zgxtp2wE9kkPcBtLLGupEXE51sC/view?usp=drivesdk)** — Chơi cùng chó Barnaby trước thềm nhà gỗ (`Affection` 5 tim, kỹ năng *Fetch Level 3*).
28. **[28_Ao_Vit_Va_Cho_Thuy_Cam_An.png](https://drive.google.com/file/d/1zXOAqpdWTbT_KZs4z6NqvfLXIPWwttF8/view?usp=drivesdk)** — Cho đàn vịt, ngỗng ăn tại *Duck Pond* (`Population: 6/10, Water Quality: Pristine`).
29. **[29_Tuy_Chinh_Trang_Phuc_Nhan_Vat.png](https://drive.google.com/file/d/1nLTaqF2shY9I751u_zAQJ3P3fEEhqFmx/view?usp=drivesdk)** — Giao diện *WARDROBE & CUSTOMIZATION* với bục xoay 3D, bảng màu nhuộm và thẻ *Farmer's Overalls* (+10% Stamina, +5 Farming).
30. **[30_Ban_Do_Vung_Va_Giao_Thuong.png](https://drive.google.com/file/d/1uxJA9ZeEI1-l6trHi7O1KrigwYs3qogw/view?usp=drivesdk)** — Bản đồ vùng 3D kết nối *Your Farm*, *Sunnyside Town*, *Whispering Woods* (khóa), *Rocky Mines*, *Coastal Pier* (độ tin cậy 65%, tuyến giao thương 3/5).

## 5. Ghi chú rà soát ảnh concept trước khi đưa vào phát triển thật

Một số chi tiết nhỏ do AI sinh ảnh gây ra cần chỉnh lại khi dựng UI/asset thực tế trong engine:

- **Ảnh 02:** Nhân vật đang thực hiện đồng thời thao tác cuốc và tưới nước.
- **Ảnh 13:** Tên kỹ năng *Speedy Hoe* bị lặp ở hai ô khác nhau trong cây kỹ năng.
- **Ảnh 23:** Một bao phân bị lỗi hiển thị chữ.
- **Ảnh 28:** Gợi ý phím `E Feed Waterfowl` và cụm HUD cấp độ/ngày bị lặp đôi.
- **Ảnh 29:** Một mục con trong menu trang phục bị lỗi chữ (`FOOCBOARS`).
