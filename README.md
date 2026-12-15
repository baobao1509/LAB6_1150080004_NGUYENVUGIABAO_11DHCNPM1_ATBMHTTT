# LAB 6 – AN TOÀN MẠNG VÀ GIÁM SÁT HỆ THỐNG

## 1. Giới thiệu

Lab 6 thực hành xây dựng Web Server, phân giải địa chỉ IP/MAC bằng ARP, bắt gói TCP, kiểm tra cổng, quan sát ICMP và giám sát tài nguyên hệ thống bằng Python.

Mã nguồn là bản tham khảo dựng lại theo tài liệu hướng dẫn Lab 6. Hướng dẫn bên dưới sử dụng Ubuntu, IntelliJ IDEA và cổng 18080 thay cho cổng mặc định 8080.

## 2. Công nghệ sử dụng

- Python (đề bài: 3.12; môi trường thực hành hiện tại: 3.14.4).
- IntelliJ IDEA, Ubuntu.
- Scapy: xử lý gói ARP, TCP, ICMP và PCAP.
- Socket, HTTPServer: kiểm tra cổng và xây dựng Web Server.
- psutil: giám sát CPU, RAM, ổ đĩa, mạng và tiến trình.
- python-telegram-bot: gửi thông báo Telegram.
- Tkinter: giao diện kiểm tra cổng.

## 3. Cấu trúc thư mục

```text
Lab06/
├── hello.py
├── python_co_ban.py
├── kiem_tra_moi_truong.py
├── requirements.txt
├── README.md
├── webserver/
│   ├── webserver_b1.py
│   ├── webserver.py
│   ├── webserver-html.py
│   ├── index.html
│   └── admin.html
├── netscanner/
│   └── network_scanner.py
├── netcapture/
│   └── network_capture.py
├── portscanner/
│   └── port_scanner.py
├── icmp/
│   ├── icmp_listen.py
│   └── icmp_change.py
├── monitor/
│   ├── monitor_b1.py
│   ├── monitor.py
│   ├── get_chat_id.py
│   ├── send_test.py
│   ├── monitor-bot.py
│   └── monitor-bot-offline.py
└── mo_rong/
    └── port_gui.py
```

## 4. Cài đặt và kiểm tra môi trường

Mở thư mục `Lab06` bằng IntelliJ IDEA. Chạy các lệnh sau trong Terminal tại thư mục chứa `requirements.txt`:

```bash
sudo apt install python3-venv libpcap-dev python3-tk
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

Nếu đã tạo `.venv` và cài thư viện thì không cần tạo lại.

```bash
.venv/bin/python hello.py
.venv/bin/python python_co_ban.py
.venv/bin/python kiem_tra_moi_truong.py
```

Sử dụng `.venv/bin/python` để chạy trực tiếp mà không cần kích hoạt môi trường ảo trong mỗi Terminal mới. Tất cả Terminal phải đứng tại thư mục `Lab06`.

## 5. Hướng dẫn thực hành

### Bài 01. Tạo Web Server

**Bậc 1 – Trả về văn bản:**

```bash
LAB6_PORT=18080 .venv/bin/python webserver/webserver_b1.py
```

Truy cập `http://127.0.0.1:18080/` và `/missing`. Cả hai trả HTTP 200. Dừng server bằng Ctrl+C. Tạo bản sao `webserver_b1_loi.py`, bỏ thụt lề dòng `body` để quan sát IndentationError, sau đó sửa lại và kiểm tra. Không thay đổi file chính.

**Bậc 2 – Xử lý đường dẫn:**

```bash
LAB6_PORT=18080 .venv/bin/python webserver/webserver.py
```

| Đường dẫn | HTTP dự kiến |
| --- | --- |
| `/` | 200 |
| `/admin` | 200 |
| `/missing` | 404 |

Dùng F12 → Network để quan sát mã trạng thái. Dừng server bằng Ctrl+C trước khi chuyển bậc.

