## Level 21
```tex
bandit21@bandit:~$ ls -la /etc/cron.d/                 %1
total 56
drwxr-xr-x   2 root root  4096 Oct 26 15:51 .
drwxr-xr-x 128 root root 12288 Dec  5 23:21 ..
-rw-r--r--   1 root root   102 Nov  5  2025 .placeholder
-r--r-----   1 root root    47 Oct 25 13:37 behemoth4_cleanup
-rw-r--r--   1 root root   127 Oct 26 15:51 clean_tmp
-rw-r--r--   1 root root   120 Oct 25 13:37 cronjob_bandit22
-rw-r--r--   1 root root   122 Oct 25 13:37 cronjob_bandit23
-rw-r--r--   1 root root   120 Oct 25 13:37 cronjob_bandit24
-rw-r--r--   1 root root   188 Feb 13  2026 e2scrub_all
-r--r-----   1 root root    48 Oct 25 13:39 leviathan5_cleanup
-rw-------   1 root root   138 Oct 25 13:39 manpage3_resetpw_job
-rwx------   1 root root    52 Oct 25 13:41 otw-tmp-dir
bandit21@bandit:~$ cd /etc/cron.d/
bandit21@bandit:/etc/cron.d$ cat cronjob_bandit22           %2
@reboot bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
* * * * * bandit22 /usr/bin/cronjob_bandit22.sh &> /dev/null
bandit21@bandit:/etc/cron.d$ cat bandit22 /usr/bin/cronjob_bandit22.sh   %3
#!/bin/bash
chmod 644 /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat /etc/bandit_pass/bandit22 > /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
cat: bandit22: No such file or directory
bandit21@bandit:/etc/cron.d$ cat /etc/bandit_pass/bandit22
cat: /etc/bandit_pass/bandit22: Permission denied
bandit21@bandit:/etc/cron.d$ cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv
RYVux2rHEm9tiXHmLFzuR7Vhx6AZQMEz
```
1) Theo gợi ý, xem cấu trúc thư mục /etc/cron.d/ để xem có file nào đang được config để chạy
2) Đọc config của file cronjob_bandit22, kết quả trả về là dòng config với: 
- @reboot : là tự động chạy file /usr/bin/cronjob_bandit22.sh ngay khi kết nối tới server
- `* * * * *` : lịch chạy của file 5 dấu sao nghĩa là chạy mỗi phút một lần.
- bandit22 : tài khoản người dùng user được dùng để chạy lệnh
- /usr/bin/cronjob_bandit22.sh : đường dẫn file cần chạy
- &> /dev/null : điều hướng để mọi thông báo lỗi không in ra màn hình
3) Đọc file thực thi, phát hiện thấy lệnh đọc file /etc/bandit_pass/bandit22 rồi lưu vào /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv, thử chạy để đọc trực tiếp file /etc/bandit_pass/bandit22 thì không được (nghĩa là không có quyền đọc file này), nên ta chuyển qua đọc file lưu kết quả /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv (có thể đọc được file này vì trước đó đã được cấp quyền để đọc chmod 644) và được mật khẩu cần tìm

