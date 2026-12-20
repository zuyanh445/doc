# S0.1 - Quy trình test (Variable Validation)

**Trạng thái: CHƯA CHẠY. Chưa có kết quả thực tế nào.** Mọi giá trị "Expected" dưới đây là kỳ vọng, không phải kết quả.

## 0. Điều kiện

- Server test riêng, không phải production. Có quyền `mythicmobs.admin` (hoặc OP).
- Chỉ có MythicMobs Free. Không có file `FLOTEST_*` nào khác trong thư mục MythicMobs.
- Ghi lại (bắt buộc, điền vào `EVIDENCE_REPORT.md` mục 5):
  - `/version` (Paper và build Minecraft)
  - `/version MythicMobs` và `/mm version`

## 1. Cài đặt

Sao chép đúng hai file, giữ nguyên tên:

| Từ repo | Đến server |
|---|---|
| `plugins/MythicMobs/Mobs/FLOTEST_S01_Mobs.yml` | `plugins/MythicMobs/Mobs/FLOTEST_S01_Mobs.yml` |
| `plugins/MythicMobs/Skills/FLOTEST_S01_Skills.yml` | `plugins/MythicMobs/Skills/FLOTEST_S01_Skills.yml` |

## 2. Lệnh

| Mục đích | Lệnh |
|---|---|
| Nạp cấu hình | `/mm reload` |
| Kiểm tra mob đã nạp | `/mm mobs list` (phải có `FLOTEST_S01_Cow`) |
| Spawn | `/mm mobs spawn FLOTEST_S01_Cow` (chạy hai lần, ở hai vị trí cách nhau, gọi là bò A và bò B) |
| Dọn | `/mm mobs kill FLOTEST_S01_Cow` |

## 3. Các bước

**Bước 0.** Chạy `/mm reload`. Sao chép nguyên văn console. Kỳ vọng: không có ERROR/WARN nhắc tới `FLOTEST_`. Nếu có lỗi cú pháp, dừng lại và ghi log, không sửa cấu hình để "cho qua".

**Bước 1.** Spawn bò A và bò B. Kỳ vọng: mỗi lần một dòng `[S0.1][INIT] spawned and variables initialised`.

**Bước 2.** Chuột phải bò A (click 1). Kỳ vọng theo thứ tự in ra:

| Dòng chat | Kỳ vọng | Ghi chú |
|---|---|---|
| `[S0.1][K0] control line (no condition) printed` | Có | Không có dòng này thì `skill{}` hoặc `message{}` hỏng, mọi kết quả sau vô nghĩa |
| `[S0.1][P1] int=0 str=no clicks=0` | Thông tin | Nếu in nguyên `<caster.var...>` hoặc rỗng: placeholder trong message không chạy trên bản này |
| `[S0.1][P2] never-set default new=MISSING legacy=MISSING` | Thông tin | Ghi lại cú pháp nào hoạt động |
| `[C2]` | **FALSE** | Biến phạm vi SKILL không sống sang lần click sau |
| `[C1]` | **TRUE** | Biến SKILL thấy được trong skill con cùng cây |
| `[C4]` | **TRUE** | Click đầu tiên của bò A: clicks bằng 1 |
| `[A1]` | **TRUE** | INTEGER khởi tạo 0 bằng `varEquals value=0` |
| `[A2]` | **FALSE** | INTEGER khác 1 |
| `[A3]` | **TRUE** | STRING `no` bằng `value="no"` |
| `[A5]` | **FALSE** (ghi nhận) | So khớp phân biệt hoa thường. Nếu TRUE: không phân biệt hoa thường |
| `[A7]` | **FALSE** (ghi nhận) | Biến chưa từng set so với 0. Điểm rất quan trọng cho framework |
| `[B1]` | **TRUE** | `variableadd` rồi kiểm tra ngay trong cùng tick: thứ tự thực thi |
| `[B2]` | **TRUE** | `variablesubtract` đưa về 0 |
| `[B4]` | **FALSE** | Sau `variableunset` thì biến không còn bằng 9 |
| `[C3A]` | **TRUE** | Biến phạm vi TARGET trên người chơi, ngay sau khi set |
| `[B3]` (sau khoảng 1 giây) | **TRUE** | Giá trị còn nguyên sau 20 tick |
| `[C3B]` (sau khoảng 7 giây) | **FALSE** | Biến TARGET đã hết hạn sau `duration=100` tick |
| `run finished` | Có | |

Mỗi mục `[Xn]` phải in đúng **một** trong hai dòng `condition TRUE` hoặc `condition FALSE`. Không có dòng nào, hoặc có cả hai, là bất thường: ghi vào log và báo cáo, đừng đoán nguyên nhân.

**Bước 3.** Chờ ít nhất 9 giây (để `C3B` của click trước kết thúc), chuột phải bò A lần hai. Kỳ vọng: giống bước 2, **trừ `[C4]` là FALSE** (clicks bằng 2).

**Bước 4.** Chờ 9 giây, chuột phải bò B. Kỳ vọng: giống bước 2, `[C4]` là **TRUE**. Đây là bằng chứng biến phạm vi CASTER tách riêng theo từng mob.

**Bước 5.** Thu log: toàn bộ đoạn console từ `/mm reload` đến hết bước 4, kèm mọi WARN/ERROR. File gốc: `logs/latest.log`.

**Bước 6.** Dọn: `/mm mobs kill FLOTEST_S01_Cow`, xóa hai file, `/mm reload`.

## 4. Cách đọc kết quả

| Kết quả | Hệ quả cho Mordane |
|---|---|
| K0 không in | Dừng. Vấn đề nằm ngoài biến: sửa trước khi đánh giá gì khác |
| Cặp (Y,N) không in gì hoặc in cả hai | Cú pháp hoặc hành động điều kiện `false` không hoạt động như tài liệu. Chưa được dùng `false` trong framework |
| A7 in FALSE | Điều kiện trên biến chưa khởi tạo an toàn (không báo đúng) |
| A7 in TRUE hoặc có lỗi console | Cần `variableIsSet` hoặc luôn khởi tạo biến trước khi dùng |
| B1 FALSE | Có độ trễ giữa `variableadd` và điều kiện trong cùng cây skill: thiết kế "đặt khóa trước rồi kiểm tra" phải đổi |
| C2 TRUE | Biến SKILL rò rỉ giữa các lần chạy: không được dùng cho trạng thái tạm |
| C3B TRUE | `duration` của biến TARGET không hết hạn đúng: marker kết án không tự dọn |
| C4 TRUE ở click 2 | Biến CASTER không tách theo mob |
| P1/P2 in nguyên placeholder | Placeholder trong text không dùng được: chỉ dùng kênh điều kiện cho mọi quan sát |

## 5. Giới hạn đã biết của bài test

- Chỉ bao phủ biến trong một server chạy liên tục. Reload và restart thuộc S0.6, despawn và chunk unload thuộc S0.5.
- Bò A và B ở trong cùng một thế giới. Phạm vi WORLD và GLOBAL không được dùng bởi thiết kế hiện tại nên không được test.
- `variableIsSet`, mob `Variables:` và `/mm test cast` có trong tài liệu nhưng không cần cho thiết kế hiện tại nên không được test.
- Kiểm tra `delay` sau khi `@Trigger` đã chờ 140 tick chỉ ngầm được kiểm tra qua C3B. Nếu C3B không in thì ghi là bất thường chứ không kết luận.
- Người chơi phải đứng trong 30 block để thấy tin nhắn.
