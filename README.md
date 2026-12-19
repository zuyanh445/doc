# doc
Boss Framework & Design Documents: Mordane, Rime Duelist, Gearwright
Thiết kế trước YAML · v0.1 · 19/12/2026 · chưa chạy thử trên server nào
0. Trạng thái và giới hạn
Tài liệu Florentino và Boss Catalog chưa có trong ngữ cảnh làm việc. Mọi Internal ID là dự kiến, chưa đối chiếu trùng. Khi có tài liệu, mâu thuẫn giữa các nguồn sẽ được báo cáo thay vì tự chọn.
VERIFIED-DOC: tên mechanic và attribute đã đọc trên wiki MythicMobs chính thức trong phiên này, không bị đánh dấu Premium. Không có nghĩa là đã test.
NEEDS VALIDATION (NV): chưa đọc đủ tài liệu, phụ thuộc phiên bản server, hoặc cần thử hành vi thực tế.
UNSUPPORTED: Premium theo wiki: origin=@targeter, custom damage type và damage modifier, particle dạng mob, chainmissile, AI goal/targeter có điều kiện.
Chỉ Mordane có YAML. Rime Duelist và Gearwright dừng ở thiết kế cho đến khi Mordane được test xong.
Wiki ghi health modifier dạng =65% chỉ chạy một lần. Framework không dựa vào đó: dùng <65% kèm biến khóa tường minh.
1. Framework dùng chung
1.1 Biến trạng thái chuẩn
Phạm vi caster, không lưu qua restart (mặc định save=false). Mọi so sánh dùng varEquals với giá trị chính xác, không dùng varInRange (NV).
Biến
Kiểu
Ý nghĩa
flo_phase
INTEGER 1..3
Nấc thang một chiều. Đồng thời là khóa chuyển phase
flo_busy
yes/no
Đang cast skill có telegraph, chặn chồng skill
flo_busy_age
INTEGER
Số giây busy liên tục. Bằng 10 thì watchdog ép về no
flo_present
yes/no
Có người chơi trong 45 block ở lần quét cuối
flo_combat
INTEGER
Số giây có người chơi, dùng cho thời gian quan sát đầu trận
flo_alone
INTEGER
Số giây không có ai. Bằng 45 thì phát signal LeashReset
flo_hl_condemned
yes, phạm vi player
Marker kết án, tự hết hạn sau 320 tick

Biến riêng Mordane: flo_ready, flo_verdict (IDLE, ACTIVE, EXECUTED, BROKEN, ABORT), flo_anchors, flo_count, flo_verdict_age, flo_final_used, flo_debug.
1.2 Skill dùng chung (Skills/Shared)
Skill
Vai trò
Boss dùng
FLO_Shared_State_Init
Khởi tạo biến chuẩn
Tất cả
FLO_Shared_Presence_*
Quét người chơi mỗi 1s, đếm combat và alone, phát LeashReset
Tất cả
FLO_Shared_Watch_Busy*
Watchdog: busy quá 10s thì ép về no
Tất cả
FLO_Shared_Cleanup_Children
remove @Children
Mordane, Gearwright
FLO_Shared_Tele_Ring_R4/R5/R7
Vòng đỏ báo trước, bốn xung. Caller chọn vị trí
Mordane, Rime, Gearwright
FLO_Shared_PhaseShift_Fx
Âm thanh và vòng lửa khi đổi phase
Tất cả

Pattern (chưa phải skill): Objective Mob (anchor, bẫy, trụ pha lê sau này) là mob nhỏ tự hết hạn, báo về boss bằng signal, và boss tự kiểm tra trạng thái trước khi phản ứng. Stagger Window là boss đứng yên có kiểm soát sau khi người chơi hoàn thành mục tiêu. Stance Variable dùng cho Rime và Gearwright. Punish-on-Damaged dùng cho Rime.
1.3 Callback giữa các thành phần
MythicMobs và Skript không được giả định tự liên kết. Framework này không dùng Skript. Mọi callback đi qua signal (VERIFIED-DOC), tên signal chỉ gồm chữ cái.
Signal
Từ
Đến
Xử lý
AnchorBroken
Chain Anchor khi chết
@Parent (boss)
Trừ bộ đếm, kiểm tra phá bản án
LeashReset
Presence shared
Chính boss
Reset encounter