**Bậc 3 – Web Server HTML:**

```bash
LAB6_PORT=18080 .venv/bin/python webserver/webserver-html.py
```

Truy cập `http://127.0.0.1:18080/`, `/admin` và `/missing`. Sửa thẻ `h1` trong `webserver/index.html`, lưu và tải lại trang. Giữ server chạy tại Terminal A để làm Bài 03 và 04.

Minh chứng: các phản hồi HTTP, hai trang HTML, tiêu đề đã sửa, lỗi thụt lề và cách khắc phục.

### Bài 02. Đối chiếu IP và MAC của Gateway

Chỉ thực hiện trên mạng riêng được phép quản lý, chẳng hạn hotspot cá nhân. Kiểm tra gateway và card mạng trước khi xác nhận.

```bash
ip addr
ip route
sudo .venv/bin/python netscanner/network_scanner.py
ip neigh
```

Nhập `y` khi xác nhận đúng gateway được phép; bỏ qua tra hãng MAC bằng Enter hoặc `n`. Đối chiếu MAC từ ARP Reply với dòng gateway trong `ip neigh` (tương đương bảng `arp -a`). Nếu không nhận được ARP Reply, không dùng cache cũ để khẳng định đã bắt được phản hồi mới.

Minh chứng: IP/MAC gateway do chương trình trả về và dòng tương ứng trong bảng láng giềng.

### Bài 03. Bắt gói tin TCP trên Loopback

Terminal A (bỏ qua nếu server đang chạy đúng cổng 18080):

```bash
LAB6_PORT=18080 .venv/bin/python webserver/webserver-html.py
```

Terminal B:

```bash
sudo env LAB6_PORT=18080 .venv/bin/python netcapture/network_capture.py
```

Sau khi xuất hiện dòng `Listening`, mở `http://127.0.0.1:18080/admin` hoặc chạy tại Terminal C:

```bash
curl http://127.0.0.1:18080/admin
```

Quan sát cờ S (SYN), SA (SYN+ACK), A (ACK) thuộc cùng cặp cổng. Capture tự dừng sau tối đa 30 giây hoặc 20 gói. Ubuntu có thể hiển thị các gói lặp trên loopback.

Minh chứng: kết quả bắt tay ba bước TCP. Giữ Web Server chạy cho Bài 04.

### Bài 04. Kiểm tra cổng trước và sau khi dừng Server

Tại Terminal B khi server đang chạy:

```bash
LAB6_PORT=18080 .venv/bin/python portscanner/port_scanner.py
```

Dừng server tại Terminal A bằng Ctrl+C. Chạy lại lệnh trên tại Terminal B.

| Cổng | Trước khi dừng (dự kiến) | Sau khi dừng (dự kiến) |
| --- | --- | --- |
| 80 | Tùy máy | Tùy máy |
| 443 | Tùy máy | Tùy máy |
| 18080 | OPEN | CLOSED (refused) |

OPEN: kết nối TCP thành công. CLOSED (refused): kết nối bị từ chối. UNKNOWN: timeout hoặc lỗi khác, chưa xác định trạng thái.

Minh chứng: hai lần kiểm tra và bảng kết quả thực tế.

### Bài 05. Quan sát Ping và chỉnh sửa bản sao ICMP

Terminal A:

```bash
sudo .venv/bin/python icmp/icmp_listen.py
```

Khi xuất hiện dòng `Waiting for local ping`, chạy tại Terminal B:

```bash
ping -c 3 127.0.0.1
```

Quan sát Echo Request (Type 8) và Echo Reply (Type 0) có cùng ID/Seq. Sau khi capture kết thúc, chạy:

```bash
.venv/bin/python icmp/icmp_change.py
```

Chương trình tạo bản sao, thay payload thành `LAB6_MODIFIED`, tính lại độ dài và checksum, lưu `icmp/icmp_modified.pcap`. Không truyền gói đã sửa lên mạng. File `icmp_original.pcap` chỉ được tạo nếu bắt được Echo Request thật; nếu không có, chương trình sử dụng gói luyện tập ngoại tuyến.