## Level 22
```tex
bandit22@bandit:/etc/cron.d$ ls -la
total 56
drwxr-xr-x   2 root root  4096 Oct 26 15:51 .
drwxr-xr-x 128 root root 12288 Dec  5 23:21 ..
-rw-r--r--   1 root root   102 Nov  5  2025 .placeholder
-r--r-----   1 root root    47 Oct 25 13:37 behemoth4_cleanup
-rw-r--r--   1 root root   127 Oct 26 15:51 clean_tmp
-rw-r--r--   1 root root   120 Oct 25 13:37 cronjob_bandit22
-rw-r--r--   1 root root   122 Oct 25 13:37 cronjob_bandit23
-rw-r--r--   1 root root   120 Oct 25 13:37 cronjob_bandit24
-rw-r--r--   1 root root   188 Feb 13  2026 e2scrub_all
-r--r-----   1 root root    48 Oct 25 13:39 leviathan5_cleanup
-rw-------   1 root root   138 Oct 25 13:39 manpage3_resetpw_job
-rwx------   1 root root    52 Oct 25 13:41 otw-tmp-dir
bandit22@bandit:/etc/cron.d$ cat cronjob_bandit23
@reboot bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
* * * * * bandit23 /usr/bin/cronjob_bandit23.sh  &> /dev/null
bandit22@bandit:/etc/cron.d$ cat /usr/bin/cronjob_bandit23.sh   %1
#!/bin/bash

myname=$(whoami)        %1.1
mytarget=$(echo I am user $myname | md5sum | cut -d ' ' -f 1)      %1.2

echo "Copying passwordfile /etc/bandit_pass/$myname to /tmp/$mytarget"

cat /etc/bandit_pass/$myname > /tmp/$mytarget         %1.3
bandit22@bandit:/etc/cron.d$ file /tmp/$mytarget
/tmp/: sticky, directory
bandit22@bandit:/etc/cron.d$ echo I am user bandit23 | md5sum | cut -d ' ' -f 1   %2
8ca319486bfbbc3663ea0fbe81326349
bandit22@bandit:/etc/cron.d$ cat /tmp/8ca319486bfbbc3663ea0fbe81326349
gKXDTAXnIz3OBxiPjRZ2uqutUlPZrBsw
```
1) Đọc file thực thi, kết quả trả về gồm các bước: 
- 1.1. Gán myname là user đang thực thi ($(whoami)), nghĩa là bandit23
- 1.2. Gán target là một chuỗi đã được mã hóa
- 1.3 Lưu mật khẩu vào file tạm thời có tên là target
2) Để đọc được file target, cần tìm targer, nên cần chạy lệnh `echo I am user bandit23 | md5sum | cut -d ' ' -f 1`, đọc file và thu được mật khẩu, cần thay rõ tên thay vì dùng `$(whoami)` vì ta đang dùng user bandit22 để chạy, thì `$(whoami)` sẽ trả về là bandit22, và đưa ra kết quả không chính xác

## Level 23

```tex
bandit23@bandit:~$ cd /etc/cron.d/
bandit23@bandit:/etc/cron.d$ ls
behemoth4_cleanup  cronjob_bandit22  cronjob_bandit24  leviathan5_cleanup    otw-tmp-dir
clean_tmp          cronjob_bandit23  e2scrub_all       manpage3_resetpw_job
bandit23@bandit:/etc/cron.d$ cat cronjob_bandit24
@reboot bandit24 /usr/bin/cronjob_bandit24.sh &> /dev/null
* * * * * bandit24 /usr/bin/cronjob_bandit24.sh &> /dev/null
bandit23@bandit:/etc/cron.d$ cat /usr/bin/cronjob_bandit24.sh    %1 
#!/bin/bash

shopt -s nullglob

myname=$(whoami)

cd /var/spool/"$myname"/foo || exit
echo "Executing and deleting all scripts in /var/spool/$myname/foo:"
for i in * .*;
do
    if [ "$i" != "." ] && [ "$i" != ".." ];
    then
        echo "Handling $i"
        owner="$(stat --format "%U" "./$i")"
        if [ "${owner}" = "bandit23" ] && [ -f "$i" ]; then
            timeout -s 9 60 "./$i"
        fi
        rm -rf "./$i"
    fi
bandit23@bandit:/etc/cron.d$ mkdir /tmp/mypassword
bandit23@bandit:/etc/cron.d$ cat << "end"  > /tmp/mypassword/bandit24.sh    %2
#!/bin/bash
cat /etc/bandit_pass/bandit24 > /tmp/guoanncxkz
chmod 644 /tmp/guoanncxkz
end
bandit23@bandit:/etc/cron.d$ chmod 777 /tmp/mypassword/bandit24.sh        %3
bandit23@bandit:/etc/cron.d$ cp /tmp/mypassword/bandit24.sh /var/spool/bandit24/foo/bandit24.sh   %4
bandit23@bandit:/etc/cron.d$ cat /tmp/guoanncxkz       %5
hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv
```
1) Đọc file thực thi, thấy không có file để đọc mật khẩu, chỉ cung cấp 1 thư mục, và chạy toàn bộ file trong thư mục đó rồi xóa. -> cần tạo file để lấy mật khẩu rồi copy sang thư mục thực thi (vì sau khi thực thi xong nó sẽ xóa toàn bộ file trong đó, nên cần lưu ở một nơi cố định, đề phòng khi phải tạo lại file)
2) Tạo một file trong `/tmp` để lưu file thực thi
3) Cấp quyền để user bandit 24 có thể đọc và copy được
4) Copy file `/tmp/mypassword/bandit24.sh` vào thư mục để thực thi, cần đợi một thời gian, vì file này 1' mới thực thi 1 lần
5) Đọc file lưu lại kết quả

