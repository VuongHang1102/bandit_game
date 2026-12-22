## Level 11 

```tex
bandit11@bandit:~$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN
```
- Dùng `tr [OPTION] SET1 [SET2]` với SET1 là chuỗi gốc ban đầu, SET2 là chuỗi kí tự tương ứng của SET1 để chuyển đổi, hoặc nén kí tự từ input (cụ thể bài này là dịch bảng chữ cái đi 13 vị trí):
  + 'A-Z' tương ứng với 'N-ZA-M'
  + 'a-z' tương ứng với 'n-za-m'
- Dùng `|` để đưa input từ việc đọc `cat data.txt` vào commad `tr`

## Level 12 
CÁCH 1: 
```tex
bandit12@bandit:~$ mkdir /tmp/cde               %Sử dụng lệnh `mkdir /tmp/cde` để tạo thư mục mới cde trong directory /tmp (vì tại dir ban đầu, không có quyền tạo, và chỉnh sửa file)
bandit12@bandit:~$ cp data.txt /tmp/cde         % Copy file data.txt từ home vào directory mới tạo /tmp/cde
bandit12@bandit:~$ cd /tmp/cde                      
bandit12@bandit:/tmp/cde$ xxd -r data.txt data  % Chuyển biểu diễn dạng hexdump của file data.txt thành file nhị phân gốc được lưu vào data
bandit12@bandit:/tmp/cde$ file data             % Kiểm tra định dạng file data, phát hiện nó đang được nén định dạng gzip
data: gzip compressed data, was "data2.bin", last modified: Sun Oct 25 13:37:03 2026, max compression, from Unix, original size modulo 2^32 585
bandit12@bandit:/tmp/cde$ mv data data.gz       % Đổi tên file data thành data.gz để chuẩn bị giải nén
bandit12@bandit:/tmp/cde$ gzip -d data.gz       % Dùng lệnh gzip với tham số -d để giải nén file gz, khi giải nén xong, nó sẽ tạo file mới có cùng tên lưu dữ liệu đã   được giải nén, và xóa file ban đầu
bandit12@bandit:/tmp/cde$ file data             % Kiểm tra định dạng file data, phát hiện nó đang được nén định dạng bzip2
data: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/cde$ mv data data.bz2
bandit12@bandit:/tmp/cde$ bzip2 -d data.bz2     % Dùng lệnh bzip2 với tham số -d để giải nén file bz2, khi giải nén xong, nó sẽ tạo file mới có cùng tên lưu dữ liệu đã được giải nén, và xóa file ban đầu
bandit12@bandit:/tmp/cde$ file data
data: gzip compressed data, was "data4.bin", last modified: Sun Oct 25 13:37:03 2026, max compression, from Unix, original size modulo 2^32 20480
bandit12@bandit:/tmp/cde$ mv data data.gz
bandit12@bandit:/tmp/cde$ gzip -d data.gz
bandit12@bandit:/tmp/cde$ file data             % Kiểm tra định dạng file data, phát hiện nó đang được nén định dạng tar
data: POSIX tar archive (GNU)
bandit12@bandit:/tmp/cde$ mv data data.tar
bandit12@bandit:/tmp/cde$ tar -xf data.tar      % Dùng lệnh tar với tham số -xf để giải nén file tar
bandit12@bandit:/tmp/cde$ ls
data.tar  data.txt  data5.bin
bandit12@bandit:/tmp/cde$ file data5.bin
data5.bin: POSIX tar archive (GNU)
bandit12@bandit:/tmp/cde$ mv data5.bin data5.tar
bandit12@bandit:/tmp/cde$ tar -xf data5.tar
bandit12@bandit:/tmp/cde$ ls
data.tar  data.txt  data5.tar  data6.bin
bandit12@bandit:/tmp/cde$ file data6.bin
data6.bin: bzip2 compressed data, block size = 900k
bandit12@bandit:/tmp/cde$ mv data6.bin data6.bz2
bandit12@bandit:/tmp/cde$ bzip2 -d data6.bz2
bandit12@bandit:/tmp/cde$ ls
data.tar  data.txt  data5.tar  data6
bandit12@bandit:/tmp/cde$ file data6
data6: POSIX tar archive (GNU)
bandit12@bandit:/tmp/cde$ mv data6 data6.tar
bandit12@bandit:/tmp/cde$ tar -xf data6.tar
bandit12@bandit:/tmp/cde$ ls
data.tar  data.txt  data5.tar  data6.tar  data8.bin
bandit12@bandit:/tmp/cde$ file data8.bin
data8.bin: gzip compressed data, was "data9.bin", last modified: Sun Oct 25 13:37:03 2026, max compression, from Unix, original size modulo 2^32 49
bandit12@bandit:/tmp/cde$ mv data8.bin data8.gz
bandit12@bandit:/tmp/cde$ gzip -d data8.gz
bandit12@bandit:/tmp/cde$ ls
data.tar  data.txt  data5.tar  data6.tar  data8
bandit12@bandit:/tmp/cde$ file data8                        % Tiếp tục quá trình giải nén đến khi tìm được file định dạng text có thể đọc được
data8: ASCII text
bandit12@bandit:/tmp/cde$ cat data8
The password is qQYQiHOBPR8zR61qxYqX45quvihF2uzk
```

