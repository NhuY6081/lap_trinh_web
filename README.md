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

Phát triển Backend API: Sử dụng Node-RED (kết hợp các node http in, function, http response) để xây dựng một RESTful API đơn giản với thuật toán xử lý dữ liệu do 
sinh viên tự thiết kế.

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

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-11-30 211100(1)" src="https://github.com/user-attachments/assets/d1eacd04-8f7f-4819-b8a8-d1b55b7b45e4" />

Kiểm tra phiên bản Ubuntu:

lsb_release -a

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-11-30 224506(1)(1)" src="https://github.com/user-attachments/assets/b95fc04e-5126-4044-9b79-6530a5964fb5" />


2.2. Kiểm tra Docker và Docker Compose
Docker được sử dụng để đóng gói và chạy từng dịch vụ trong container. Docker Compose cho phép khai báo và khởi động nhiều container thông qua một tệp cấu hình thống nhất.

docker --version

	docker compose version
	
	docker ps -a

Hai lệnh đầu dùng để kiểm tra phiên bản Docker Engine và Docker Compose. Lệnh docker ps -a liệt kê các container, kể cả container đã dừng.

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-03 143446(1)" src="https://github.com/user-attachments/assets/fe28e980-0c5d-4b76-ad23-7780dd97b0bd" />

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

Các tệp đã được xác định trong dự án gồm nginx/conf.d/default.conf, nginx/html/index.html, index1.html, index2.html, script.js, style.css và nodered/flows.json. 

Thư mục mariadb chứa dữ liệu lưu trữ thực tế; một số thư mục con thuộc quyền sở hữu của tài khoản hệ thống bên trong container nên lệnh find có thể trả về Permission denied.

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-11-30 224319(1)" src="https://github.com/user-attachments/assets/c8b65baf-629b-4163-8dee-3e14ea7e52d8" />

2.4. Triển khai dịch vụ bằng Docker Compose

Tệp docker-compose.yml khai báo các dịch vụ của hệ thống. Theo cấu trúc bài đã triển khai, các dịch vụ mục tiêu gồm Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflared. Các container có thể giao tiếp với nhau thông qua mạng Docker được khai báo trong Compose.

Khởi động hệ thống:

cd ~/docker-server

docker compose up -d

docker compose ps

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-11-30 225348(1)" src="https://github.com/user-attachments/assets/2de4331b-7f14-4874-92be-0486cc1baea9" />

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

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-11-30 225210" src="https://github.com/user-attachments/assets/d6f8db08-060a-43e0-a5eb-203a421351e8" />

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

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 000219(1)" src="https://github.com/user-attachments/assets/ab1e1659-18fe-4103-9e2c-551e2b46d4e7" />

Kiểm tra cú pháp Nginx:

docker exec -it nginx nginx -t

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-03 152916(1)" src="https://github.com/user-attachments/assets/6eb453d4-bd23-494f-9a99-4b563912195e" />

2.6. Cấu hình Cloudflare Tunnel và tên miền phụ

Cloudflare Tunnel cho phép công khai dịch vụ nội bộ ra Internet thông qua kết nối do cloudflared thiết lập. Người dùng truy cập sub-domain công khai; Cloudflare chuyển yêu cầu qua Tunnel đến dịch vụ đích đã khai báo.

Đăng ký một tên miền xịn

Sử dụng CCCD để đang ký tên miền trên mắt bão

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9158d64a-f22d-4eb0-9bc8-42c2f387b648" />

* Đăng ký và cấu hình tên miền thật trên Cloudflare

Sau khi đã đăng ký và cấu hình tên miền thật trên Cloudflare

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b7e9e1e8-388c-436b-b518-0975a2506476" />

Tạo Cloudflare Tunnel

+ Mở mục Networking.

+ Chọn Tunnels.

+ Chọn Create Tunnel.

+ Đặt tên: bai_tap_web

Trạng thái Cloudflare Tunnel

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 000849" src="https://github.com/user-attachments/assets/c3b78a78-be1d-4fd3-9775-f4e1c0b8ba42" />

Tạo hai Public Hostname

Trong Tunnel vừa tạo:

+ Chọn mục Routes

+ Tạo tuyến thứ nhất:

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 001008" src="https://github.com/user-attachments/assets/ec9ccb21-d0ef-4bb8-9121-ece6b1c2501c" />

+ tạo tuyến thứ 2:

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 001019" src="https://github.com/user-attachments/assets/c8444332-78c0-434b-849b-0381f68bbc8a" />

sau khi tạo 2 tuyến

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 000935" src="https://github.com/user-attachments/assets/c6fc7aed-b5e2-40f9-b174-27b6267a0db6" />

note: ảnh chụp khi đã xong bài 2

Kiểm tra Node-RED và phpMyAdmin

+ Node-RED

http://localhost:1880

Chạy web:

Website thứ nhất qua domain thật

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-03 135832" src="https://github.com/user-attachments/assets/e59991c9-0476-4457-96dc-d9d71dd694e6" />

đường link: https://web1.ys.id.vn/

