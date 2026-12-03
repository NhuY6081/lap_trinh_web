## Thông tin sinh viên
### Họ tên: Nguyễn Thị Như Ý
### MSSV: K235480106081
### Lớp: K59KTP.K01
## Đề bài
Bài tập 1: Xây dựng hạ tầng máy chủ và triển khai đa tên miền (Multi-domain Hosting)
Thiết lập môi trường hệ điều hành: Khởi tạo môi trường ảo hóa Linux OS (lựa chọn một trong các nền tảng: Hyper-V, VirtualBox, VMware hoặc WSL).

Cài đặt công cụ điều phối container: Cài đặt và cấu hình hoàn chỉnh Docker cùng Docker Compose trên hệ điều hành vừa thiết lập.

Triển khai hệ thống dịch vụ (Microservices): Sử dụng docker-compose.yml để khởi chạy đồng thời các dịch vụ: nginx, nodered, mariadb, phpmyadmin và cloudflared (yêu cầu sử dụng tên miền thực tế).

Cấu hình Web Server (Reverse Proxy / Virtual Host): Cấu hình Nginx để vận hành độc lập 02 website tĩnh hoặc động tương ứng với 02 tên miền (hoặc tên miền phụ) khác nhau.

Bài tập 2: Xây dựng và tích hợp dịch vụ API (Thực hiện kế thừa trên hạ tầng Bài tập 1)
Phát triển Backend API: Sử dụng Node-RED (kết hợp các node http in, function, http response) để xây dựng một RESTful API đơn giản với thuật toán xử lý dữ liệu do sinh viên tự thiết kế.

Định dạng dữ liệu JSON phản hồi:

JSON
{
  "ok": 1,
  "msg": "thành công",
  "dssv": [
    {"name": "Cốp", "money": 123},
    {"name": "David", "money": 456}
  ]
}
Định tuyến API qua Reverse Proxy: Cấu hình Nginx (sử dụng location và proxy_pass) để định tuyến yêu cầu từ phía Client tới dịch vụ Node-RED, đảm bảo giao diện Web có thể gọi API thông qua JavaScript mà không gặp lỗi bảo mật (như CORS hoặc Mixed Content).

Tích hợp Frontend: Lập trình mã nguồn JavaScript (sử dụng fetch API hoặc AJAX) nhúng vào trang HTML để gửi yêu cầu, nhận dữ liệu JSON từ API trên và hiển thị kết quả trực quan lên giao diện người dùng.

## Bài làm 
### Bài 1
Môi trường triển khai
Hệ thống được thực hiện trên máy tính Windows, sử dụng Windows Subsystem for Linux (WSL) để chạy Ubuntu. Ubuntu cung cấp môi trường dòng lệnh Linux để quản lý Docker và các tệp cấu hình của dự án.
Kiểm tra phiên bản WSL từ Windows PowerShell:
wsl -l -v


Kiểm tra phiên bản Ubuntu:
lsb_release -a

2.2. Kiểm tra Docker và Docker Compose
Docker được sử dụng để đóng gói và chạy từng dịch vụ trong container. Docker Compose cho phép khai báo và khởi động nhiều container thông qua một tệp cấu hình thống nhất.
docker --version
	docker compose version
	docker ps -a
Hai lệnh đầu dùng để kiểm tra phiên bản Docker Engine và Docker Compose. Lệnh docker ps -a liệt kê các container, kể cả container đã dừng.
2.3. Cấu trúc thư mục dự án
Qua kiểm tra thư mục dự án hiện tại, các thành phần chính đã được xác định như sau:
 cloudflared
├── docker-compose.yml
├── mariadb
│   ├── aria_log.00000001
│   ├── aria_log_control
│   ├── dbtest  [error opening dir]
│   ├── ddl_recovery.log
│   ├── ib_buffer_pool
│   ├── ib_logfile0
│   ├── ibdata1
│   ├── ibtmp1
│   ├── mariadb_upgrade_info
│   ├── multi-master.info
│   ├── mysql  [error opening dir]
│   ├── performance_schema  [error opening dir]
│   ├── sys  [error opening dir]
│   ├── tc.log
│   ├── undo001
│   ├── undo002
│   └── undo003
├── nginx
│   ├── conf.d
│   │   └── default.conf
│   └── html
│       ├── index.html
│       ├── index1.html
│       ├── index1.html.save
│       ├── index2.html
│       ├── script.js
│       └── style.css
├── nodered
│   ├── flows.json
│   ├── lib
│   │   └── flows
│   ├── node_modules
│   ├── package.json
│   └── settings.js
└── phpmyadmin/
Các tệp đã được xác định trong dự án gồm nginx/conf.d/default.conf, nginx/html/index.html, index1.html, index2.html, script.js, style.css và nodered/flows.json. Thư mục mariadb chứa dữ liệu lưu trữ thực tế; một số thư mục con thuộc quyền sở hữu của tài khoản hệ thống bên trong container nên lệnh find có thể trả về Permission denied. Đây không phải căn cứ để xóa hoặc thay đổi quyền thư mục dữ liệu.
2.4. Triển khai dịch vụ bằng Docker Compose
Tệp docker-compose.yml khai báo các dịch vụ của hệ thống. Theo cấu trúc bài đã triển khai, các dịch vụ mục tiêu gồm Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflared. Các container có thể giao tiếp với nhau thông qua mạng Docker được khai báo trong Compose.
Khởi động hệ thống:
cd ~/docker-server
docker compose up -d
docker compose ps