CÁCH 2: 
```tex
bandit12@bandit:~$ mktemp -d
/tmp/tmp.AtjmSQVw6b
```
- Dùng lệnh `mktemp` tạo và in ra thư mục tạm ngẫu nhiên dạng /tmp/tmp.XXXX.

## Level 13
```tex
bandit13@bandit:~$ ls                                                 %1
HINT  sshkey.private
bandit13@bandit:~$ file sshkey.private
sshkey.private: OpenSSH private key
bandit13@bandit:~$ cat HINT
If you have trouble with this level, note the following:

1) As for all other levels, this level has a website with information:
   https://overthewire.org/wargames/bandit/bandit14.html
2) No, the level is not broken. To verify, see:
   https://status.overthewire.org/
3) The current version of OverTheWire prevents logging in from one
   level to another via localhost. Log out, and see 1)
4) If you get errors, read the error message on your screen.
   We mean it!
bandit13@bandit:~$ pwd                                                 
/home/bandit13
bandit13@bandit:~$ exit
logout
Connection to bandit.labs.overthewire.org closed.
learning@DESKTOP-6FP7O8M:~$ scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .            %2
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

backend: gibson-0
bandit13@bandit.labs.overthewire.org's password:                                                                    %2.1
sshkey.private                                                                        100 2602     4.7KB/s   00:00
learning@DESKTOP-6FP7O8M:~$ ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org                      %3
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

backend: gibson-0
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0640 for 'sshkey.private' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "sshkey.private": bad permissions
bandit14@bandit.labs.overthewire.org's password:
learning@DESKTOP-6FP7O8M:~$ ls -l sshkey.private                                          %4.1
-rw-r----- 1 learning learning 2602 Dec 22 12:38 sshkey.private
learning@DESKTOP-6FP7O8M:~$ chmod 600 sshkey.private                                      %4.2
learning@DESKTOP-6FP7O8M:~$ ls -l sshkey.private
-rw------- 1 learning learning 2602 Dec 22 12:38 sshkey.private
learning@DESKTOP-6FP7O8M:~$ ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org
```
1) Kiểm tra thấy có file sshkey.private -> cần sử dụng command `ssh` với flag `-i` để sử dụng private key, và cần phải login từ localhost chứ không được login từ một user của server. -> cần sao chép file sshkey.private từ server vể loacal
2) Sử dụng command `scp` để copy file hoặc directory từ server về local:
  + `-P 220`: sử dụng port 2220 để truy cập vào server
  + `bandit13@bandit.labs.overthewire.org:`: thông tin user và ip của server
  + `/home/bandit13/sshkey.private`: đường dẫn tệp trên server
  + `.`: đường dẫn để lưu file ở local, `.` nghĩa là lưu ở thư mục hiện tại
  2.1 Sau khi chạy, nó sẽ yêu cầu nhập mật khẩu của user -> nhập đúng thì bắt đầu tải.
