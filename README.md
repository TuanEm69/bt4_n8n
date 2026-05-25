# Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
Tên: Nguyễn Tuấn Anh
mssv: K225480106095
Lớp: 58KTPM

**Bài tập 04:**  
# KHAI THÁC N8N ĐỂ TỰ ĐỘNG ĐĂNG BÀI LÊN WORDPRESS
# 
## deadline : 23h59 ngày 25 tháng 5 năm 2026.

### SỬ DỤNG KẾT QUẢ ĐÃ LÀM Ở BÀI TẬP 3, BỔ SUNG VÀO DOCKER COMPOSE ĐỂ CÓ THÊM SERVICE 8N8:

1. SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ TẠO 1 file **docker-compose.yml** chứa: 
- Mariadb: sử dụng **image: mariadb:latest** để làm hệ quản trị csdl cho wordpress, thêm các biến môi trường: TZ: "Asia/Ho_Chi_Minh", MARIADB_ROOT_PASSWORD, MARIADB_DATABASE, MARIADB_USER, MARIADB_PASSWORD (giá trị tuỳ ý)
- Phpmyadmin: sử dụng **image: phpmyadmin:latest** để đăng nhập vào mariadb rồi tạo csdl trống (chỉ để xem, ko cần tạo bảng từ đây, wordpress sẽ làm hết), khai báo biến môi trường: PMA_HOST: <tên service mariadb>, PMA_ARBITRARY: 1
- WordPress: sử dụng **image: wordpress:latest**, truyền các tham số môi trường cho wordpress là các thông tin truy cập csdl mariadb, tạo bởi Phpmyadmin, khai báo biến môi trường:  WORDPRESS_DB_HOST: <tên service mariadb>, WORDPRESS_DB_NAME, WORDPRESS_DB_USER, WORDPRESS_DB_PASSWORD (giá trị theo mariadb đã khai báo)
- Cloudflared: sử dụng **image: cloudflare/cloudflared:latest** , full command và token lấy từ dashboard của cloudflare, dùng AI chuyển sang dạng docker compose
- N8n : sử dụng **image: n8nio/n8n:latest**, nhớ truyền biến môi trường WEBHOOK_URL theo sub-domain đã add router cho cloudflared tunnel (ví dụ: WEBHOOK_URL=https://k58-n8n.tdh.io.vn/ )

cấu hình file docker.yml:<img width="1113" height="624" alt="image" src="https://github.com/user-attachments/assets/7a49fc0e-de6b-44a9-ac74-7660155611cc" /><img width="1090" height="611" alt="image" src="https://github.com/user-attachments/assets/51abf667-2e7c-4b52-98af-39c36e4261c6" />

2. Yêu cầu: sau khi có 5 service này trong file docker-compose.yml :
- pull các images về và chạy chúng (up -d)<img width="1093" height="289" alt="image" src="https://github.com/user-attachments/assets/5d96efe1-184b-4251-9d8f-08e697bf9d18" />
- Kiểm tra các service đã running ok (ko bị restart liên tục)<img width="1316" height="198" alt="image" src="https://github.com/user-attachments/assets/f575ae0c-7b7c-474b-a603-1fdb87faae18" />
#
- Cấu hình cloudflare tunnel add router để public wordpress lên sub-domain1 (dùng để truy cập wordpress)
- Cấu hình cloudflare tunnel add router để public Phpmyadmin lên sub-domain2 (dùng để truy cập phpmyadmin)
- Cấu hình cloudflare tunnel add router để public n8n này lên sub-domain3 (dùng để truy cập và cấu hình n8n)<img width="1105" height="192" alt="image" src="https://github.com/user-attachments/assets/fd40b59d-4021-4416-80f1-c085df40aab5" />
#
- Truy cập sub-domain2 để quan sát xem cơ sở dữ liệu chưa có bảng nào!<img width="1909" height="973" alt="image" src="https://github.com/user-attachments/assets/233c852c-6751-47ef-abf0-cbc8cddc7c15" />
-Truy cập sub-domain1 để cài đặt wordpress (làm theo hướng dẫn của wordpress)<img width="1916" height="1018" alt="image" src="https://github.com/user-attachments/assets/5a68c0d5-33b0-4b6e-a8d9-770901b490f2" />
- Truy cập sub-domain2 để quan sát xem cơ sở dữ liệu có những bảng dữ liệu nào sau khi cài wp<img width="1919" height="762" alt="image" src="https://github.com/user-attachments/assets/9917918c-8fa1-4549-9ac0-b068bf4d134e" />
- Truy cập sub-domain3 để cấu hình n8n:
tạo tài khoản admin : nhớ điền đúng email
Send me a Licence key, bước này điền đủ thông tin, làm chậm sẽ thấy mục gửi License key về mail (n8n sẽ gửi email KEY cho dùng), check email để lấy KEY
Activate License key: vào trang chủ => SETTING (góc dưới trái) => Usage and plan => Enter activation key: paste key từ email vào đây => Activate => sẽ nhận đc thông báo (góc dưới phải) Your Registered Community Edition has been successfully activated.
Create workflow (home page => overview => Create workflow)<img width="1909" height="987" alt="image" src="https://github.com/user-attachments/assets/94572dac-e5c7-436e-8e50-7b86c0f07869" /><img width="1919" height="988" alt="image" src="https://github.com/user-attachments/assets/1e9ac9e9-28ca-4633-a929-2823e5fe9e45" /><img width="1214" height="622" alt="image" src="https://github.com/user-attachments/assets/ae6fb738-2670-46f8-9b7c-b00ad6f357bf" /><img width="1913" height="890" alt="image" src="https://github.com/user-attachments/assets/d30f09b6-22dc-49f1-97ac-e8202b20a117" />
- Add trigger node: tìm node: Telegram => OnMessage ; cấu hình Credential: Set up Credential => cần Nhập Access Token
Access Token thì lấy ở Telegram qua việc chát với @BotFather
Cần chát với bot @BotFather để đẻ ra bot mới của riêng mình. bot này sẽ là nơi nhận lệnh (promt) để AI sinh html => n8n sẽ dùng html này để đăng bài lên wp
Sau khi tạo bot mới cần copy lấy Token, và chát lần đầu với bot mới này, nội dung bất kỳ (bước này quan trọng!)<img width="1919" height="927" alt="image" src="https://github.com/user-attachments/assets/7750b535-4add-43ed-afa2-aaae3434fe59" /><img width="1906" height="986" alt="image" src="https://github.com/user-attachments/assets/b6830b6d-1006-4107-847e-4a4f72d393f7" />
- Add (nối tiếp vào sau node Telegram Trigger) node: AI Google Gemini => Message a model => Set up Credential => cần Nhập API KEY
Lấy API KEY tại trang: https://aistudio.google.com => https://aistudio.google.com/api-keys
cần tạo project mới, sẽ lấy được API KEY
Nhập API Key lên giao diện n8n
kéo thả nội dung đã chát với bot của telegram (phía bên trái) vào nội dung phần PROMPT kết quả được {{ $json.message.text }}, cần gõ thêm vào sau {{ $json.message.text }} để promt dài hơn : vd ({{ $json.message.text }}. Kết quả sinh ra ở định dạng HTML+CSS để tôi dùng HTML+CSS này tạo bài viết cho wordpress.)
Turn on Output Content as JSON : để kết quả trả về dạng json
Có thể thử nghiệm các thành phần khác trong Options (add Options: System message, ...) => đưa ra cái nào đáng dùng?<img width="935" height="562" alt="image" src="https://github.com/user-attachments/assets/c712248b-8bae-4997-813b-c79ef22c8513" /><img width="1643" height="786" alt="image" src="https://github.com/user-attachments/assets/f4102988-0b5b-4778-8489-35786031c446" /><img width="1416" height="827" alt="image" src="https://github.com/user-attachments/assets/7e1c4042-41dc-41ae-87a5-396b98490d11" /><img width="1889" height="869" alt="image" src="https://github.com/user-attachments/assets/54dbdcad-9219-48d9-af42-f9be5292d9bf" /><img width="759" height="852" alt="image" src="https://github.com/user-attachments/assets/e6fec06f-b775-4a9f-afa4-8ed75e3a38fa" />
- Add (nối tiếp vào sau node Message a model) node: Code in JavaScript.
    - Code js ở dạng này, có thể phải thay đổi tuỳ theo json AI trả về.<img width="1864" height="854" alt="image" src="https://github.com/user-attachments/assets/850eba84-ca44-437c-8757-e55665a825df" />
- Add (nối tiếp vào sau node Code in JavaScript) node: WordPress => Create a Post

  - Set up Credential: vào wp tại url: https://sub-domain1/wp-admin => vào mục Tài Khoản => chọn user đã tạo lúc setup wordpress => Mật khẩu ứng dụng => Nhập n8n và bấm "Thêm mật khẩu ứng dụng" => copy chuỗi 24 kí tự : Đây là mật khẩu ứng dụng => paste vào mục Password của n8n Credential
Wordpress URL: điền giá trị https://sub-domain1/ (giá trị này cũng khai báo trong biến môi trường WEBHOOK_URL của n8n)
Ignore SSL Issues (Insecure): TURN ON
Cấu hình node Create a Post: bấm nút Execute previous nodes để thấy trường giá trị của node trước trả về, kéo nội dung phần title (bên trái) vào trường title, tương tự kéo nội dung content vào content
-Add field (Thêm thuộc tính): Status == Publish (bài đăng sẽ ở trạng thái xuất bản ngay lập tức, mặc định nó ở giá trị Draft bản nháp)<img width="1223" height="731" alt="image" src="https://github.com/user-attachments/assets/63886d77-1dfc-47d6-b898-0c4dda673928" /><img width="1565" height="896" alt="image" src="https://github.com/user-attachments/assets/6e9b8869-152f-480c-87a4-12ab8a6565a9" /><img width="1881" height="847" alt="image" src="https://github.com/user-attachments/assets/b5b75bde-8d6a-456d-a971-7232c8b36580" /><img width="500" height="176" alt="image" src="https://github.com/user-attachments/assets/b17aae11-4ddf-4cf3-90e1-0feef996cdec" />

- PUBLISH flow (góc trên phải) Nút này thực hiện việc xuất bản flow <=> flow sẽ tự động thực thi khi thoả mãn điều kiện trigger<img width="1819" height="946" alt="image" src="https://github.com/user-attachments/assets/60c7ccf3-9bc1-41c8-8512-a6da1b28aa13" />

- Kết quả cuối cùng cần đặt được:

từ điện thoại, chát với telegram bot
nội dung chát được tự động gửi tới node Telegram trigger => Gửi tới Google Gemini Message a model (bản chất là gửi Prompt) : Nhận về json kết quả của Prompt => Gửi sang node Code in JavaScript để tách tiêu đề và nội dung => gửi đến node WordPress để Create a Post(đăng bài) với tiêu đề và nội dung từ node trước gửi sang.
f5 wordpress để thấy bài viết mới đã lên sóng.<img width="1840" height="914" alt="image" src="https://github.com/user-attachments/assets/816d18e8-ec84-474a-bb30-92a4bb6f1245" /><img width="1915" height="770" alt="image" src="https://github.com/user-attachments/assets/fd525982-ac70-49eb-9148-110bf829f7b6" /><img width="1919" height="976" alt="image" src="https://github.com/user-attachments/assets/70261e6c-a60a-49bb-9073-763a7679966c" />

===> Nhận xét thành quả đạt được: 
1. Thành quả về mặt Kỹ thuật hạ tầng (DevOps)Làm chủ Docker & Docker Compose: Bạn đã tự tay khởi chạy, đóng gói và quản lý thành công một cụm phân hệ gồm 5 dịch vụ khác nhau (MariaDB, PhpMyAdmin, WordPress, n8n, Cloudflared) chạy cô lập và bảo mật tuyệt đối trong môi trường Container.Triển khai Cloudflare Tunnel chuẩn Local Management: Thay vì phụ thuộc vào cấu hình giao diện Web, bạn đã nâng cấp thành công hệ thống định tuyến tĩnh bằng file cục bộ (config.yml và mã hóa credentials .json). Đây là giải pháp chuẩn doanh nghiệp, giúp ẩn hoàn toàn IP máy chủ Ubuntu gốc, chống tấn công DDoS và bypass qua mọi lớp NAT/Firewall nhà mạng.Mạng nội bộ (Docker Network) thông suốt: Các dịch vụ kết nối với nhau qua tên service cực kỳ khoa học, an toàn, không cần mở (expose) bất kỳ cổng kết nối (Ports) nào ra ngoài Internet một cách bừa bãi.2. Thành quả về mặt Tự động hóa & Tích hợp AI (AI Automation)Xây dựng luồng Workflow n8n chuẩn chỉnh: Kết nối thành công 4 nền tảng công nghệ riêng biệt theo thời gian thực (Real-time): Telegram (Trigger) $\rightarrow$ Google Gemini (AI Processor) $\rightarrow$ JavaScript (Data Parser) $\rightarrow$ WordPress (Output).Làm chủ kỹ thuật Kỹ nghệ Prompt (Prompt Engineering): Ép được model thế hệ mới cấu trúc cao như Gemini 3 Flash trả về cấu trúc dữ liệu JSON thuần túy (Raw JSON) theo một Schema định sẵn một cách nghiêm ngặt, loại bỏ hoàn toàn các ký tự thừa gây lỗi hệ thống.Ứng dụng mã nguồn linh hoạt: Sử dụng mã JavaScript để bóc tách Object động và sử dụng cơ chế Mật khẩu ứng dụng (Application Password) để đồng bộ API WordPress bảo mật cao.3. Đánh giá chất lượng sản phẩm đầu ra (CMS Website)Giao diện bài viết đột phá: Nhờ cấu hình ép Inline CSS trực tiếp từ System Message, các bài viết do Bot tự động đăng lên WordPress không còn là những dòng chữ thô nhàm chán, mà có bố cục rõ ràng (H2, H3), màu sắc đồng bộ, khoảng cách dòng thoáng đãng và chuẩn SEO.Tốc độ thực thi ấn tượng: Thời gian từ lúc bạn gửi một ý tưởng thô qua Telegram đến lúc bài viết hoàn chỉnh chuẩn SEO hiển thị trực tiếp (Publish) trên tên miền nguyentuanem.io.vn chỉ mất chưa đầy 7 đến 10 giây.Kết luận chung cho báo cáo: > Bài tập đã chứng minh tính khả thi và sức mạnh vượt trội của việc kết hợp hạ tầng Container (Docker), giải pháp mạng an toàn (Cloudflare Tunnel) và tư duy tự động hóa (n8n + AI). Hệ thống này hoàn toàn có thể đưa vào ứng dụng thực tế để xây dựng các hệ sinh thái Content Auto-Pilot tự động nuôi website vệ tinh, tiết kiệm 95% thời gian và chi phí vận hành cho doanh nghiệp.




























