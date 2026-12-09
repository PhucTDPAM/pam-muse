# Pam Muse

Pam Muse là ứng dụng Windows của **PAM Media**. App điều khiển nhiều tài khoản **Muse AI** (muse.ai) cùng lúc để tạo **video và ảnh hàng loạt**. Bạn dán danh sách prompt, app chia cảnh cho các tài khoản đang rảnh và chạy song song, rồi lưu kết quả về máy.

> App **không kèm sẵn tài khoản Muse nào**. Mỗi người tự thêm tài khoản Muse của mình (cách làm ở bước 3).

---

## 1. Tải và cài đặt

1. Vào [**Releases**](../../releases/latest) và tải file **`Pam-Muse-vX.Y.Z.zip`**.
2. Giải nén vào một thư mục cố định, ví dụ `D:\Pam Muse`. Không chạy thẳng trong file zip.
3. Mở **`Pam Muse.exe`**. Nếu Windows SmartScreen chặn, bấm **More info → Run anyway**.
4. Giao diện mở thành một cửa sổ riêng. Đóng cửa sổ lúc không có việc đang chạy thì app tự thoát.

Yêu cầu:
- Windows 10 hoặc 11, 64-bit.
- Nên có từ 8 GB RAM trở lên. Mỗi tài khoản chạy song song dùng một trình duyệt ẩn, tốn khoảng 0,5–1 GB RAM.
- Không cần cài Python.

Thư mục app sau khi chạy:

```
Pam Muse\
  Pam Muse.exe
  _app\      ← thư viện của app, đừng xoá
  web\       ← giao diện
  data\      ← tự tạo: tài khoản, cookie, cài đặt (KHÔNG chia sẻ thư mục này cho người khác)
  output\    ← tự tạo: video và ảnh đã tạo, chia theo dự án / tập
```

## 2. Tải trình duyệt Chromium riêng (khuyên dùng)

Vào **Tài khoản → Trình duyệt chạy Muse**. Ở ô **Chromium riêng**, bấm **Tải về** (khoảng 170 MB, chỉ cần tải một lần), rồi **chọn Chromium riêng làm mặc định**.

Lý do: Chromium riêng tách biệt với Chrome bạn dùng hằng ngày, và có thể cho **riêng nó** đi qua NordVPN (xem bước 4) mà không ảnh hưởng mạng của cả máy.

## 3. Thêm tài khoản Muse của bạn

Vào **Tài khoản → Thêm tài khoản**, rồi chọn một trong hai cách:

**Cách A, đăng nhập thủ công (dễ nhất):**
1. Đặt tên cho tài khoản, ví dụ "Muse 1", và để trống ô cookie. Bấm Lưu.
2. Ở dòng tài khoản đó, bấm **⋮ → Đăng nhập thủ công (hồ sơ sạch)**.
3. Một cửa sổ trình duyệt mở ra. Đăng nhập Muse / Meta như bình thường, nhập mã xác minh nếu Meta yêu cầu.
4. Thấy giao diện chat Muse rồi thì **đóng cửa sổ đó**. App tự lưu phiên đăng nhập.

**Cách B, dán cookie:**
1. Trên Chrome, mở muse.ai khi đã đăng nhập, rồi dùng tiện ích **Cookie-Editor** để xuất cookie dạng JSON.
2. Dán vào ô **Cookie** khi thêm tài khoản. Định dạng cookies.txt hoặc chuỗi `a=1; b=2` cũng dùng được.

Sau khi thêm, bấm **Kiểm tra**. App đo IP và xác nhận đã đăng nhập. Muốn biết tài khoản nào còn tạo được video, bấm **Thử tạo video** ở đầu trang Tài khoản; kết quả hiện ở cột **Thử video**.

**Vai trò tài khoản** (cột Vai trò):
- **Ảnh + video**, **Chỉ tạo ảnh**, **Chỉ tạo video**: loại việc tài khoản đó nhận khi chạy hàng đợi.
- **★ Sếp**: không nhận cảnh. Khi Muse ở tài khoản khác hỏi lại hoặc đề xuất phương án, Sếp đọc câu hỏi và trả lời hộ để cảnh chạy tiếp.