## Level 24
```tex
bandit24@bandit:~$ mkdir /tmp/bruteforce24
bandit24@bandit:~$ for i in {0000..9999}; do echo "hVQMk3lJNsmQ7VF3ubyrNNBom7BOgVXv $i"; done > /tmp/bruteforce24/list.txt
bandit24@bandit:~$ nc localhost 30002 < /tmp/bruteforce24/list.txt | grep -v "Wrong!"
I am the pincode checker for user bandit25. Please enter the password for user bandit24 and the secret pincode on a single line, separated by a space.
Correct!
The password of user bandit25 is SoHfqMOEqIX2IYKVciZxvgpR9a2Djx4P
```
- Cần thử tất cả mã pin từ 0000-9999 -> tạo một file lưu tất cả các mã pin thay vì nhập bằng tay.
- Dùng lệnh for để duyệt hết tất cả mã pin, và gộp chung nó với mật khẩu của bandit24, rồi lưu vào file list
- Input list vào `nc localhost 30002`, rồi xóa hết những kết quả trả về là không đúng `grep -v "Wrong!"`

## Level 25
```tex
bandit25@bandit:~$ grep bandit26 /etc/passwd    %1
bandit26:x:11026:11026:bandit level 26:/home/bandit26:/usr/bin/showtext
bandit25@bandit:~$ cat /usr/bin/showtext
#!/bin/sh               %2

export TERM=linux

exec more ~/text.txt                         
exit 0
learning@DESKTOP-6FP7O8M:~$ ssh -p 2220 bandit26@bandit.labs.overthewire.org -i bandit26.sshkey
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

.....
--[ More information ]--

  For more information regarding individual wargames, visit
  http://www.overthewire.org/wargames/

  For support, questions or comments, contact us on discord or IRC.

  Enjoy your stay!

  _                     _ _ _   ___   __
 | |                   | (_) | |__ \ / /
 | |__   __ _ _ __   __| |_| |_   ) / /_
:shell             %3
bandit26@bandit:~$
```
1) Dùng lệnh `grep bandit26 /etc/passwd` để tìm kiếm và hiển thị dòng thông tin tài khoảng của user bandit26 (file `/etc/passwd` là file lưu thông tin của tất cả user trong server, nhưng không bao gồm mật khẩu) kết quả trả về theo thứ tự là: 
- `bandit26` : username
- `11026`: thứ tự là UID, GID, là mã định danh của người dùng và của nhóm người dùng
- `bandit level 26`: thông tin thêm của user
- `/home/bandit26` : thư mục mặc định khi user đăng nhập
- `/usr/bin/showtext` : login shell, là chương trình shell chạy sau khi đăng nhập, thông thường là `/bin/bash` nhưng ở đây lại là shell khác, cũng là lí do vì sao khi login thì lại bị logout ngay lập tức
2) Đọc file `/usr/bin/showtext`, dòng đầu tiên là `#!/bin/sh` nghĩa là dùng shell `#!/bin/sh` để chạy. `exec more ~/text.txt` :
- `more ~/text.txt` : mở và hiển thị nội dung tệp text.txt
- `exec` : thay thế toàn bộ tiến trình hiện tại bằng lệnh `more`, nghĩa là khi `more` thực hiện xong, phiên kết nối cũng đóng ngay lập tức
-> Có thể ngắt lệnh more bằng cách thu gọn cửa sổ shell, khi đó, lệnh more sẽ bị dừng giữa chừng vì không đủ chỗ để hiện chữ
3) Sau khi lệnh `more` dừng, ấn phím `v` (không ấn thêm gì khác) để mở trình soạn thảo `vi`, lúc đấy sẽ hiện giao diện `vi`, với file đang thực thi là `/text.txt`, nhập `:set shell=/bin/bash` để cấu hình lại, vì nếu chạy tiếp nó sẽ chạy tiếp cấu hình cũ và bị logout tiếp. Cuối dùng `:shell` để thoát `vi` và mở cửa sổ shell

