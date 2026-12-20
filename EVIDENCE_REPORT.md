# S0.1 - Evidence Report (Variable Validation)

**Trạng thái tổng: NOT TESTED.** Không có mục nào ở mức VERIFIED-IN-GAME. Báo cáo này chứa bằng chứng tài liệu và khung ghi kết quả test.

## 1. Trạng thái repository trước khi sửa

- Nhánh `main`, working tree sạch, khớp `origin/main`, commit `db5f0af`.
- Hai file đã có: `README.md` và bản `.docx` của design doc. Không bị sửa.
- Toàn bộ thay đổi nằm trong thư mục mới `validation/slice0/S0.1/`, trên nhánh `slice0/s0.1-variable-validation`.

## 2. Bằng chứng tài liệu

Nguồn là wiki MythicMobs chính thức (`wiki.mythiccraft.io/mythicmobs`), đọc ngày 19/12/2026. "VERIFIED-DOC" ở đây chỉ nghĩa là tài liệu hiện hành mô tả mục đó, không phải đã chạy được.

| Mục | Phân loại | Nguồn (ngày cập nhật trên trang) | Ghi chú |
|---|---|---|---|
| `setvariable`: `var/name/key`, `scope`, `type`, `value/val`, `duration`, `save`. Mặc định `type=INTEGER`, `scope=SKILL`, `save=false` | VERIFIED-DOC | `/skills/mechanics/setvariable` (19/08/2026) | `value` có alias `amount` và `a` |
| Kiểu INTEGER, STRING. Phạm vi SKILL, CASTER, TARGET, WORLD, GLOBAL | VERIFIED-DOC | `/Skills/Variables` (07/12/2026) | Tên biến không được chứa dấu chấm |
| `variableadd`, `variablesubtract` với `var`, `amount` trên biến số | VERIFIED-DOC | `/Skills/Variables` | Ví dụ trong tài liệu dùng DOUBLE, mục "Number" nói gồm cả INTEGER. Trang riêng của từng mechanic chưa đọc |
| `variableunset{var=}` | NEEDS VALIDATION | Liệt kê trong `/Skills/Variables`. Tên thuộc tính `var` chỉ thấy trong changelog 4.12 (cũ) | Có test (B4) |
| `varEquals` (alias của `VariableEquals`): `var`, `value`, `scope` | VERIFIED-DOC | `/skills/conditions/variableequals` (19/08/2026) | Aliases ghi: `variableeq`, `varequals`, `vareq`. Tài liệu không nói hành vi với biến chưa set, khác kiểu, hoặc khác hoa thường: NEEDS VALIDATION (test A5, A7) |
| Condition action `true` (mặc định) và `false` | VERIFIED-DOC | `/Skills/conditions` | `false`: skill không chạy nếu điều kiện đúng |
| Các khối `Conditions`, `TargetConditions`, `TriggerConditions` | VERIFIED-DOC | `/Skills/conditions` | |
| Biến SKILL truyền xuống skill con qua `skill{}` | VERIFIED-DOC | Ví dụ `Strike`/`IgnitionDamage` trên trang `setvariable` | Có test (C1, C2) |
| Biến TARGET hết hạn theo `duration` (tick) | VERIFIED-DOC cho thuộc tính, NEEDS VALIDATION cho thời điểm hết hạn | Trang `setvariable` | Có test (C3A, C3B) |
| `~onSpawn`, `~onInteract`, `@Self`, `@Trigger`, `@PIR{r=}` | VERIFIED-DOC | `/Skills/Triggers`, `/Skills/Targeters` | |
| `delay` | VERIFIED-DOC | Ví dụ `CrushingLeap` trên trang `leap` | Hành vi sau `delay` với `@Trigger` là NEEDS VALIDATION |
| `message{m=}` | VERIFIED-DOC | Ví dụ trên nhiều trang | |
| Placeholder biến `<caster.var.x>` trong text | Cú pháp VERIFIED-DOC. **Có dùng được trong Free hay không: NEEDS VALIDATION** | `/Skills/Variables` và trang Premium Features (xem mục 3) | Test P1. Kênh PASS/FAIL chính không dùng placeholder |
| Giá trị mặc định placeholder `<scope.var.x{default=...}>` | VERIFIED-DOC (bản hiện hành) | `/Skills/Variables` (07/12/2026) | Mirror cũ ghi `<...\|default>`: xem mục 3. Test P2 |
| Math và placeholder trong thuộc tính mechanic, ví dụ `damage{amount=<var> * 0.5}` | UNSUPPORTED (dấu hiệu Premium) | Trang `damage` ghi "Premium Example". Trang Premium Features liệt kê Math và Placeholders trong "most skills" | Không dùng trong S0.1. Ảnh hưởng thiết kế sau này |
| Điều kiện inline `?điều_kiện` | NEEDS VALIDATION, thiết kế né dùng | Lịch sử trang Premium Features có mục "Add In-Line target conditions". Một blog nói là tính năng Premium | Không dùng |
| `variableIsSet`, mob `Variables:`, `/mm test cast` | Tồn tại trong tài liệu, không cần cho thiết kế hiện tại | Variables, Commands | Không test |
| Lệnh `/mm reload`, `/mm mobs spawn <mob>`, `/mm mobs kill <mob>`, `/mm mobs list`, `/mm version` | VERIFIED-DOC | `/Commands-and-Permissions` (19/08/2026) | |
| `Type: COW` với `NoAI`, `Silent`, `AlwaysShowName`, `PreventOtherDrops` | VERIFIED-DOC | `/Mobs/Options` | |
| Tương thích của bản Free mới nhất với Paper 26.3 | NEEDS VALIDATION | Không tìm thấy tuyên bố trong tài liệu đã đọc | Ghi bản chính xác ở mục 5 |