> Mật khẩu Muse / Meta **không** được app lưu. App chỉ giữ cookie và hồ sơ trình duyệt trong `data\` trên máy bạn.

## 4. Cài NordVPN chỉ cho Pam Muse (Split Tunneling)

Tính năng tạo video của Muse có thể bị chặn ở một số khu vực. Cách ổn định nhất là cho **riêng trình duyệt của Pam Muse** đi qua NordVPN, còn máy và Chrome hằng ngày vẫn dùng mạng bình thường.

1. Cài **NordVPN** cho Windows và đăng nhập tài khoản NordVPN của bạn.
2. Mở NordVPN, vào **Settings → Split tunneling** và bật **On**.
3. Ở **Type**, chọn **Use VPN for selected apps**. Đừng chọn "Don't use VPN for selected apps", vì chế độ đó cho cả máy đi VPN.
4. Bấm **Add apps → Browse** và chọn file Chromium của Pam Muse:
   ```
   C:\Users\<tên-bạn>\AppData\Local\ms-playwright\chromium-XXXX\chrome-win64\chrome.exe
   ```
   `XXXX` là số phiên bản, ví dụ `chromium-1255`. Trong danh sách, app này hiện tên **"Google Chrome for Testing"**.
5. Quay lại màn hình chính của NordVPN và **kết nối** tới quốc gia muốn dùng. Ví dụ **Canada** đang tạo video ổn định.
6. Trong Pam Muse, vào **Tài khoản**, chọn trình duyệt **Chromium riêng** cho các tài khoản rồi bấm **Kiểm tra IP**. Cột Mạng / IP phải hiện IP và quốc gia của server Nord, ví dụ `CA`.

Kiểm tra lại cho chắc: mở Chrome thường và vào một trang xem IP. IP phải vẫn là IP thật của bạn, nghĩa là chỉ Pam Muse đi qua VPN.

Lưu ý:
- NordVPN phải **đang kết nối** thì Pam Muse mới đi qua VPN. Nord ngắt thì Chromium dùng mạng thường.
- Nếu Chrome hằng ngày hỏi quyền "truy cập thiết bị trong mạng cục bộ", chọn **Block**. Câu hỏi này không liên quan tới Pam Muse.
- Không cần proxy nếu đã dùng NordVPN. Ô proxy trong app dành cho người có proxy riêng (`host:port:user:pass`). Proxy datacenter giá rẻ thường bị Muse chặn.

## 5. Tạo video / ảnh

1. Chọn dự án ở thanh trên cùng. **+ Dự án mới** tạo dự án mẹ, **+ Tập mới** tạo tập bên trong dự án đó. Kết quả lưu ở `output\<Dự án>\<Tập>\`.
2. Ở trang **Tạo video** hoặc **Tạo ảnh**, mỗi dòng là một prompt. Gắn ảnh nhân vật bằng `@tên` từ **Thư viện dự án**: gõ `@` là hiện danh sách thẻ để chọn (↑ ↓, Enter). Nhân vật để ở dự án mẹ thì mọi tập đều dùng được.
3. Bấm **Tạo & chạy**. Theo dõi tiến độ ở hàng đợi; bấm từng cảnh để xem, tải về hoặc tạo lại.
4. Muốn tự chép video hoàn thiện ra thư mục khác: **Lưu video về** ở cột trái.

**Phong cách "Theo tham chiếu"** (luôn có, không xoá được): Muse vẽ theo đúng phong cách của ảnh đính kèm thay vì một phong cách cố định.

### Sửa ảnh có sẵn và khoanh vùng

1. Ở trang **Tạo ảnh**, dưới ô prompt có ô **Nhập ảnh muốn sửa**. Kéo thả hoặc bấm để chọn ảnh.
2. Cửa sổ khoanh vùng mở ra. Giữ chuột vẽ vòng quanh chỗ cần sửa; mỗi vòng tự đánh số đỏ **1, 2, 3…** (**↶ Bỏ vùng cuối** / **Xoá hết** nếu vẽ sai). Bấm **Xong**.
3. Viết prompt nhắc tới số vùng, ví dụ: `thay vùng 1 thành đạo cụ @chum_nho`. Bấm **Sửa ảnh**.

App gửi Muse ảnh gốc, bản đã khoanh đỏ và ảnh của thẻ `@`. Muse chỉ sửa trong vùng được nhắc, giữ nguyên phần còn lại; ảnh kết quả không còn nét đỏ.

> Mỗi lần sửa gửi tối đa 4 ảnh, nên một prompt sửa ảnh chỉ dùng được **2 thẻ `@`**. Đặt tên thẻ có nghĩa (`@chum_nho`, không phải `@4`) để Muse không nhầm với con số trong ảnh.

Khi Muse báo **hết lượt** ở một tài khoản, app tự dừng tài khoản đó trong hôm nay và chuyển cảnh sang tài khoản khác. App **không** tự giới hạn số lượt.

## 6. Tự cập nhật

Từ **v1.0.1**, Pam Muse tự kiểm tra bản mới trên GitHub mỗi lần mở app và mỗi 6 giờ.

- Khi có bản mới, app hiện hộp thông báo và nút xanh **⬆ Bản mới vX.Y.Z** trên thanh trên cùng.
- Bấm **Cập nhật ngay**: app tải bản mới, tự đóng, thay file rồi tự mở lại (khoảng 1 phút).
- **Tài khoản, cookie, cài đặt (`data\`) và video đã tạo (`output\`) được giữ nguyên.**
- App không cho cập nhật khi đang chạy hàng đợi. Hãy dừng hoặc chờ chạy xong.
- Kiểm tra thủ công: **Cài đặt → Phiên bản → Kiểm tra cập nhật**.

> Ai đang dùng **v1.0.0** thì tải tay v1.0.1 **một lần**, rồi giải nén đè vào thư mục cũ để giữ `data\`. Từ đó về sau app tự cập nhật.

## 7. Dùng chung qua web cho nhân sự (tuỳ chọn)

Một máy chạy Pam Muse (máy chủ, có tài khoản Muse và NordVPN). Nhân sự chỉ mở trình duyệt, **không cần cài gì** và **không thấy tài khoản Muse**.

1. Trên máy chủ: **Quản trị → Truy cập từ máy khác** → bật → **Áp dụng** (app tự mở lại).
2. **Quản trị → Thêm người dùng**: đặt họ tên, tên đăng nhập, mật khẩu, vai trò **Nhân sự**.
3. Gửi nhân sự địa chỉ hiện ở trang Quản trị:
   - Cùng mạng nội bộ: `http://<IP máy chủ>:8797`
   - Qua Internet: dùng [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) với tên miền riêng. Khi `cloudflared` đã cấu hình đường hầm tới `http://localhost:8797` (file `%USERPROFILE%\.cloudflared\config.yml`), Pam Muse tự bật đường hầm mỗi lần mở và hiện link online ở trang Quản trị.

