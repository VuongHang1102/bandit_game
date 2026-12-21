## Level 11 -> Level 12

bandit11@bandit:~$ cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
The password is GROozWPO8QyN0mGrjUkID0WCYkZiQxrN

**Giải thích:** Dùng lệnh `cat` để đọc nội dung file `data.txt`, sau đó dùng pipe (`|`) chuyển sang lệnh `tr` để ánh xạ lại bảng chữ cái dịch đi 13 vị trí (`A-Z` -> `N-ZA-M` và `a-z` -> `n-za-m`).