## 3. Xung đột giữa các nguồn

1. **Cú pháp giá trị mặc định của placeholder.** Trang hiện hành (07/12/2026) ghi `{default=...}`. Một mirror cũ trên `git.mythiccraft.io` ghi `|default`. Config dùng cả hai trong test P2 để quan sát, và không dựa vào dạng nào trong thiết kế cho tới khi có kết quả.
2. **Placeholder trong skill có thuộc Premium không.** Trang Premium Features liệt kê "Math and Placeholders in most skills" là tính năng Premium. Các trang biến và `setvariable` lại dùng placeholder và phép toán trong ví dụ mà không gắn nhãn. Chưa rõ ranh giới. Hệ quả: thiết kế trước đây dùng `<caster.var.flo_count>` trong thông báo là rủi ro chưa được xác minh, và mọi quan sát trong S0.1 đi qua kênh điều kiện thay vì placeholder.
3. **Phạm vi `variableadd`.** Changelog 4.6 cũ nói chỉ dùng cho kiểu số. Trang hiện hành có ví dụ nối chuỗi. S0.1 chỉ dùng INTEGER nên không bị ảnh hưởng.

## 4. Thiết kế của bài test (tối thiểu)

- Một mob `FLOTEST_S01_Cow` (bò, không AI, không drop), chạy `FLOTEST_S01_Init` khi spawn và `FLOTEST_S01_Run` khi chuột phải.
- 31 skill trong một file: `Init`, `Run`, `K0` (control) và 14 cặp kiểm tra. Mỗi cặp gồm `_Y` (điều kiện đúng) và `_N` (cùng điều kiện với action `false`).
- Mechanic: `setvariable`, `variableadd`, `variablesubtract`, `variableunset`, `skill`, `message`, `delay`. Điều kiện: `varEquals`. Targeter: `@Self`, `@Trigger`, `@PIR`. Trigger: `~onSpawn`, `~onInteract`. Không có damage, summon, signal, particle hay Skript.
- File skill được sinh từ một bảng nhỏ để các cặp Y/N không lệch nhau. Script sinh nằm ngoài repo, bản YAML sinh ra là thứ được commit.
- Kiểm tra tĩnh đã chạy (không phải test trên server): PyYAML đọc được cả hai file, không trùng ID, mọi `skill{s=...}` đều trỏ tới skill tồn tại, mọi check có đủ cặp Y/N, các skill `_N` đều có action `false` và các skill `_Y` thì không. **Việc YAML hợp lệ không chứng minh MythicMobs nạp được hay chạy đúng.**

## 4b. Ma trận test

Cột Command và Config áp dụng cho mọi dòng: Config là `FLOTEST_S01_Skills.yml` + `FLOTEST_S01_Mobs.yml`, Command là chuỗi ở `TEST_PROCEDURE.md` mục 2 và 3.