1.4 Vòng đời encounter và cleanup
Sự kiện
Điều xảy ra
Cơ chế
Spawn
Khởi tạo toàn bộ biến
~onSpawn gọi Init
Không còn ai 45s
Dọn children, xóa marker, hồi đầy máu, init lại
LeashReset
Người chơi thoát hoặc chết giữa encounter
Marker tự hết hạn, không cần callback
duration của biến
Boss chết
ABORT, xóa children và marker
~onDeath, kèm TTL của anchor
Restart hoặc unload chunk
Boss và minion biến mất, biến caster mất theo, không có state mồ côi
Despawn: CHUNK
/mm reload giữa Verdict
Các delay có thể bị mất
Watchdog 30s gọi Verdict_End
Phần thưởng
Không phát từ MythicMobs
PreventOtherDrops và không khai báo Drops, giao EtherealDrops

2. Mordane the Headsman (FLO_Headsman)
2.1 Thông tin cơ bản
Mục
Giá trị
Tier / Archetype
3 Dungeon Boss / Melee, Executioner
Element
Máu
Người chơi
3 đến 5
Mob type
PIGLIN_BRUTE (NV, cầm rìu sẵn). Dự phòng WITHER_SKELETON
Chỉ số giả định
HP 1800, Damage 12, Armor 6, tốc độ 0.26, kháng knockback 1. Chưa biết thang sát thương của server, cần chỉnh
Tầm đánh
Cận chiến vanilla. Executioner’s Swing 4 block. Gallows Leap 9 đến 40 block

Lore. Đao phủ cuối cùng của tòa án bị chôn vùi. Hắn không giết bừa, hắn xét xử: mỗi lần kết án là một cuộc đua giữa lưỡi đao và những sợi xích.
Combat identity. Áp lực không đến từ số máu mà từ đồng hồ đếm ngược. Cả đội phải chia việc: người bị kết án sống sót, những người còn lại phá xích.
2.2 Kỹ năng
Skill
Loại
Telegraph
Counterplay
Cú đánh thường
Cơ bản
Animation vanilla
Tank giữ aggro
Executioner’s Swing
Cơ bản nặng
Vòng đỏ 4 block, 1s
Rời vòng trước khi đòn rơi
Gallows Leap
Signature
Khuỵu xuống 1.2s, rồi vòng đỏ 5 block dưới chân mục tiêu
Rời vị trí trong lúc boss bay
Verdict
Signature
Chuông, Xích Neo xuất hiện, đường xích nối tới người bị kết án, đếm ngược trên actionbar
Phá hết Xích Neo trước khi hết giờ
Phán Quyết Cuối
Ultimate P3
Như Verdict, toàn đội bị kết án
Chia người phá 5 Xích Neo
Last Stand Swing
P3
Vòng đỏ 5 block, 0.7s
Rời vòng nhanh hơn

2.3 Phase
Phase
Điều kiện
Nội dung
1
Từ đầu, sau 10s đầu trận mới được cast Verdict
1 người bị kết án, 3 Xích Neo, 10s
2
Dưới 65% HP, chạy một lần
2 người bị kết án, 4 Xích Neo, 8s
3
Dưới 30% HP, chạy một lần
Phán Quyết Cuối một lần (5 Xích Neo, 12s). Sau đó hết Verdict thường, chuyển sang Last Stand Swing. Phá thành công thì boss choáng 8s

Hành quyết gây 70% máu tối đa của người bị kết án (percentdamage, xuyên giáp). Không phải one-shot nên vẫn sống sót được nếu đầy máu và có hồi phục, nhưng đủ nặng để buộc cả đội phải phá xích.
2.4 Máy trạng thái Verdict
IDLE → ACTIVE (anchors=N, count=T)
  ACTIVE → anchors về 0  → BROKEN → boss choáng → End → IDLE
  ACTIVE → count về 0    → EXECUTED → 1.5s → End → IDLE
  bất kỳ → boss chết     → ABORT
  verdict_age = 30       → End (watchdog)