File docker_compose.yml
services:
  nginx:
    image: nginx:latest
    container_name: nginx
    ports:
      - "80:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d
      - ./nginx/html:/usr/share/nginx/html
    depends_on:
      - nodered
    restart: unless-stopped

  nodered:
    image: nodered/node-red:latest
    container_name: nodered
    ports:
      - "1880:1880"
    volumes:
      - ./nodered:/data
    restart: unless-stopped

  mariadb:
    image: mariadb:latest
    container_name: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: 123456
      MYSQL_DATABASE: testdb
      MYSQL_USER: testuser
      MYSQL_PASSWORD: 123456
    volumes:
      - ./mariadb:/var/lib/mysql
    restart: unless-stopped
phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    depends_on:
      - mariadb
    restart: unless-stopped

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: cloudflared
    environment:
      TUNNEL_TOKEN: "eyJhIjoiMTljYmZlMTQxZmQ3MzEyMDAyM2Y5Nzg3NDUyMmRlMWIiLCJ0IjoiMjZiOTk5YzEtNzZmNC00YWFlLWI1ZDUtN2QxMTVmZjhmMWJiIiwicyI6IlpqZzFPVFV6TVRVdF>
    command: tunnel --no-autoupdate run
restart: unless-stopped
Docker run hello word

2.5. Triển khai Nginx và cấu hình Virtual Host
Nginx là Web Server tiếp nhận yêu cầu từ trình duyệt và trả về nội dung website. Để phục vụ nhiều website trên cùng một máy chủ, Nginx sử dụng cơ chế Virtual Host. Chỉ thị server_name xác định tên miền mà mỗi khối server xử lý.
Tệp cấu hình đã tìm thấy trong dự án: nginx/conf.d/default.conf. Để đáp ứng yêu cầu hai website trên hai sub-domain thật, cần kiểm tra tệp này có hai khối server tương ứng và mỗi khối phục vụ đúng nội dung.
Cấu trúc Virtual Host :
server {
    listen 80;
    server_name web1.ys.id.vn;
    root /usr/share/nginx/html;
    location / {
        try_files /index1.html =404;
    }
}
server {
    listen 80;
    server_name web2.ys.id.vn;
    root /usr/share/nginx/html;
    location / {
        try_files /index2.html =404;
    }
}
Kiểm tra cú pháp Nginx:
docker exec -it nginx nginx -t
2.6. Cấu hình Cloudflare Tunnel và tên miền phụ
Cloudflare Tunnel cho phép công khai dịch vụ nội bộ ra Internet thông qua kết nối do cloudflared thiết lập. Người dùng truy cập sub-domain công khai; Cloudflare chuyển yêu cầu qua Tunnel đến dịch vụ đích đã khai báo.
Trong Cloudflare Zero Trust, Public Hostname cần được cấu hình cho từng sub-domain. Nếu cả hai website được phục vụ bởi cùng Nginx, các hostname có thể cùng trỏ đến dịch vụ Nginx trong mạng Docker; Nginx phân biệt website dựa trên hostname.
Trạng thái Cloudflare Tunnel

hai sub-domain

Website thứ nhất qua domain thật

Website thứ hai qua domain thật

2.7. Kiểm tra các dịch vụ hỗ trợ
Node-RED được truy cập qua cổng đã ánh xạ trong Docker, thường là http://localhost:1880 nếu cấu hình sử dụng cổng mặc định. phpMyAdmin được truy cập theo cổng host được ánh xạ trong docker ps; không tự mặc định một cổng nếu chưa kiểm tra.
MariaDB là dịch vụ lưu trữ dữ liệu. phpMyAdmin là giao diện quản trị, sử dụng tài khoản MariaDB để đăng nhập. Trong quá trình kiểm tra trước đây, tệp docker-compose.yml có các biến MYSQL_ROOT_PASSWORD, MYSQL_DATABASE, MYSQL_USER và MYSQL_PASSWORD. 
Phpadmin
Ds các bảng


Các thủ tục 


Các user

mariaDB và cơ sỏ dữ liệu

Tổng kết Bài tập 1
Bài tập 1 hướng đến việc xây dựng môi trường triển khai website trên nền tảng Linux và Docker. Thông qua Docker Compose, các dịch vụ được tổ chức thành các container độc lập, có thể quản lý và vận hành thống nhất. Nginx cung cấp website và xử lý định tuyến; Node-RED cung cấp môi trường Backend; MariaDB lưu trữ dữ liệu; phpMyAdmin hỗ trợ quản trị cơ sở dữ liệu; Cloudflared tạo kết nối công khai qua Cloudflare Tunnel.
