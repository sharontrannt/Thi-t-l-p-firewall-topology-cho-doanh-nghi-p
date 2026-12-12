# Thiết lập firewall topology cho mạng doanh nghiệp

Đề tài môn An toàn mạng, Học viện Công nghệ Bưu chính Viễn thông (cơ sở TP.HCM), 2023.

Dựng mạng ba vùng WAN, LAN, DMZ với pfSense; Windows Server 2019 cung cấp Active Directory và DHCP; người dùng bên ngoài truy cập mạng LAN qua OpenVPN xác thực LDAP.

## Sơ đồ mạng

```
                Internet
                   │ WAN (DHCP, 192.168.190.10/24)
             ┌─────┴─────┐
             │  pfSense  │
             └──┬─────┬──┘
  LAN 192.168.10.1/24  DMZ 11.0.0.1/24
                │     │
          Windows 10  Windows Server 2019
         192.168.10.2      11.0.0.2
```

| Máy ảo | Cấu hình | Card mạng |
|---|---|---|
| pfSense | 2 GB RAM, 2 CPU, 60 GB | NAT (WAN), 2 LAN Segment (LAN, DMZ) |
| Windows 10 | 4 GB RAM, 4 CPU, 60 GB | LAN Segment |
| Windows Server 2019 | 3.3 GB RAM, 4 CPU, 85 GB | LAN Segment (DMZ) |

Domain: `ad.nhom.com`

## Các bước triển khai

1. **pfSense:** đặt IP LAN trên console, vào web GUI (tài khoản mặc định, đổi mật khẩu ngay trong wizard), cấu hình hostname, DNS, múi giờ `Asia/Ho_Chi_Minh`, WAN và LAN.
2. **DMZ:** thêm interface thứ ba, đặt tên DMZ, IP tĩnh `11.0.0.1/24`.
3. **Windows Server:** IP `11.0.0.2`, gateway `11.0.0.1`, cài Active Directory và DHCP Server.
4. **DHCP:** tạo scope `LAN` từ `192.168.10.2` đến `192.168.10.10`, gateway `192.168.10.1`, authorize server.
5. **DHCP Relay:** bật trên pfSense cho interface LAN, trỏ về `11.0.0.2`.
6. **NAT Port Forward:** cấu hình HTTP (80) và HTTPS (443) từ WAN vào LAN và DMZ.
7. **Domain:** join máy Windows 10, tạo `User001`, `User002`, group `UserGroup`, cấp quyền Remote Desktop.
8. **Remote LAN đến DMZ:** kiểm tra ping, cấp quyền đăng nhập qua Remote Desktop, RDP vào server.
9. **LDAP:** tạo OU `pfsense`, thêm Authentication Server trên pfSense trỏ về `11.0.0.2:389`, lấy Base DN và Bind credentials bằng ADSI Edit.
10. **OpenVPN:** chạy Wizard với backend LDAP, tạo CA và server certificate, cổng 1194 trên WAN, tự thêm firewall rule.
11. **Client:** cài package `openvpn-client-export`, tải bộ cài Windows và đăng nhập bằng user domain.

## Kết quả kiểm thử

- Máy LAN nhận IP từ DHCP server bên DMZ.
- Máy LAN ping và Remote Desktop được tới server DMZ.
- pfSense xác thực được user Active Directory qua LDAP.
- Máy vật lý kết nối OpenVPN, ping và Remote Desktop được vào máy LAN.

## Lưu ý khi triển khai lại

- Hai rule NAT cùng cổng WAN (80 hoặc 443) trỏ tới hai đích thì chỉ rule đứng trên có hiệu lực. Nên chỉ publish dịch vụ ở DMZ, không forward thẳng vào LAN.
- LDAP trong lab chạy TCP thường (389) và bind bằng Administrator. Môi trường thật nên dùng LDAPS và một service account chỉ có quyền đọc.

## Nhóm thực hiện

Giảng viên: Đàm Minh Lịnh

| Họ tên | MSSV |
|---|---|
| Trần Ngô Gia Tự | N20DCAT055 |
| Ngô Huỳnh Vĩnh Phú | N20DCAT043 |