Website thứ hai qua domain thật

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-03 135842" src="https://github.com/user-attachments/assets/0c3a9fba-a37b-4d70-9d08-05691a800c01" />

đường link: https://web2.ys.id.vn/

### Kết quả đạt được bài 1

1. Qua quá trình thực hiện bài tập lớn, em đã hoàn thành các nội dung chính sau:

Thiết lập môi trường Ubuntu trên WSL, cài đặt Docker và Docker Compose.

Triển khai năm dịch vụ gồm Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel.

Cấu hình Nginx Virtual Host để vận hành hai website với hai tên miền riêng biệt.

Sử dụng Cloudflare Tunnel để công khai website lên Internet thông qua HTTPS.

Xây dựng RESTful API bằng Node-RED với các node HTTP In, Function và HTTP Response.

Cấu hình Nginx Reverse Proxy để kết nối website với API.

Tích hợp JavaScript Fetch API để gửi yêu cầu, nhận và hiển thị dữ liệu JSON.

2. Các lỗi kỹ thuật và phương pháp khắc phục

Trong quá trình thực hiện, em gặp một số lỗi như:

Cloudflared liên tục khởi động lại: Kiểm tra Tunnel Token, cấu hình kết nối và nhật ký container.

Nginx không phản hồi HTTP: Kiểm tra trạng thái container, ánh xạ cổng và cú pháp cấu hình bằng lệnh nginx -t.

Lỗi định tuyến Virtual Host: Kiểm tra server_name, đường dẫn website và cấu hình từng khối server.

Lỗi kết nối API: Kiểm tra endpoint, cấu hình proxy_pass và luồng xử lý trong Node-RED.

3. Bài học kinh nghiệm

Qua bài tập, em hiểu rõ hơn về cách xây dựng môi trường Linux, triển khai và quản lý dịch vụ bằng Docker Compose, cấu hình Nginx Virtual Host và Cloudflare Tunnel. Đồng thời, em nắm được quy trình xây dựng API bằng Node-RED và cách kết nối Frontend với Backend thông qua Fetch API. Em cũng rút ra kinh nghiệm về việc kiểm tra nhật ký, xử lý lỗi và sao lưu cấu hình trước khi chỉnh sửa.

### bài 2

* Kiểm tra lại hạ tầng bài tập 1

Kiểm tra các container:

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 001941" src="https://github.com/user-attachments/assets/a7f32dc8-ee43-4d3d-9bc7-e8d87b3889e3" />

* Tạo Backend API bằng Node-RED

Mở Node-RED

Cấu hình node HTTP In

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 002103" src="https://github.com/user-attachments/assets/51d23a7f-4266-4bf0-bead-c20bb79a4848" />

Cấu hình node Function

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 002122" src="https://github.com/user-attachments/assets/c3bfaacf-eb5a-46f0-ab94-3723bb992142" />

chi tiết funtion

// Danh sách sinh viên mẫu

let students = [

	{
      
		name: "lan",
       
		mssv: "K235480106081",
       
		book: "Lập trình Python",
       
		daysLate: 3
   
	},
   
	{
       
		name: "hải",
       
		mssv: "K235480106082",
       
		book: "Lập trình Web",
       
		daysLate: 8
  
	},
   
	{
      
		name: "Nguyễn An",
        
		mssv: "K235480106083",
        
		book: "Cơ sở dữ liệu",
       
		daysLate: 0
 
	},
  
	{
   
		name: "Trần Minh",
    
		mssv: "K235480106084",
     
		book: "Lập trình C++",
      
		daysLate: 5
  
	},
  
	{
  
		name: "Lê Hoa",
     
		mssv: "K235480106085",
      
		book: "Mạng máy tính",
      
		daysLate: 0
   
	}

];


// Lấy từ khóa tìm kiếm

let keyword = "";


if (msg.req && msg.req.query && msg.req.query.keyword) {

	keyword = msg.req.query.keyword
 
		.toLowerCase()
     
		.trim();

}



// Lọc dữ liệu

let result = students.filter(function (student) {

 
	if (keyword === "") {
     
		return true;
   
	}

  
	return (
   
		student.name.toLowerCase().includes(keyword) ||
     
		student.mssv.toLowerCase().includes(keyword)
  
	);

});


// Tính tiền phạt

result = result.map(function (student) {

    
	let money = student.daysLate * 5000;

    
	let status = "Đúng hạn";

    
	if (student.daysLate > 0) {
       
		status = "Quá hạn";
 
	}

  
	return {
      
		name: student.name,
       
		mssv: student.mssv,
      
		book: student.book,
      
		daysLate: student.daysLate,
      
		money: money,
      
		status: status
   
	};

});


// Sắp xếp người có tiền phạt cao nhất lên trước

result.sort(function (a, b) {

	return b.money - a.money;

});


// Tạo JSON trả về

msg.headers = {
 
	"Content-Type": "application/json"

};


msg.payload = {

	ok: 1,
 
	msg: "Lấy dữ liệu thành công",
  
	total: result.length,
   
	dssv: result

};


return msg;

* Deploy Flow

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 002052" src="https://github.com/user-attachments/assets/eb3664b6-d541-4ad3-85a6-f4f391220fd6" />