Mọi nhánh đều bắt đầu bằng việc đổi flo_verdict trước khi làm gì khác, nên hai tín hiệu đến cùng tick không thể kích hoạt cả hai kết cục.
2.5 Phân loại mechanic và phương án thay thế
Mechanic hoặc giả định
Trạng thái
Phương án thay thế
setvariable (var, type, value, duration), variableadd, variablesubtract, varEquals
VERIFIED-DOC
varEquals so sánh INTEGER bằng 0 là NV. Dự phòng: đổi sang biến STRING hoặc varInRange
summon (type, amount, @Ring), @Parent, @Children
VERIFIED-DOC
Anchor spawn vào tường là rủi ro hình học. Dự phòng: summon{radius=..;onSurface=true} @Self hoặc đặt anchor bằng spawner cố định
signal và ~onSignal
VERIFIED-DOC
Kết hợp ~onDeath với @Parent là NV. Dự phòng: variablesubtract{var=target.flo_anchors;amount=1} @Parent
percentdamage, basedamage, leap, jump, sound, particles, particlering
VERIFIED-DOC
Chưa test hành vi trên server
potion (level)
potion VERIFIED, level NV
Thử lvl hoặc l, hoặc setspeed
sendactionmessage, heal, particleline, variableunset
Tên VERIFIED, attribute NV
sendactionmessage thay bằng message. heal thay bằng despawn và để spawner tạo lại. particleline bỏ đi, chỉ giữ particle trên người bị kết án
PIGLIN_BRUTE
NV
WITHER_SKELETON hoặc ZOMBIE
delay bị mất sau /mm reload
NV
Watchdog 30s
chainmissile, origin=@targeter, damage modifier
UNSUPPORTED
Không dùng

2.6 Reward concept
Chưa viết YAML item hay droptable, vì chưa biết cách EtherealDrops và hệ reward hiện tại nhận boss mới. Đề xuất: Rusted Verdict Seal (vật liệu), Blood-iron Ingot (chế tạo), Headsman’s Hood (unique, rất hiếm). Ranking theo damage do EtherealDrops xử lý.
2.7 Rủi ro cần test trước tiên
signal từ ~onDeath có tới được boss hay không.
Anchor có spawn đúng vị trí trong arena.
leap và jump có hạ cánh đúng chỗ, vòng đỏ có khớp.
Hai tick cùng lúc không phát Verdict hai lần.
Boss chết giữa lúc đếm ngược thì không có hành quyết nào xảy ra.
3. Rime Duelist (FLO_RimeDuelist): chưa có YAML
Cơ bản. Tier 3, Melee/Duelist (giáo), Băng, 2 phase, 2 đến 4 người. HP 1500, Damage 10, tốc độ 0.30 (giả định). Lore: kiếm sĩ băng thề chỉ đấu công bằng, ai vô lễ sẽ bị phản. Combat identity: đọc stance rồi đứng đúng khoảng cách.
Cơ chế cốt lõi: Stance. Ba trạng thái lặp theo nhịp, báo bằng actionbar, màu vòng dưới chân và tiếng chuông.
Stance
Hiệu lực
Chỗ đứng an toàn
GOLD (Riposte)
Đánh trong 5 block bị phản
Từ 5 block trở ra
BLUE (Mirror)
Đánh từ 5 block trở ra bị phản
Trong 5 block
WHITE (Open)
Không phản, kéo dài 3s, boss dùng Frost Lunge
Mọi nơi. Đây là cửa sổ gây damage

Phân biệt cận chiến và tầm xa bằng khoảng cách tại lúc trúng đòn (TriggerConditions với distance), không bằng loại damage, vì damage từ plugin RPG có thể không mang cause chuẩn (NV).
Kỹ năng. Riposte Reflect (phản damage lên người đánh sai stance). Frost Lunge (lao thẳng, vạch báo 1s). Rime Step (lùi kèm vòng băng làm chậm 3s). Glacial Combo (P2, ba đòn nhịp 0.6s, có chuông từng đòn).
Phase. P1: mỗi stance 6s. P2 (dưới 50% HP, một lần): mỗi stance 4s và có Glacial Combo.
Mechanic
Trạng thái
Thang thay thế
~onDamaged, @Trigger, TriggerConditions, distance, damage, basedamage
VERIFIED-DOC
Hành vi distance với trigger cần test
Hủy damage gốc bằng cancelevent
Tên VERIFIED, hỗ trợ cho onDamaged là NV
ModifyDamage (NV)
Không hủy được damage
Phương án cuối
Chỉ phản damage. Sai stance vẫn bị trừng phạt, đúng stance không bị phản. Gameplay vẫn đứng được

