# 🎮 Cẩm Nang Thần Thú & Linh Thú — UniTuTien-Spirits

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Công Thức EXP & Chỉ Số Cộng Vào Nhân Vật

- **EXP lên cấp:** `EXP_Cần(level) = floor(80 × level^1.65)`
- **Chỉ số thực tế cộng vào MythicLib:**
  `Stat(level, stars) = (ChỉSốGốc + TăngTrưởng × (level - 1)) × HệSốSao`

---

## 2. 5 Thần Thú / Linh Thú Hộ Thể (`spirits.yml`)

| ID | Tên Thần Thú | Nguyên Tố | Chỉ Số Gốc (Lv.1) | Tăng Mỗi Cấp | Kỹ Năng Độc Quyền |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `THANH_LONG` | ✦ ĐÔNG PHƯƠNG THANH LONG ✦ | THUNDER | ATTACK_DAMAGE: +3.0, MOVEMENT_SPEED: +0.01 | — | **Cửu Thiên Thần Lôi:** |
| `CHU_TUOC` | ✦ NAM MINH CHU TƯỚC ✦ | FIRE | ATTACK_DAMAGE: +4.0, MAX_HEALTH: +10.0 | — | **Dục Hỏa Trùng Sinh:** |
| `BACH_HO` | ✦ TÂY PHƯƠNG BẠCH HỔ ✦ | WIND | ATTACK_DAMAGE: +5.0, ARMOR_PENETRATION: +10.0 | — | **Bạch Hổ Liệt Trảo:** |
| `HUYEN_VU` | ✦ BẮC HẢI HUYỀN VŨ ✦ | WATER | DEFENSE: +6.0, MAX_HEALTH: +25.0 | — | **Huyền Vũ Trọng Thuẫn:** |
| `CUU_VI_HO` | ✦ CỬU VĨ THIÊN HỒ ✦ | VOID | ATTACK_DAMAGE: +3.5, LIFE_STEAL: +5.0 | — | **Huyễn Cảnh Mê Hồn:** |

---

## 3. Đột Phá 6 Bậc Sao (`1★ → 6★`)

| Bậc Sao | Giới Hạn Cấp | Hệ Số Chỉ Số | Chi Phí Đột Phá Lên Bậc Này |
| :---: | :---: | :---: | :--- |
| **1★** | Cấp 10 | ×1.0 | Khởi đầu |
| **2★** | Cấp 20 | ×1.25 | 15,000 Xu + 5 Mảnh |
| **3★** | Cấp 30 | ×1.55 | 60,000 Xu + 15 Mảnh |
| **4★** | Cấp 40 | ×1.9 | 200,000 Xu + 35 Mảnh + 1 Hồn Thạch |
| **5★** | Cấp 50 | ×2.3 | 600,000 Xu + 80 Mảnh + 3 Hồn Thạch |
| **6★** | Cấp 60 | ×2.8 | 1,500,000 Xu + 150 Mảnh + 8 Hồn Thạch |

---

## 4. Lồng Ấp Trứng (5 Ô), 5 Loại Trứng & 3 Loại Thú Đan

### Chi Phí Mở 5 Ô Lồng Ấp (`/spirits ap`)
| Ô Lồng Ấp | Chi Phí Mở Khóa |
| :---: | :---: |
| Ô 1 | Miễn phí |
| Ô 2 | 50 Ngọc (PlayerPoints) |
| Ô 3 | 100 Ngọc (PlayerPoints) |
| Ô 4 | 200 Ngọc (PlayerPoints) |
| Ô 5 | 500 Ngọc (PlayerPoints) |

### 5 Loại Trứng Thần Thú (`items.yml`)
| ID | Tên Trứng | Vật Liệu | Tỉ Lệ Sao Nở | Thời Gian Ấp | Điều Kiện Hoạt Động |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `COMMON_EGG` | ✦ TRỨNG PHÀM THÚ ✦ | `TURTLE_EGG` (`CMD:41101`) | 1★ (85%) / 2★ (15%) | 10 phút | 20 quái · 10 quặng · 3 cá |
| `RARE_EGG` | ✦ TRỨNG LINH THÚ ✦ | `SNIFFER_EGG` (`CMD:41102`) | 2★ (80%) / 3★ (20%) | 20 phút | 40 quái · 20 quặng · 5 cá |
| `EPIC_EGG` | ✦ TRỨNG HUYỀN THÚ ✦ | `DRAGON_EGG` (`CMD:41103`) | 3★ (75%) / 4★ (25%) | 40 phút | 80 quái · 40 quặng · 10 cá |
| `LEGENDARY_EGG` | ✦ TRỨNG THIÊN THÚ ✦ | `DRAGON_EGG` (`CMD:41104`) | 4★ (70%) / 5★ (30%) | 1 giờ | 120 quái · 60 quặng · 15 cá |
| `GOD_DRAGON_EGG` | ✦ TRỨNG THÁI CỔ THẦN THÚ ✦ | `DRAGON_EGG` (`CMD:41105`) | 5★ (65%) / 6★ (35%) | 2 giờ | 200 quái · 100 quặng · 30 cá |

### 3 Loại Thú Đan Tăng EXP
| ID | Tên Thú Đan | Vật Liệu | EXP Cộng Thêm |
| :--- | :--- | :--- | ---: |
| `PET_FOOD_TIER1` | Sơ Cấp Thú Đan | `WHEAT` (`CMD:42001`) | +50 EXP |
| `PET_FOOD_TIER2` | Trung Cấp Dưỡng Hồn Đan | `GLOW_BERRIES` (`CMD:42002`) | +200 EXP |
| `PET_FOOD_TIER3` | Cửu Chuyển Hóa Hình Đan | `GOLDEN_CARROT` (`CMD:42003`) | +1,000 EXP |