Minh chứng: cặp ICMP, Source, payload trước/sau, len, checksum và file PCAP thực tế. Payload ping mặc định trên Ubuntu có thể khác Windows. Với header IPv4 20 byte, độ dài sau sửa là 41 byte.

### Bài 06. Giám sát hệ thống và thông báo

```bash
.venv/bin/python monitor/monitor_b1.py
.venv/bin/python monitor/monitor.py
```

Chương trình ghi 3 mẫu CPU, RAM, Disk, Network và tối đa 5 tiến trình, nghỉ 10 giây giữa các mẫu. Kết quả lưu tại `monitor/system_monitor.log`.

Chọn một trong hai phương án thông báo:

**Ngoại tuyến (không cần Telegram):**

```bash
.venv/bin/python monitor/monitor-bot-offline.py
```

Chương trình tạo 3 mẫu Local từ CPU/RAM thật, cách nhau khoảng 60 giây. Không có tin Telegram nào được gửi.

**Gửi Telegram thật:**

Tạo bot qua @BotFather bằng `/newbot`, mở cuộc trò chuyện riêng với bot và gửi `/start`.

```bash
.venv/bin/python monitor/get_chat_id.py
.venv/bin/python monitor/send_test.py
.venv/bin/python monitor/monitor-bot.py
```

Nhập token và Chat ID khi chương trình yêu cầu. Chương trình gửi 3 mẫu, cách nhau khoảng 60 giây. Không lưu hoặc công khai token/Chat ID; che thông tin này khi chụp ảnh.

Minh chứng: 3 mẫu log và 3 mẫu Local hoặc ít nhất 2 tin Telegram đã nhận kèm dòng Sent tương ứng. Ghi rõ nhánh thực hiện.

### Bài tập mở rộng. Giao diện Tkinter

Terminal A:

```bash
LAB6_PORT=18080 .venv/bin/python webserver/webserver-html.py
```

Terminal B:

```bash
LAB6_PORT=18080 .venv/bin/python mo_rong/port_gui.py
```

Bấm Quet trước và sau khi dừng server để đối chiếu trạng thái cổng 18080. Có thể bổ sung thông số Disk vào bản sao chương trình thông báo theo tài liệu.

## 6. Xử lý lỗi thường gặp

| Lỗi | Cách xử lý |
| --- | --- |
| `python: command not found` | Dùng `.venv/bin/python` hoặc kích hoạt `.venv`. |
| Không tìm thấy requirements.txt | Di chuyển vào thư mục `Lab06`. |
| `ModuleNotFoundError` | Chạy `.venv/bin/python -m pip install -r requirements.txt`. |
| `Address already in use` | Kiểm tra bằng `sudo ss -ltnp 'sport = :18080'`; dừng server của mình hoặc chọn cổng khác. |
| Không bắt được TCP/ICMP | Kiểm tra quyền sudo, libpcap, card `lo`, cổng và thứ tự chạy. |
| Không mở được Tkinter | Kiểm tra `python3-tk` và môi trường desktop. |
| Telegram không nhận tin | Kiểm tra Internet, token, Chat ID, `/start`; thử send_test.py. |

Nếu đổi cổng, sử dụng cùng giá trị `LAB6_PORT` cho Web Server, TCP capture, Port Scanner và Tkinter. Không dừng tiến trình lạ.

## 7. Đóng gói và nộp bài

Nộp mã nguồn dưới tên `Lab06_MSSV.zip` và báo cáo riêng theo yêu cầu giảng viên. Không đóng gói `.venv`, `.git`, `__pycache__`, `.pyc`, PCAP, log hoặc thông tin đăng nhập. Giữ ảnh minh chứng thực tế riêng; không dùng kết quả dự kiến trong README thay cho kết quả thực hành.