3) Sử dụng lệnh `ssh` để login vào level14 nhưng nhận lại lỗi **WARNING: UNPROTECTED PRIVATE KEY FILE!** vì ssh có cơ chế tự bảo vệ, nếu quyền truy cập quá lỏng lẻo (có nhiều người có thể truy cập được) thì sẽ thông báo lỗi, và không login -> cần điểu chỉnh quyền truy cập
4) Sử dụng `chmod` để điều chỉnh quyền truy cập của file sshkey.private:
  + 4.1: Kiểm tra quyền truy cập hiện tại `-rw-r-----` nhận thấy theo thứ tự: `-` nghĩa là file bình thường; `rw-` quyền của owner là read và write; `r--` quyền của group là read; `---` quyền của others.
  + 4.2: Dùng lệnh `chmod` để đổi quyền truy cập thành 600: 6 là quyền read và write của owner, còn lại không cấp quyền cho bất kì ai khác.
Đăng nhập vào level 14 bằng `ssh -i`

## Level 14
``` tex
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14
aaWecNkG4FhxJQxz07uiwzVP6bJiYS65
bandit14@bandit:~$ cat /etc/bandit_pass/bandit14 |nc localhost 30000
Correct!
pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7
```
Từ level trước, có gợi ý password của level 14 nằm trong /etc/bandit_pass/bandit14 -> dùng `cat` để đọc file. Dùng `nc` kết hợp `|` để gửi password vừa tìm được lên port 3000 ở localhost. Khi kết hợp vậy, nó sẽ tạo kết nối để gửi nội dung rồi tự động đóng kết nối đó.

## Level 15
CÁCH 1
```tex
bandit15@bandit:~$ echo "pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7" | openssl s_client -connect localhost:30001 -quiet
Connecting to 127.0.0.1
Can't use SSL_get_servername
depth=0 CN=SnakeOil
verify error:num=18:self-signed certificate
verify return:1
depth=0 CN=SnakeOil
verify return:1
Correct!
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
```
Sử dụng command `openssl s_client -connect localhost:30001 -quiet` để kết nối và gửi dữ liệu tới cổng 30001 qua lớp bảo mật SSL; flag `-quiet` dùng để ẩn các thông tin về chứng chỉ mà không cần dùng tới.

CÁCH 2
```tex
bandit15@bandit:~$ echo "pbLYuZtTg4MgaqfJx8jbA9gKKGqM68A7" | ncat --ssl localhost 30001
Correct!
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
```
Sử dụng command `ncat --ssl localhost 30001`, với ncat là bản cải tiến của `nc`, cho phép kết nối tới các cổng trong cả trường hợp có mã hóa và không mã hóa; khi có mã hóa ssl, thêm cờ `--ssl`

## Level 16
```tex
bandit16@bandit:~$ nmap -p 31000-32000 localhost                  %1.1
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-22 19:11 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00015s latency).
Other addresses for localhost (not scanned): ::1
Not shown: 996 closed tcp ports (conn-refused)
PORT      STATE SERVICE
31046/tcp open  unknown
31518/tcp open  unknown
31691/tcp open  unknown
31790/tcp open  unknown
31960/tcp open  unknown
bandit16@bandit:~$ nmap -sV -p 31046,31518,31691,31790,31960 localhost           %1.2 
Starting Nmap 7.98 ( https://nmap.org ) at 2026-12-22 19:12 +0000
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00012s latency).
Other addresses for localhost (not scanned): ::1

PORT      STATE SERVICE     VERSION
31046/tcp open  echo
31518/tcp open  ssl/echo
31691/tcp open  echo
31790/tcp open  ssl/unknown
31960/tcp open  echo
bandit16@bandit:~$ echo "kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V" | ncat --ssl localhost 31518   %1.3
kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V
bandit16@bandit:~$ echo "kS0Hf0u5HiXFwKMKFqXvPdOTNGGa0X8V" | ncat --ssl localhost 31790
Correct!
-----BEGIN OPENSSH PRIVATE KEY-----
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
-----END OPENSSH PRIVATE KEY-----
learning@DESKTOP-6FP7O8M:~$ cat > /tmp/sshkey16.private                                 %2
-----BEGIN OPENSSH PRIVATE KEY-----
..... 
-----END OPENSSH PRIVATE KEY-----
learning@DESKTOP-6FP7O8M:~$ ls -l /tmp/sshkey16.private                                %3 
-rw-r--r-- 1 learning learning 2602 Dec 22 19:39 /tmp/sshkey16.private
learning@DESKTOP-6FP7O8M:~$ chmod 600 /tmp/sshkey16.private
learning@DESKTOP-6FP7O8M:~$ ssh -i /tmp/sshkey16.private bandit17@bandit.labs.overthewire.org -p 2220
```
1) Tìm port đúng 
- Dùng lệnh `nmap -p` để tìm những port đang open nằm trong khoảng 31000-32000
- Thêm flag `-sV` để phân biệt cổng nào dùng ssl, cổng nào dùng kết nối thường 
- Sau khi chạy xong, phát hiện có 2 port dùng ssl, thử 2 cái và tìm ra port đúng, với kết quả trả về là private key