Chống spam phản khi đánh nhiều hit: marker target-scope với duration giới hạn một lần phản mỗi 1.5s cho mỗi người. Không có minion nên cleanup chỉ gồm reset stance, khóa phase và LeashReset.
4. Gearwright Trapwright (FLO_GearTrapwright): chưa có YAML
Cơ bản. Tier 3, Ranged/Tactical Trap Master, Cơ khí và Độc, 3 phase, 3 đến 5 người. HP 1700, Damage 9, tốc độ 0.25 (giả định). Lore: thợ bẫy hoàng gia biến hầm mộ thành bãi săn. Combat identity: kiểm soát không gian, đổi hành vi theo khoảng cách gần nhất tới người chơi.
Stance khoảng cách
Hành vi
CLOSE (dưới 6 block)
Đánh cận chiến, rồi Backstep (disengage)
MID (6 đến 18)
Snare Shot, đặt 3 bẫy quanh mục tiêu
FAR (trên 18)
Bắn loạt tên

Chống đổi stance liên tục: cần hai lần đo liên tiếp cùng kết quả mới đổi.
Bẫy. Mob nhỏ không AI, vòng particle nhìn thấy được. Kích hoạt khi người chơi trong 1.5 block (kiểm tra mỗi 5 tick). Hiệu ứng: chậm 3s, damage nhỏ, bẫy tự xóa. Máu 1 để người chơi phá được. TTL 14s tự remove. Trần số bẫy bằng cấu trúc, không cần đếm: 3 bẫy mỗi lần cast, cooldown 12s, TTL 14s, tối đa 6 bẫy cùng lúc.
Phase
Nội dung
1
Bẫy tĩnh, nhìn thấy rõ
2 (dưới 65%)
Bẫy kích hoạt thì báo signal cho bẫy kề trong 4 block, tạo chuỗi
3 (dưới 30%)
Hunting Grounds: bẫy xuất hiện dưới chân người chơi sau 2s telegraph, boss kéo người chơi vào bẫy


Mechanic
Trạng thái
Thay thế
summon, signal, @MobsInRadius, disengage (velocity, velocityy)
VERIFIED-DOC
Hành vi hình học cần test
totem
Tên VERIFIED, attribute NV
Bẫy bằng mob nhỏ
arrowvolley, volley
Tên VERIFIED, attribute NV
Bắn bằng projectile hoặc shoot
pull
Tên VERIFIED, attribute NV
velocity với mode, x, y, z, relative (VERIFIED-DOC)

Cleanup: FLO_Shared_Cleanup_Children khi boss chết hoặc reset, cộng TTL tự xóa. Rủi ro chính là hiệu năng khi nhiều bẫy tick và bẫy kẹt trong tường.
5. Ma trận tái sử dụng
Thành phần
Mordane
Rime
Gearwright
State_Init, Presence, Watch_Busy
Có
Có
Có
Cleanup_Children
Có (anchor)
Không cần
Có (bẫy)
Tele_Ring R4/R5/R7
R4, R5
R4, R7
R5
PhaseShift_Fx
Có
Có
Có
Objective Mob
Anchor
Không
Bẫy
Stagger Window
Có
Có (stance WHITE)
Không
Stance Variable
Không
Có
Có

6. Câu hỏi mở
Phiên bản Paper, Minecraft và build MythicMobs 5.x chính xác (ảnh hưởng tên particle và PIGLIN_BRUTE).
Thang HP và damage của người chơi trên Florentino để chỉnh Health, Damage và hệ số basedamage.
EtherealDrops cần boss khai báo gì để tính ranking.
Ngôn ngữ text trong game. Bản hiện tại viết tiếng Việt.
Arena có WorldGuard region không. Anchor Ring cần tối thiểu 11 block trống quanh vị trí boss.
