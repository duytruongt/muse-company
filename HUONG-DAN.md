# Hướng dẫn dùng thử Muse Company v1.1.0

## Mở trên Windows

- Mở Chrome, mở tool Muse Company trong Muse (đã có trong sidebar).
- Tool chạy trên trình duyệt, dữ liệu lưu lại nên đóng Chrome mở lại vẫn giữ
  trạng thái phiên, kể cả Pause.
- Ưu tiên màn hình PC theo spec. Trên điện thoại bảng chỉ tiêu và kho nick
  cuộn ngang trong khung.

## Kịch bản thử từ đầu đến cuối

1. Mở Tổng quan → bấm **Nạp dữ liệu Demo** (kênh Mai An, có nhãn Demo).
2. Kiểm tra bảng chỉ tiêu Mai An: Bài affiliate 1/1, Bài nuôi kênh 1/1,
   mục "Cần tôi xử lý" có 2 thành phẩm chờ duyệt.
3. Vào **Giao việc quan trọng**, giao thử: "Chuẩn bị cho Mai An một video
   affiliate chân váy công sở và một bài ảnh phối đồ đi làm. Dùng nhân vật
   đã lưu, làm xong đưa vào chờ tôi duyệt." Chọn điểm dừng **Chờ duyệt**.
4. Về Tổng quan, bấm **Tiến hành** 2 lần → chỉ tạo 1 phiên duy nhất.
5. Bấm **Pause** → đóng tool, mở lại → vẫn giữ Pause, không tự chạy tiếp.
6. Bấm **Tiếp tục** → chỉ làm phần còn thiếu, không làm lại phần đã xong.
7. Vào **Lịch nội dung và duyệt bài** → duyệt 1 thành phẩm Demo,
   kiểm tra thành phẩm chỉ tạo đúng 1 lần, không trùng.
8. Vào **Cài đặt → GitHub & Cập nhật** → bấm **Kiểm tra bản mới**.
   Khi repo chưa có release sẽ báo "Chưa có bản phát hành nào trên GitHub".
9. Chạy **bộ kiểm thử nghiệm thu** trong tool (15 kiểm thử) để xác nhận
   phiên, Pause, duyệt bài, âm thanh, VPN, Prompt kênh và cập nhật đều đạt.

## Các module mới sau bản đầu

- **Tổng quan:** doanh thu tháng/năm theo kênh, chỉ 2 nút Tiến hành/Pause.
- **Prompt kênh:** thay ô Mục tiêu, dùng để sắp xếp việc và hướng dẫn
  Content, Trending.
- **Âm thanh video:** checklist 3 lớp của Đạo Diễn, yêu cầu âm thanh
  từ Content/Trending, Marketing tự giao Agent Video sửa lớp thiếu.
- **VPN:** panel trong Cài đặt cho toàn tool.
- **Thư viện video & tiến trình:** lưới video với tiến trình từng video,
  lịch sử ghép video.
- **Sky Content Creator:** cấu hình từng fanpage, quét thư mục tư liệu,
  link mẫu/đối thủ, lập kế hoạch tuần 6 ý tưởng chọn 3 bài, tự đăng theo
  chế độ đã chọn, lưu kho chống trùng.

## Thử Sky Content Creator (chế độ thử, không đăng lên page thật)

1. Mở menu **Sky Content Creator** → tab Cấu hình, thêm 1 fanpage test,
   để nguyên chế độ thử.
2. Thêm 1 thư mục tư liệu trên PC có vài ảnh/video rồi bấm **Quét ngay**,
   quét lại lần nữa để kiểm tra không nhân đôi.
3. Thêm 1 link bài mẫu và 1 link đối thủ (nếu có).
4. Bấm **Tiến hành** ở Tổng quan → agent lập kế hoạch tuần: 6 ý tưởng,
   chọn 3 bài, viết caption gắn đúng ảnh/video.
5. Vào tab Lịch tuần, bấm từng bài xem caption, tư liệu gốc và lý do chọn.
6. Bấm **Pause** trước giờ đăng → bài chờ không được gửi đi.

## Thêm tài khoản

- Vào **Muse Connect** hoặc **Cài đặt → Kết nối**.
- Mỗi dịch vụ có nút **Thêm tài khoản** riêng: Muse, Google Flow, Seedance,
  Facebook, TikTok, YouTube, Shopee affiliate, Google Sheet, email,
  trình duyệt, thiết bị.
- Thêm xong bấm **Kiểm tra kết nối** để xem trạng thái thật:
  Hoạt động / Hết phiên / Cần xác minh / Mất kết nối / Chưa kiểm tra.
- Chưa thêm thì hiện rõ "Chưa kết nối — bấm Thêm tài khoản".
  Không gửi tài khoản qua chat.

## Tạo repo GitHub để bật nút Cập nhật (cần anh làm tay)

Muse tạo repo qua GitHub App bị GitHub từ chối (403) nên anh tạo tay:

1. Vào github.com → New repository → tên `muse-company`, để Public.
2. Không tick Add README, .gitignore hay license.
3. Báo Muse 1 tiếng, Muse đẩy `version.json`, `README.md`,
   `CHANGELOG.md`, `.github/workflows/release.yml` lên nhánh `main`
   rồi tạo Release `v1.0.0`.
4. Sau đó nút **Kiểm tra bản mới** trong tool sẽ thấy bản v1.0.0,
   nút **Cập nhật** mới có bản để cập nhật.

## Kết nối chưa làm thật trong bản đầu

- Tài khoản video thật (Google Flow, Seedance): gửi cảnh → nhận clip → ghép.
- Kênh đăng thật (Facebook, TikTok, YouTube), affiliate Shopee, Sheet, Excel, email.
- Muse Tương Tác Facebook, báo cáo hiệu suất, theo dõi trend, bộ nhớ kênh nâng cao.
- Đây là giai đoạn 2–4 theo mục 11 của spec, làm sau khi bản đầu chạy ổn
  và anh đã thêm tài khoản bằng nút trong tool.