## Level 26
```tex
bandit26@bandit:~$ ls
bandit27-do  text.txt
bandit26@bandit:~$ ./bandit27-do cat /etc/bandit_pass/bandit27
STJLJBRRphMxKB392CT4iOr5CbzPU9ER
```

## Level 27
```tex
learning@DESKTOP-6FP7O8M:~$ git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo   %1
Cloning into 'repo'...
                         _                     _ _ _
                        | |__   __ _ _ __   __| (_) |_
                        | '_ \ / _` | '_ \ / _` | | __|
                        | |_) | (_| | | | | (_| | | |_
                        |_.__/ \__,_|_| |_|\__,_|_|\__|


                      This is an OverTheWire game server.
            More information on http://www.overthewire.org/wargames

backend: gibson-1
bandit27-git@bandit.labs.overthewire.org's password:
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (3/3), done.
learning@DESKTOP-6FP7O8M:~$ ls
bandit-writeup  bandit26.sshkey  connect.sh  key17.private  private-key  repo  sshkey.private
learning@DESKTOP-6FP7O8M:~$ cd repo
learning@DESKTOP-6FP7O8M:~/repo$ ls
README
learning@DESKTOP-6FP7O8M:~/repo$ cat README
The password to the next level is: y8Yd2ssKcpHpud7UvOSOxwamRMzIGIeQ
```
1) Dùng lệnh `git clone ` để clone repo.

## Level 28
```tex
learning@DESKTOP-6FP7O8M:~/repo2$ git log
commit eaed9252bd8c2784382d3499ea2167277fc17472 (HEAD, origin/master, origin/HEAD, master)
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:26 2026 +0000

    fix info leak

commit 26663cf19bf4014c5f9dc845b9e8feef90a84660
Author: Morla Porla <morla@overthewire.org>
Date:   Sun Oct 25 13:37:26 2026 +0000

    add missing data

commit 40f82538831252cec29b2d3d22ec5774369a9325
Author: Ben Dover <noone@overthewire.org>
Date:   Sun Oct 25 13:37:26 2026 +0000

    initial commit of README.md
learning@DESKTOP-6FP7O8M:~/repo2$ git checkout 26663cf19bf4014c5f9dc845b9e8feef90a84660
Previous HEAD position was eaed925 fix info leak
HEAD is now at 26663cf add missing data
learning@DESKTOP-6FP7O8M:~/repo2$ ls
README.md
learning@DESKTOP-6FP7O8M:~/repo2$ cat README.md
# Bandit Notes
Some notes for level29 of bandit.

## credentials

- username: bandit29
- password: Em7eGtqaMySwNFjCpwzzHhLhospOcdt0
```
1) Dùng lệnh `git clone ` để clone repo.
2) Kiểm tra lệnh `git log` thấy có commit `26663cf` với nội dung `add missing data` -> suy đoán password có thể ở commit này
3) Quay ngược về commit bằng `git checkout`, cat nội dung `README.md` thấy password

## Level 29
```tex
learning@DESKTOP-6FP7O8M:~/repo4$ git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/dev
  remotes/origin/master
  remotes/origin/sploits-dev
learning@DESKTOP-6FP7O8M:~/repo4$ git checkout remotes/origin/dev
Note: switching to 'remotes/origin/dev'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at 6a3b865 add data needed for development
learning@DESKTOP-6FP7O8M:~/repo4$ ls
README.md  code
learning@DESKTOP-6FP7O8M:~/repo4$ cat README.md
# Bandit Notes
Some notes for bandit30 of bandit.

## credentials

- username: bandit30
- password: jq9Dfg2rXsfYsWMgFuKlXhphjdH7USgX
```
1) Dùng lệnh `git clone ` để clone repo.
2) Kiểm tra lệnh `git branch -a` thấy có branch `remotes/origin/dev` -> suy đoán password có thể ở branch này
3) Quay ngược về branch bằng `git checkout`, cat nội dung `README.md` thấy password

## Level 30
```tex
learning@DESKTOP-6FP7O8M:~/repo5$ git tag
secret
learning@DESKTOP-6FP7O8M:~/repo5$ git show secret
82NkymblpGBYmIXG6ZQ8YldBYstHpfUf
```
- Dùng `git tag` để tìm các tag đang có
- Dùng `git show` để đọc các tag đó