Nhân sự chỉ thấy dự án, hàng đợi và video **của chính họ**. Quản trị xem được nhật ký hoạt động từng người, đặt lại mật khẩu, khoá hoặc xoá tài khoản.

> Máy chủ phải **bật và đang mở Pam Muse** thì nhân sự mới vào được. Người mở app ngay trên máy chủ luôn là quản trị, không cần đăng nhập.

## 8. Câu hỏi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Tài khoản báo **Chưa đăng nhập** | ⋮ → **Đăng nhập thủ công (hồ sơ sạch)** |
| Trạng thái "dùng chung phiên với Chrome" | ⋮ → **Tạo lại phiên riêng**, để logout trên Chrome không làm app mất đăng nhập |
| Thử video báo **Chặn khu vực** | Bật NordVPN theo bước 4, chọn quốc gia khác (ví dụ Canada) |
| Thử video báo **Hết lượt** | Hạn mức video trong ngày của Muse đã hết. Đợi hôm sau hoặc dùng tài khoản khác |
| Muse hỏi lại / đề xuất mà không tạo | Thêm một tài khoản vai trò **★ Sếp** để trả lời hộ |
| Hàng đợi nhiều video làm app chậm, bấm nút lâu mới chạy | Đã sửa ở **v1.0.2**. Hãy cập nhật |
| Mở app báo cổng 8797 bị chiếm | Pam Muse đang chạy sẵn. Đóng hẳn bản cũ rồi mở lại |

---

© PAM Media. Phát hành dạng bản chạy sẵn (exe) cho nhân sự và cộng tác viên. Mỗi người tự chịu trách nhiệm về tài khoản Muse của mình và tuân thủ điều khoản sử dụng của Muse / Meta.
