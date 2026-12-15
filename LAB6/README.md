# Lab 6 – An toàn mạng và giám sát hệ thống

Học phần Thực hành Bảo mật thông tin nâng cao

| | |
|---|---|
| Họ và tên | Đinh Ngọc Kim Ngân |
| MSSV | 1150080067 |
| Lớp | 11_THMT |
| Ngày thực hành | 15/12/2026 |

## Yêu cầu

- Windows 10/11
- Python 3.12
- [Npcap](https://npcap.com/#download) (cần cho Bài 02, 03 và 05)

## Cài đặt

Mở PowerShell tại thư mục chứa `requirements.txt`:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe .\kiem_tra_moi_truong.py
```

Dòng cuối phải báo đủ bốn thư viện, Npcap và card loopback.

## Cách chạy từng bài

Mỗi lệnh dưới đây chạy bằng `.\.venv\Scripts\python.exe`, ví dụ `.\.venv\Scripts\python.exe .\webserver\webserver.py`.

| Bài | Tệp | Cách chạy |
|---|---|---|
| Mở đầu | `hello.py`, `python_co_ban.py` | Chạy trực tiếp |
| 01 Web server | `webserver\webserver_b1.py`, `webserver.py`, `webserver-html.py` | Chạy từng tệp rồi mở http://127.0.0.1:8080/, `/admin`, `/missing`. Ctrl+C để dừng |
| 02 ARP gateway | `netscanner\network_scanner.py` | Chỉ chạy trên mạng riêng của mình, nhập `y` để xác nhận, sau đó so với `arp -a` |
| 03 Bắt gói TCP | `netcapture\network_capture.py` | Giữ `webserver-html.py` chạy ở Terminal khác, chờ dòng `Listening` rồi mở `/admin` |
| 04 Kiểm tra cổng | `portscanner\port_scanner.py` | Chạy khi server đang mở, rồi chạy lại sau khi dừng server |
| 05 ICMP | `icmp\icmp_listen.py`, `icmp\icmp_change.py` | Chạy tệp đầu, chờ dòng `Waiting` rồi gõ `ping -n 3 127.0.0.1` ở Terminal khác. Sau đó chạy tệp thứ hai |
| 06 Giám sát | `monitor\monitor_b1.py`, `monitor\monitor.py` | Chạy trực tiếp; `monitor.py` ghi ba mẫu vào `system_monitor.log` |
| 06 Telegram | `monitor\get_chat_id.py`, `send_test.py`, `monitor-bot.py` | Gửi `/start` cho bot trước. Token và Chat ID nhập khi chương trình hỏi, không lưu trong mã |
| 06 Ngoại tuyến | `monitor\monitor-bot-offline.py` | Không cần Telegram |
| Mở rộng | `mo_rong\port_gui.py`, `monitor\monitor-bot-disk.py`, `monitor\monitor-bot-offline-disk.py` | Giao diện Tkinter kiểm tra cổng; thông báo có thêm Disk |

Nếu cổng 8080 đang bận, đặt cổng khác ở mọi Terminal: `$env:LAB6_PORT = "18080"`.

## Kết quả

Báo cáo đầy đủ: [BaoCao_Lab06_1150080067.docx](BaoCao_Lab06_1150080067.docx). Toàn bộ ảnh nằm trong thư mục [minh_chung](minh_chung).

### Môi trường

![Kiểm tra môi trường](minh_chung/00_moi_truong.png)

### Bài 01 – Web server

Lỗi thụt lề trong bản sao `webserver_b1_loi.py`:

![Lỗi thụt lề](minh_chung/01_loi_thut_le.png)

Trang chủ sau khi sửa h1 và trang không tồn tại (404):

![Trang chủ](minh_chung/01_bac3_sua_h1.png)
![404](minh_chung/01_bac3_404.png)

### Bài 02 – IP và MAC của gateway

![ARP](minh_chung/02_arp.png)

### Bài 03 – Bắt tay TCP trên loopback

![TCP](minh_chung/03_tcp_loopback.png)

### Bài 04 – Cổng trước và sau khi dừng server

![Kiểm tra cổng](minh_chung/04_sau.png)

### Bài 05 – Ping và bản sao ICMP

![Bắt ping](minh_chung/05_icmp_listen.png)
![Sửa bản sao ICMP](minh_chung/05_icmp_change.png)

### Bài 06 – Giám sát và thông báo Telegram

![Ba mẫu giám sát](minh_chung/06_monitor.png)
![Gửi ba mẫu](minh_chung/06_monitor_bot.png)
![Tin nhận trong Telegram](minh_chung/06_telegram.png)

### Mở rộng – Giao diện Tkinter

![Server đang chạy](minh_chung/07_gui_truoc.png)
![Sau khi dừng server](minh_chung/07_gui_sau.png)
