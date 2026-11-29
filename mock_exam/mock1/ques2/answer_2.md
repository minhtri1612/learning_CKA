## 1. SSH sang `node01` bằng đúng user `bob`
 
Trên terminal của `controlplane`, bạn phải chỉ định rõ username là `bob`:
 
```bash
ssh bob@node01
```
 
Khi được hỏi mật khẩu, nhập `caleston123`.
 
## 2. Nâng quyền lên `root` trên `node01`
 
Vì file cài đặt nằm trong thư mục `/root` (user thường không vào được) và việc cài gói `.deb` + bật service hệ thống cần quyền quản trị viên, sau khi vào được `node01` dưới tên `bob`, bạn chuyển sang quyền `root`:
 
```bash
sudo -i
```
 
> Nếu hệ thống hỏi lại mật khẩu `sudo` cho `bob`, nhập tiếp `caleston123`.
 
## 3. Cài đặt gói `.deb` trong `/root`
 
Kiểm tra lại file trong `/root` rồi dùng `dpkg` hoặc `apt` để cài đặt gói `cri-docker`:
 
```bash
ls -la /root
dpkg -i /root/cri-docker_0.3.16.3-0.debian.deb
```
 
> Nếu `dpkg` báo thiếu thư viện phụ thuộc, chạy thêm `apt-get install -f -y`.
 
## 4. Bật và kích hoạt khởi động cùng hệ thống (`systemd`)
 
Đề bài yêu cầu service `cri-docker` vừa đang chạy (`running`) vừa tự bật khi khởi động lại máy (`enabled`):
 
```bash
systemctl enable --now cri-docker.service
```
 
> Cờ `--now` giúp gộp chung 2 bước `enable` và `start` vào một lệnh duy nhất. Lưu ý kiểm tra thêm `cri-docker.socket` nếu service yêu cầu.
 
## 5. Kiểm tra kết quả trước khi thoát `node01`
 
Chạy lệnh kiểm tra trạng thái để chắc chắn cả 3 tiêu chí chấm điểm đều đạt:
 
```bash
systemctl status cri-docker.service
systemctl is-enabled cri-docker.service
```
 
- Thấy chữ `active (running)` màu xanh và dòng output `enabled` là xong.
- Gõ `exit` hai lần để quay về `controlplane`.
 