* Kiểm tra API bằng trình duyệt

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-03 160846" src="https://github.com/user-attachments/assets/1a4a863d-e1a6-4d37-8a03-6134fe722993" />

* Cấu hình Nginx Reverse Proxy cho API

cấu hình nginx.conf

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

server {

	listen 80;

	server_name thuvien.ys.id.vn;
 
	root /usr/share/nginx/html;

index index.html;
   
	# ==============================
  
	# WEBSITE
  
	# ==============================
  
	location / {
   
		try_files $uri $uri/ /index.html;
  
	}
   
	# ==============================
  
	# NODE-RED API
  
	# ==============================
  
	location /api/ {
  
		proxy_pass http://nodered:1880/api/;
   
		proxy_http_version 1.1;
   
		proxy_set_header Host $host;
   
		proxy_set_header X-Real-IP $remote_addr;
    
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

+ Đây là bước kết nối Frontend với Backend.

khối location xử lý đường dẫn /api/bai2 và chỉ thị proxy_pass

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 002527" src="https://github.com/user-attachments/assets/05f119a5-56c8-4ede-bf87-50bed8e8d1b4" />

* Thiết kế giao diện thư viện 

- Tạo file html

<!DOCTYPE html>
<html lang="vi">

<head>

    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Thư viện YS</title>

    <link rel="stylesheet"
          href="style.css">

</head>


<body>

    <!-- HEADER -->

    <header>

        <div class="container">

            <div class="logo">
                📚 Thư viện TNUT
            </div>

            <div class="subtitle">
                Hệ thống tra cứu sinh viên
            </div>

        </div>

    </header>
	 <!-- MAIN -->

    <main class="container">

        <section class="hero">

            <h1>
                Quản lý mượn sách
            </h1>

            <p>
                Tra cứu thông tin sinh viên và tiền phạt
            </p>

        </section>


        <!-- SEARCH -->

        <section class="search-box">

            <input
                type="text"
                id="keyword"
                placeholder="Nhập tên hoặc MSSV..."
            >

            <button onclick="searchStudent()">
                🔍 Tìm kiếm
            </button>

        </section>


        <!-- STATUS -->
		
        <div id="message">
            Đang tải dữ liệu...
        </div>


        <!-- DATA -->

        <section id="studentList"
                 class="student-list">
        </section>

    </main>


    <!-- FOOTER -->

    <footer>

        <p>
            © 2026 Thư viện TNUT
        </p>

    </footer>


    <script src="script.js"></script>

</body>

</html>

xây tuyến cho web thư viện

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 001439" src="https://github.com/user-attachments/assets/8d5840fb-c1ff-4b8a-b3c1-596613401471" />

Chạy web thư viện

+ Chúng ta sẽ sử dụng tên miền: thuvien.ys.id.vn

+ Link: https://thuvien.ys.id.vn/

Mục tiêu:

+ Khi người dùng truy cập website, Nginx phục vụ giao diện thư viện.
  
+ Khi JavaScript gọi /api/bai2, Nginx chuyển tiếp yêu cầu sang Node-RED.

+ Trình duyệt nhận JSON thông qua cùng một hostname HTTPS.

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 003655" src="https://github.com/user-attachments/assets/9d682a91-b53b-472a-9308-f1a52b69b8a5" />

Kiểm tra hoạt động bằng Chrome Developer Tools

Headers và Response JSON

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 004216" src="https://github.com/user-attachments/assets/41d03683-0bf2-46f4-8ea8-d8ee6a96f937" />

Frontend sau khi tải dữ liệu

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-12-01 004106" src="https://github.com/user-attachments/assets/dacb1108-0df7-4cae-a077-867297de8064" />

### TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM
1. Kết quả đạt được

Qua quá trình thực hiện, em đã:

- Xây dựng Backend API bằng Node-RED.

- Thiết kế thuật toán xử lý dữ liệu bằng JavaScript.

- Cấu hình Nginx Reverse Proxy để kết nối Frontend và Backend.

- Xây dựng giao diện website Flower Shop bằng HTML, CSS, JavaScript.

- Sử dụng Fetch API để trao đổi dữ liệu JSON.

- Tích hợp tên miền và HTTPS thông qua Cloudflare Tunnel.

2. Những khó khăn và cách khắc phục

- Cloudflare Tunnel lỗi: Kiểm tra token, cấu hình Tunnel và kết nối mạng Docker.

- Nginx không phản hồi HTTP: Kiểm tra trạng thái container, cấu hình bằng nginx -t và xem nhật ký bằng docker compose logs.

- Frontend không nhận dữ liệu: Kiểm tra đường dẫn API, Node-RED và yêu cầu Fetch API trên Developer Tools.

3. Bài học kinh nghiệm

Qua bài tập, em hiểu rõ hơn về kiến trúc Client – Server, cách xây dựng RESTful API, sử dụng Fetch API và cấu hình Nginx Reverse Proxy. Đồng thời, em nâng cao kỹ năng quản lý Docker, kiểm tra lỗi và tích hợp các dịch vụ.