| ID | Kiểm tra | Skill | Expected | Actual | Log | Status | Giới hạn |
|---|---|---|---|---|---|---|---|
| K0 | `skill{}` + `message{}` hoạt động | `K0` | Dòng control in ra | - | - | NOT TESTED | |
| A1 | INTEGER khởi tạo, `varEquals value=0` | `A1_Y/N` | TRUE | - | - | NOT TESTED | |
| A2 | INTEGER khác giá trị | `A2_Y/N` | FALSE | - | - | NOT TESTED | |
| A3 | STRING khởi tạo, `value="no"` | `A3_Y/N` | TRUE | - | - | NOT TESTED | |
| A5 | STRING hoa/thường | `A5_Y/N` | FALSE (ghi nhận) | - | - | NOT TESTED | Kết quả TRUE vẫn hợp lệ, chỉ cần ghi lại |
| A7 | Biến chưa set so với 0 | `A7_Y/N` | FALSE (ghi nhận) | - | - | NOT TESTED | Có thể ra lỗi console thay vì FALSE |
| B1 | `variableadd` rồi kiểm tra cùng tick | `B1_Y/N` | TRUE | - | - | NOT TESTED | |
| B2 | `variablesubtract` cùng tick | `B2_Y/N` | TRUE | - | - | NOT TESTED | |
| B3 | Giá trị còn sau 20 tick | `B3_Y/N` | TRUE | - | - | NOT TESTED | |
| B4 | `variableunset` | `B4_Y/N` | FALSE | - | - | NOT TESTED | |
| C1 | Biến SKILL thấy được ở skill con | `C1_Y/N` | TRUE | - | - | NOT TESTED | |
| C2 | Biến SKILL không rò sang lần click sau | `C2_Y/N` | FALSE | - | - | NOT TESTED | |
| C3A | Biến TARGET có hiệu lực ngay | `C3A_Y/N` | TRUE | - | - | NOT TESTED | |
| C3B | Biến TARGET hết hạn sau `duration=100` | `C3B_Y/N` | FALSE | - | - | NOT TESTED | Phải chờ 9 giây giữa hai click |
| C4 | Tách biến CASTER theo mob | `C4_Y/N` | Bò A click 1: TRUE. Bò A click 2: FALSE. Bò B click 1: TRUE | - | - | NOT TESTED | Cần hai bò |
| P1 | Placeholder biến trong message | `Run` | `int=0 str=no clicks=0` | - | - | NOT TESTED | Thông tin, không ảnh hưởng PASS/FAIL |
| P2 | Mặc định placeholder cho biến chưa set | `Run` | `MISSING` cho dạng hợp lệ | - | - | NOT TESTED | Thông tin |

## 5. Môi trường thực tế (điền khi test)

| Mục | Giá trị |
|---|---|
| `/version` | |
| `/version MythicMobs` | |
| `/mm version` | |
| Free hay Premium | |
| Người test và ngày | |

## 6. Phân loại tổng hợp sau S0.1

| Phân loại | Mục |
|---|---|
| VERIFIED-IN-GAME | Không có |
| VERIFIED-DOC | `setvariable` (thuộc tính), kiểu INTEGER/STRING, các phạm vi, `variableadd/subtract`, `varEquals` (thuộc tính), action `true/false`, các khối điều kiện, truyền biến SKILL xuống skill con, các trigger và targeter đã dùng, các lệnh `/mm` đã dùng |
| NEEDS VALIDATION | `variableunset`, hành vi `varEquals` với biến chưa set/hoa thường/khác kiểu, hết hạn `duration`, placeholder biến trong Free, mặc định placeholder, hành vi `delay` với `@Trigger`, tương thích Paper 26.3 |
| UNSUPPORTED | Math và placeholder trong thuộc tính mechanic (dấu hiệu Premium). Không dùng |

## 7. Điều S0.1 làm thay đổi trong design doc trước đây

- Design doc gắn VERIFIED-DOC cho nhóm `setvariable`/`varEquals` và đã ghi `varEquals` so sánh INTEGER bằng 0 là NEEDS VALIDATION. Nay mở rộng: hành vi với biến chưa set (A7) và hoa/thường (A5) cũng là NEEDS VALIDATION. Nhãn VERIFIED-DOC chỉ áp dụng cho tên và thuộc tính.
- Design doc dùng placeholder trong `sendactionmessage` (`<caster.var.flo_count>`): rủi ro mới, chờ P1.
- Design doc dùng `varEquals{...} false` làm phủ định: tài liệu xác nhận action `false`, chờ test các cặp Y/N.

## 8. Không nằm trong S0.1

Summon, `@Ring`, `@Parent`, signal, health trigger, lifecycle, reload (S0.2 đến S0.6), Verdict, phase, hạ tầng dùng chung.
