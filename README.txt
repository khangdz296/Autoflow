TRIEN KHAI DNS / SMTP CALLBACK TREN GITHUB ACTIONS

File can dua len GitHub:
  .github/workflows/dns-smtp-callback.yml

1. Mo repo GitHub ban muon dung (hoac tao mot repo rieng).
2. Chon Add file > Create new file.
3. Dat ten file: .github/workflows/dns-smtp-callback.yml
4. Dan toan bo noi dung file workflow duoc cung cap, commit vao default branch.
5. Mo tab Actions > DNS and SMTP callbacks > Run workflow.
6. Chon 10 phut (mac dinh), bam Run workflow.
7. Mo job callbacks > Collect callbacks - copy the domain from this step.
8. Tim dong CALLBACK DOMAIN va copy domain. Phien nay khac phien tren web.
9. Trong thoi gian job chay:
   - DNS: chay nslookup DOMAIN_VUA_COPY tren may cua ban.
   - SMTP: gui email thu toi test@DOMAIN_VUA_COPY tu mail client cua ban.
     MX lookup chi la DNS; SMTP can mail server thuc su ket noi va gui thu.
10. Khi job hoan tat, mo Summary > Artifacts > tai callback-logs-...zip.

Ket qua:
  callback-domain.txt : domain cua phien.
  interactions.jsonl : tat ca interaction do public server tra ve.
  dns.jsonl          : chi su kien DNS.
  smtp.jsonl         : chi su kien SMTP (gom raw-request neu server cung cap).

Workflow chi chay thu cong, khong can AWS, domain rieng, token AWS hay GitHub secret.
Workflow tai Interactsh client v1.4.1 va kiem tra SHA-256 truoc khi chay.
Thoi gian thu log duoc dem tu khi domain san sang; cong 6 giay de lay poll cuoi.
Public server co the tam thoi khong san sang; neu dang ky phien that bai, chay lai.
Khong co SMTP event neu ben gui bi chan cong 25 hoac tu choi domain callback.
IP trong log DNS thuong la IP recursive resolver, khong phai may gui ban dau.
Dung client sau 10 phut khong dam bao domain public ngung resolve ngay.

Log duoc luu lam artifact 3 ngay. Neu repo public, log Actions co the duoc xem cong khai.
Interactsh public khong phat sinh phi AWS; GitHub Actions/artifact van theo quota
va chinh sach billing cua tai khoan GitHub. Repo private co the ton quota phut chay.

Repo: https://github.com/khangdz296/Autoflow