Việc chạy `-sV` sau là vì lệnh này chạy tốn nhiều thời gian, nên cần tìm một số port open trước, thì sẽ đỡ hơn
2) Dùng lệnh `cat > ` để tạo file mới và lưu nội dung private key, cần tạo như thế vì nếu đưa toàn bộ output ở trên sẽ bị thừa chữ correct
3) Chỉnh sửa quyền truy cập file và kết nối

## Level 17
```tex
bandit17@bandit:~$ ls
passwords.new  passwords.old
bandit17@bandit:~$ diff passwords.old passwords.new
42c42
< pmTDnZLl0kLXTAU71zRbREj4tnzETcSP
---
> OQxXZjELndr90zuhOTDYBEomI0SZITXI
```
Dùng lệnh `diff` để tìm ra sự khác biệt giữa 2 file và cách sửa để biến file cũ thành giống như file mới. Kết quả trả về là `42c42` nghĩa là dòng 42 của file cũ cần thay thế (nghĩa là `c`) bằng dòng 42 của file mới, 2 dòng kết quả tiếp theo lần lượt là dòng cần bỏ (dòng 42 ở file cũ), và dòng để thêm vào (dòng 42 ở file mới)

## Level 18
```tex
learning@DESKTOP-6FP7O8M:~$ ssh bandit18@bandit.labs.overthewire.org -p 2220 "cat readme"
```
Lúc dầu chạy như bình thường, phát hiện không thể mở phiên trò chuyện -> dùng lệnh `ssh` kèm theo dòng lệnh "cat readme" để chạy dòng lệnh đó từ xa mà không cần mở phiên làm việc

## Level 19
```tex
bandit19@bandit:~$ ls -la              %1
total 36
drwxr-xr-x   2 root     root      4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root      4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root       220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root      3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root       807 Feb 13  2026 .profile
-rwsr-x---   1 bandit20 bandit19 14880 Oct 25 13:37 bandit20-do
bandit19@bandit:~$ ./bandit20-do
Run a command as another user.
  Example: ./bandit20-do whoami
bandit19@bandit:~$ ./bandit20-do cat /etc/bandit_pass/bandit20
4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
```
1) Kiểm tra quyền thực thi của các file, phát hiện file bandit20-do có quyển thực thi 's' trong '-rwsr-x---'
2) Theo như gợi ý, chạy thử file bandit20-do để lấy thêm thông tin -> file bandit20-do có quyền thực thi các lệnh nằm sau nó -> có thể đọc được password

## Level 20
```tex 
bandit20@bandit:~$ ls -la
total 36
drwxr-xr-x   2 root     root      4096 Oct 25 13:37 .
drwxr-xr-x 150 root     root      4096 Oct 25 13:40 ..
-rw-r--r--   1 root     root       220 Feb 13  2026 .bash_logout
-rw-r--r--   1 root     root      3851 Oct 25 13:21 .bashrc
-rw-r--r--   1 root     root       807 Feb 13  2026 .profile
-rwsr-x---   1 bandit21 bandit20 15604 Oct 25 13:37 suconnect
bandit20@bandit:~$ echo "4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA" | nc -lp 12345 &
[1] 64
bandit20@bandit:~$ ./suconnect 12345
Read: 4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA
Password matches, sending next password
bW9kBv5WC3P4yoDyf12LSdGuNz5ka6hY
[1]+  Done                       echo "4pIjcunZ0fK2vmp3IwfG8Vf7VhxD6pOA" | nc -lp 12345
```
Theo đề bài, ta cần mở một cổng port để khi thực thi file `./suconnect`, nó sẽ kết nối tới cổng port đấy -> dùng lệnh `nc -lp` để mở cổng, với `l` là lắng nghe (tức là đóng vai trò là server), `p` là cổng port, sử dụng `&` để lệnh này chạy ngầm. Sau đó chạy file `./suconnect` với cổng port vừa mở ở trên