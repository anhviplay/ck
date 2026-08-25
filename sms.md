# Ôn tập trắc nghiệm môn Web / Full-stack / Node.js

**Phạm vi:** Slide 00 đến slide 07  
**Cách dùng:** Làm từng phần trước, sau đó đối chiếu đáp án và đọc giải thích. Các câu về code chỉ sử dụng cú pháp, lệnh và ví dụ xuất hiện trong slide; không mở rộng sang kiến thức ngoài slide.

## Bản đồ nội dung

| Phần | Nội dung chính | Slide |
|---|---|---|
| A | Định hướng môn học, kiến trúc microservices, GenAI | 00 |
| B | Web technology, client-server, HTTP cơ bản | 01 |
| C | Full-stack và công việc back-end | 02 |
| D | Version Control, Git và GitHub | 03 |
| E | Node.js Fundamentals, callback, Event Loop, NPM | 04 |
| F | API, Web Service và RESTful API | 05 |
| G | HTTP Fundamentals, request/response, methods, status code | 06 |
| H | Node.js HTTP Module, Postman, file system, CRUD UserRole, Axios | 07 |

---

# Phần A. Slide 00: Định hướng và kiến trúc

### Câu 1
Prerequisite nào được liệt kê trong slide 00?

A. HTML / CSS / JS  
B. Chỉ Java  
C. Chỉ Docker  
D. Chỉ Linux kernel

### Câu 2
Đánh giá tên biến

A. Troubleshoot/debug và train/support  
B. Redis và Cassandra  
C. Oracle và SQLite  
D. Firebase và MariaDB

### Câu 3
Python trong phần prerequisite được định hướng cho mục đích nào?

A. Data preprocessing, analysis, machine learning model và AI deployment  
B. Chỉ thiết kế giao diện  
C. Chỉ quản lý phiên bản  
D. Chỉ gửi email

### Câu 4
Tên kiến trúc là trọng tâm của slide 00 là gì?

A. Microservices Architecture Design  
B. Monolithic UI Design  
C. Database Index Design  
D. Operating System Design

### Câu 5
Trong technical track, nghề nào sau đây được liệt kê?

A. Full Stack Engineer  
B. Network Cable Installer  
C. Hardware Assembler  
D. Graphic Printer

### Câu 6
Theo slide 00, GenAI được đặt trong bối cảnh nào?

A. Human (Orchestrators) and GenAI Collaboration  
B. GenAI thay thế hoàn toàn mọi vai trò con người  
C. GenAI chỉ dùng để kiểm thử phần cứng  
D. GenAI chỉ dùng để lưu trữ file

### Câu 7
Ví dụ sử dụng GenAI cho coder trong slide gồm hoạt động nào?

A. Write, complete, evaluate và fix code  
B. Chỉ nén file  
C. Chỉ thiết kế logo  
D. Chỉ cài hệ điều hành

### Câu 8
MVP trong kế hoạch môn học được trình bày cùng nhóm nội dung nào?

A. Theory class, practical class và các bài/đợt đánh giá  
B. Chỉ hoạt động ngoại khóa  
C. Chỉ tuyển dụng  
D. Chỉ cấu hình mạng

**Đáp án phần A:** 1A, 2A, 3A, 4A, 5A, 6A, 7A, 8A.

**Giải thích:** Slide 00 giới thiệu nền tảng cần có, lộ trình nghề nghiệp, vai trò của kiến trúc sư/phát triển phần mềm, cách phối hợp người và GenAI, cùng kế hoạch lý thuyết/thực hành. Không nên hiểu slide là nói GenAI tự động thay thế toàn bộ lập trình viên; slide nhấn mạnh sự cộng tác.

---

# Phần B. Slide 01: Web Technology và mô hình Client-Server

### Câu 9
HTTP là viết tắt của cụm nào?

A. Hypertext Transfer Protocol  
B. High Text Transmission Program  
C. Hyperlink Tool Transfer Process  
D. Host Transfer Type Protocol

### Câu 10
HTTP thuộc tầng nào theo nội dung slide?

A. Application layer  
B. Physical layer  
C. Presentation-only layer  
D. Hardware layer

### Câu 11
HTTP dựa trên nền giao tiếp nào?

A. TCP/IP  
B. USB/Bluetooth  
C. HDMI  
D. BIOS

### Câu 12
Port TCP mặc định được nêu cho HTTP là bao nhiêu?

A. 80  
B. 21  
C. 22  
D. 443

### Câu 13
Trong mô hình client-server, client và server làm gì?

A. Client gửi yêu cầu, server xử lý và trả phản hồi  
B. Server luôn gửi trước, client không gửi yêu cầu  
C. Hai bên luôn là cùng một tiến trình  
D. Client chỉ lưu database, server chỉ hiển thị UI

### Câu 14
Đặc điểm Stateless của HTTP nghĩa là gì?

A. Mỗi request được xem như request mới; các bên không tự ghi nhớ request trước nếu không dùng cơ chế bổ sung  
B. Server luôn lưu mọi trạng thái vĩnh viễn  
C. Client không thể gửi dữ liệu  
D. Mọi request phải dùng cùng một session

### Câu 15
Cơ chế nào có thể được dùng để duy trì thông tin giữa các request theo slide?

A. Cookies, tokens hoặc sessions  
B. Chỉ HTML comments  
C. Chỉ tên file  
D. Chỉ DNS

### Câu 16
Connectionless trong slide mô tả điều gì?

A. Kết nối giữa client và server đóng sau khi hoàn tất mỗi request  
B. Client không bao giờ được kết nối với server  
C. Kết nối luôn mở vĩnh viễn  
D. Chỉ dùng được trong mạng nội bộ

### Câu 17
Media Independent nghĩa là gì?

A. HTTP có thể truyền nhiều loại dữ liệu nếu client và server chỉ rõ format bằng MIME types  
B. HTTP chỉ truyền được HTML  
C. HTTP không có header  
D. HTTP không truyền được ảnh

### Câu 18
Tác dụng của caching support là gì?

A. Lưu bản sao response để tái sử dụng và cải thiện hiệu năng  
B. Xóa mọi response ngay lập tức  
C. Thay thế database  
D. Chuyển HTTP thành FTP

### Câu 19
Web application thường được chia thành hai nhóm lớn nào?

A. User interface và structural web components  
B. CPU và RAM  
C. Browser history và bookmark  
D. GET và POST

### Câu 20
Structural web components bao gồm những phía nào?

A. Client-side và server-side components  
B. Chỉ mobile-side  
C. Chỉ database-side  
D. Chỉ user-side

**Đáp án phần B:** 9A, 10A, 11A, 12A, 13A, 14A, 15A, 16A, 17A, 18A, 19A, 20A.

**Giải thích:** Slide 01 mô tả HTTP là giao thức tầng ứng dụng trên TCP/IP, dùng trao đổi dữ liệu giữa client và server. HTTP có các tính chất stateless, connectionless, media independent và hỗ trợ caching; cookies, tokens, sessions là các cơ chế bổ sung để duy trì thông tin.

---

# Phần C. Slide 02: Full-stack và Back-end

### Câu 21
Full-stack Development hướng đến phạm vi nào?

A. Phát triển nhiều phần của một ứng dụng, thay vì chỉ một lớp đơn lẻ  
B. Chỉ thiết kế bảng mạch  
C. Chỉ viết tài liệu  
D. Chỉ quản trị email

### Câu 22
Kỹ năng nào được slide nêu là cần thiết cho back-end developer?

A. Technical expertise, analytical thinking và collaboration  
B. Chỉ tốc độ gõ bàn phím  
C. Chỉ vẽ minh họa  
D. Chỉ thuyết trình

### Câu 23
Hoạt động nào sau đây thuộc công việc hằng ngày của back-end developer?

A. Build and maintain websites  
B. Chỉ chụp ảnh sản phẩm  
C. Chỉ lắp ráp máy tính  
D. Chỉ viết quảng cáo

### Câu 24
“Write high-quality code” có nghĩa gần nhất là gì?

A. Viết code có chất lượng cao  
B. Viết càng nhiều code càng tốt  
C. Xóa toàn bộ test  
D. Không cần quan tâm tính đúng đắn

### Câu 25
QA testing trong danh sách nhiệm vụ back-end dùng để làm gì?

A. Kiểm tra chất lượng phần mềm  
B. Tạo tài khoản mạng xã hội  
C. Tăng dung lượng ổ đĩa  
D. Đổi tên miền

### Câu 26
“Assess efficiency and speed” đề cập đến việc nào?

A. Đánh giá hiệu quả và tốc độ của hệ thống  
B. Đánh giá màu giao diện  
C. Đánh giá tên biến בלבד  
D. Đánh giá giá bán máy tính

### Câu 27
Cặp hoạt động nào cũng nằm trong nhiệm vụ back-end được slide liệt kê?

A. Troubleshoot/debug và train/support  
B. Chụp ảnh/in ấn  
C. Bán hàng/đóng gói  
D. Thiết kế thời trang/trang điểm

**Đáp án phần C:** 21A, 22A, 23A, 24A, 25A, 26A, 27A.

**Giải thích:** Slide 02 tập trung vào vai trò back-end: xây dựng/bảo trì website, viết code chất lượng, QA, đánh giá hiệu năng, troubleshoot/debug, đào tạo và hỗ trợ.

---

# Phần D. Slide 03: Version Control, Git và GitHub

### Câu 28
Mục tiêu chính của Version Control System (VCS) là gì?

A. Theo dõi, quản lý và phân phối các revision của code  
B. Chỉ biên dịch JavaScript  
C. Chỉ chạy database  
D. Chỉ tạo giao diện

### Câu 29
Lý do “Backup” khi dùng version control là gì?

A. Có thể undo hoặc tham chiếu lại nội dung cũ  
B. Làm website tải ảnh nhanh hơn  
C. Tự động đổi HTTP port  
D. Thay thế việc viết code

### Câu 30
Lợi ích “Branch” được slide mô tả thế nào?

A. Duy trì release cũ trong khi làm việc trên release mới  
B. Xóa tất cả release cũ  
C. Chỉ sao lưu ảnh  
D. Đóng kết nối server

### Câu 31
Lợi ích “Collaborate” của version control là gì?

A. Làm việc song song với đồng đội  
B. Chỉ làm việc khi mất mạng  
C. Cấm nhiều người chỉnh sửa  
D. Chỉ dùng một file duy nhất

### Câu 32
Đâu là một VCS được nêu trong slide?

A. Git  
B. Postman  
C. Axios  
D. MIME

### Câu 33
Đâu là một dịch vụ hosting repository?

A. GitHub  
B. Event Loop  
C. HTTP Body  
D. NPM package

### Câu 34
Quan hệ nào đúng trong quy trình Git được slide minh họa?

A. Working Directory -> Local Repository -> Remote Repository  
B. Remote Repository -> CPU -> Browser History  
C. Local Repository -> MIME -> Server Port  
D. Working Directory -> HTTP status -> Database

### Câu 35
Repository được tổ chức bởi các commit như thế nào?

A. Các commit từ cũ đến mới, có hash làm commit ID  
B. Chỉ có một commit duy nhất  
C. Commit không có định danh  
D. Commit chỉ lưu tên người dùng

### Câu 36
Mỗi commit được mô tả là gì?

A. Snapshot của toàn bộ file tại thời điểm đó  
B. Chỉ một dòng log  
C. Chỉ một branch rỗng  
D. Một HTTP request

### Câu 37
Branch được minh họa bằng thông tin nào?

A. Branch trỏ đến commit cuối cùng  
B. Branch chỉ trỏ đến working directory  
C. Branch là một HTTP header  
D. Branch là một package npm

### Câu 38
HEAD đại diện cho điều gì?

A. Current version trong working directory  
B. Remote server duy nhất  
C. Tên của commit đầu tiên  
D. Tên của file JSON

### Câu 39
Lệnh nào khởi tạo repository Git?

A. `git init`  
B. `git start-server`  
C. `git make-http`  
D. `git npm-init`

### Câu 40
Lệnh `git add files` làm gì?

A. Đưa nội dung file vào staging area  
B. Gửi file lên remote ngay lập tức  
C. Xóa file khỏi máy  
D. Hiển thị HTTP response

### Câu 41
Lệnh `git commit` làm gì?

A. Ghi lại một snapshot của staging area  
B. Chỉ tải repository về  
C. Chỉ xem khác biệt chưa stage  
D. Đổi tên branch remote

### Câu 42
Lệnh `git status` cho biết gì?

A. Trạng thái file trong working directory và staging area  
B. Danh sách HTTP status code  
C. Tốc độ CPU  
D. Nội dung database

### Câu 43
Lệnh `git diff` được slide mô tả là gì?

A. Hiển thị khác biệt của nội dung đã stage và nội dung đã sửa nhưng chưa stage  
B. Tạo repository mới  
C. Đẩy branch lên GitHub  
D. Xóa commit

### Câu 44
Lệnh `git clone url [dir]` dùng để làm gì?

A. Sao chép một Git repository để có thể thêm nội dung vào đó  
B. Xem log cục bộ  
C. Tạo HTTP server  
D. Cài Node.js

### Câu 45
Lệnh `git pull` thực hiện điều gì?

A. Fetch từ remote repository và cố gắng merge vào branch hiện tại  
B. Chỉ xóa remote  
C. Chỉ tạo branch mới  
D. Chỉ hiển thị staging area

### Câu 46
Lệnh `git push` dùng để làm gì?

A. Đẩy branch mới và dữ liệu lên remote repository  
B. Tải dữ liệu từ remote về mà không thay đổi local  
C. Đưa file vào staging area  
D. Xem trợ giúp

### Câu 47
Thứ tự nào phù hợp để đưa một thay đổi thông thường vào commit?

A. Sửa file -> `git add` -> `git commit`  
B. `git commit` -> sửa file -> `git add`  
C. `git push` -> `git init` -> sửa file  
D. `git diff` -> xóa repository -> `git add`

### Câu 48
Thao tác nào thuộc remote repository operations?

A. `clone`, `push`, `pull`, `fetch`, `remote`  
B. Chỉ `add` và `commit`  
C. Chỉ `log` và `branch`  
D. Chỉ `status` và `diff`

**Đáp án phần D:** 28A, 29A, 30A, 31A, 32A, 33A, 34A, 35A, 36A, 37A, 38A, 39A, 40A, 41A, 42A, 43A, 44A, 45A, 46A, 47A, 48A.

**Giải thích:** Luồng cốt lõi trong slide là working directory, local repository và remote repository. `add` đưa thay đổi vào staging area, `commit` ghi snapshot của staging area, còn `push` đưa dữ liệu lên remote. `pull` gồm fetch rồi cố gắng merge vào branch hiện tại.

### Câu 49: Đọc lệnh Git
Cho trạng thái: file đã được sửa trong working directory nhưng chưa đưa vào staging area. Lệnh nào giúp xem phần khác biệt đó?

A. `git diff`  
B. `git push`  
C. `git clone`  
D. `git remote`

### Câu 50: Đọc lệnh Git
Cho trạng thái: đã `git add app.js` và muốn lưu snapshot thay đổi trong local repository. Lệnh tiếp theo phù hợp nhất là gì?

A. `git commit`  
B. `git fetch`  
C. `git status --remote`  
D. `git clone`

**Đáp án:** 49A, 50A. **Giải thích:** `git diff` dùng để xem diff của phần modified but unstaged; `git commit` ghi snapshot của staging area vào local repository.

---

# Phần E. Slide 04: Node.js Fundamentals

### Câu 51
JavaScript được slide mô tả cơ bản là ngôn ngữ thế nào?

A. Single-threaded, thực thi tuần tự trên một call stack  
B. Luôn multi-threaded với nhiều call stack  
C. Không có call stack  
D. Chỉ chạy được trên database

### Câu 52
Event Loop trong Node.js đóng vai trò gì?

A. Điều phối asynchronous operations, system I/O và thứ tự thực thi callback  
B. Lưu commit của Git  
C. Định nghĩa MIME type  
D. Tạo database schema

### Câu 53
Node.js đạt non-blocking I/O dù JavaScript single-threaded bằng cách nào theo slide?

A. Offload công việc cho system kernel khi có thể  
B. Tạo một browser mới cho mỗi request  
C. Bỏ qua mọi I/O  
D. Chuyển mọi code thành SQL

### Câu 54
Event Loop giúp xử lý điều gì?

A. Concurrent operations và mô phỏng hành vi multi-threaded thông qua môi trường chạy  
B. Chỉ các phép cộng số  
C. Chỉ việc đổi tên file  
D. Chỉ việc quản lý Git branch

### Câu 55
Nếu Task 1 là heavy task hoặc I/O, điểm cần cân nhắc trong slide là gì?

A. Cách xử lý task có thể ảnh hưởng đến việc blocking và thứ tự callback  
B. Luôn chắc chắn chạy đồng thời trên nhiều call stack JavaScript  
C. Không liên quan đến Event Loop  
D. Chỉ liên quan đến CSS

### Câu 56
Callback function là gì trong ngữ cảnh slide?

A. Hàm được gọi trong cơ chế xử lý bất đồng bộ theo thứ tự mà Event Loop điều phối  
B. Một commit Git  
C. Một HTTP status code  
D. Một MIME type

### Câu 57
NPM có hai chức năng chính nào được slide nêu?

A. Kho online cho package/module Node.js và công cụ command-line quản lý dependency  
B. Chỉ là trình duyệt web  
C. Chỉ là database  
D. Chỉ là HTTP server

### Câu 58
Một package theo slide có thể bao gồm thành phần nào?

A. JS files và `package.json` manifest  
B. Chỉ ảnh PNG  
C. Chỉ commit hash  
D. Chỉ HTTP body

### Câu 59
`package.json` dùng để làm gì?

A. Chỉ định các properties của package/project  
B. Chứa duy nhất response HTTP  
C. Lưu branch Git  
D. Thay thế call stack

### Câu 60: Đọc lệnh
Lệnh nào khởi tạo `package.json` trong thư mục project theo hướng dẫn slide?

A. `npm init`  
B. `npm clone`  
C. `node package`  
D. `git npm`

### Câu 61: Đọc lệnh
Lệnh `npm --version` có mục đích gì theo slide?

A. Kiểm tra phiên bản NPM  
B. Tạo file JSON  
C. Chạy Event Loop  
D. Gửi HTTP POST

### Câu 62: Đọc khái niệm code
Một đoạn code đăng ký callback cho thao tác I/O sẽ được cơ chế nào điều phối việc thực thi callback?

A. Event Loop  
B. Git HEAD  
C. MIME type  
D. HTTP cache

**Đáp án phần E:** 51A, 52A, 53A, 54A, 55A, 56A, 57A, 58A, 59A, 60A, 61A, 62A.

**Giải thích:** Node.js chạy JavaScript trên một call stack, nhưng Event Loop điều phối các thao tác bất đồng bộ và callback; các công việc I/O có thể được offload cho system kernel. `npm init` tạo/khởi tạo `package.json` thông qua các câu hỏi trong terminal.

---

# Phần F. Slide 05: API và Web Service

### Câu 63
API/Web Service có vai trò tổng quát nào?

A. Cung cấp cách để các thành phần/ứng dụng giao tiếp qua một interface  
B. Chỉ lưu ảnh giao diện  
C. Chỉ thay thế Git  
D. Chỉ chạy local không trao đổi dữ liệu

### Câu 64
REST API theo slide thường sử dụng điều gì?

A. Các HTTP methods chuẩn để thao tác tài nguyên  
B. Chỉ một method duy nhất  
C. Chỉ file CSS  
D. Chỉ TCP port 22

### Câu 65
Phát biểu nào đúng về REST API theo slide?

A. Có thể theo nhiều nguyên tắc REST nhưng không nhất thiết thực hiện đầy đủ mọi constraint  
B. Luôn thực hiện đầy đủ sáu constraint REST  
C. Không dùng HTTP  
D. Không thể dùng cho mobile application

### Câu 66
Use case được nêu cho REST API là gì?

A. Basic Web Applications và Mobile Applications  
B. Chỉ hệ điều hành  
C. Chỉ trình biên dịch  
D. Chỉ mạng vật lý

### Câu 67
Ví dụ nào được liệt kê là REST API?

A. Amazon Product Advertising REST API  
B. Git HEAD API  
C. NPM Call Stack API  
D. TCP 80 API

### Câu 68
RESTful API khác REST API ở điểm cốt lõi nào theo slide?

A. RESTful API có đầy đủ các đặc trưng/constraint của REST architecture  
B. RESTful API không có resource  
C. RESTful API không có HTTP methods  
D. RESTful API chỉ dùng cho Git

### Câu 69
Có bao nhiêu REST architectural constraints được slide liệt kê?

A. Sáu  
B. Hai  
C. Bốn  
D. Mười

### Câu 70
Đâu là một constraint được nêu của RESTful API?

A. Stateless  
B. Single commit  
C. Local-only  
D. Browser history

### Câu 71
Cặp method và mục đích nào đúng theo RESTful API?

A. GET - retrieval, POST - creation  
B. GET - deletion, DELETE - retrieval  
C. PUT - chỉ đọc, POST - chỉ cache  
D. HEAD - tạo user, OPTIONS - xóa user

### Câu 72
Resource trong RESTful API được nhận diện bằng gì?

A. URI duy nhất  
B. Commit hash duy nhất  
C. Tên process duy nhất  
D. MIME type duy nhất

### Câu 73
Separation of Concerns trong RESTful API có ý nghĩa gì?

A. Tách biệt client và server để chúng có thể phát triển độc lập  
B. Gộp client và server thành một file  
C. Xóa toàn bộ server  
D. Chỉ tách các HTTP headers

**Đáp án phần F:** 63A, 64A, 65A, 66A, 67A, 68A, 69A, 70A, 71A, 72A, 73A.

**Giải thích:** Slide phân biệt REST API nói chung với RESTful API có đầy đủ các constraint REST: Stateless, Client-Server, Uniform Interface, Cacheable, Layered System và Code on Demand. RESTful API dùng URI để nhận diện resource và tách client/server.

---

# Phần G. Slide 06: HTTP Fundamentals và đọc request/response

### Câu 74
HTTP message có hai loại nào?

A. Request do client gửi và response do server gửi  
B. Commit và branch  
C. Package và module  
D. Header và MIME

### Câu 75
URI/URL trong HTTP dùng để làm gì?

A. Chỉ ra resource mà method muốn thao tác  
B. Chỉ định phiên bản Node.js  
C. Lưu staging area  
D. Định nghĩa call stack

### Câu 76
HTTP/1.1 trong slide được mô tả thế nào?

A. Mỗi TCP/IP connection bị giới hạn một request mở tại một thời điểm  
B. Luôn cho nhiều query đồng thời trên cùng kết nối theo slide  
C. Là phiên bản đầu tiên và đã obsolete hoàn toàn  
D. Không dùng TCP/IP

### Câu 77
Ưu điểm được slide nêu của HTTP/2.0 là gì?

A. Client có thể gửi nhiều query cùng lúc, giúp tăng tốc tải trang  
B. Chỉ gửi được một query  
C. Không hỗ trợ browser hiện đại  
D. Không có response

### Câu 78
Ba vị trí/thành phần chính của HTTP request structure là gì?

A. Request line, request headers và request message body  
B. Commit, branch và HEAD  
C. Client, kernel và NPM  
D. URI, Git và JSON

### Câu 79
HTTP response có thành phần nào mô tả thành công/thất bại của request?

A. Status line/status code  
B. Working directory  
C. Package manifest  
D. Callback name

### Câu 80
Response body có bắt buộc luôn phải có không?

A. Không, body là optional  
B. Có, mọi response phải có HTML  
C. Có, mọi response phải có ảnh  
D. Không thể có body

### Câu 81
Trong ví dụ của slide, status code 200 biểu thị gì?

A. Request thành công  
B. Unauthorized  
C. Resource bị xóa  
D. HTTP obsolete

### Câu 82
Trong ví dụ của slide, status code 401 biểu thị gì?

A. Request thất bại/không được cấp quyền theo ngữ cảnh ví dụ  
B. Request thành công  
C. Tạo resource mới  
D. Response cache

### Câu 83
GET dùng để làm gì?

A. Request dữ liệu từ resource được chỉ định  
B. Xóa resource  
C. Gửi dữ liệu trong body để tạo resource  
D. Lấy riêng headers

### Câu 84
Dữ liệu của GET được slide mô tả nằm ở đâu?

A. Trong URL dưới dạng parameters  
B. Chỉ trong staging area  
C. Chỉ trong response body  
D. Trong `package.json`

### Câu 85
POST khác GET ở điểm nào?

A. POST đưa dữ liệu vào request body thay vì nối vào URL  
B. POST chỉ lấy headers  
C. POST luôn không có side effect  
D. POST chỉ dùng để xem cache

### Câu 86
POST thường được dùng cho tình huống nào?

A. Gửi dữ liệu lên server, ví dụ cập nhật file hoặc form data  
B. Chỉ xem phiên bản NPM  
C. Chỉ xem Git log  
D. Chỉ kiểm tra header resource

### Câu 87
Nhận định nào đúng theo slide về GET và POST?

A. GET có thể được cache, xuất hiện trong browser history và bookmark; POST thì không theo mô tả slide  
B. POST luôn xuất hiện trong browser history còn GET thì không  
C. Hai method hoàn toàn giống nhau  
D. GET luôn xóa dữ liệu

### Câu 88
PUT thường được dùng như thế nào trong RESTful web services?

A. Tạo mới hoặc cập nhật resource, thường gửi toàn bộ representation đã cập nhật  
B. Chỉ lấy headers  
C. Chỉ xóa resource  
D. Chỉ kiểm tra method hỗ trợ

### Câu 89
Ý nghĩa của ví dụ sau là gì?

```http
PUT /api/users/123
Content-Type: application/json
{
  "name": "Updated Name",
  "email": "updated@example.com"
}
```

A. Cập nhật toàn bộ representation của user có id 123 bằng dữ liệu JSON gửi trong body  
B. Xóa user 123  
C. Chỉ lấy headers của user 123  
D. Tạo Git branch tên `123`

### Câu 90
Ý nghĩa của đoạn sau là gì?

```http
DELETE /api/users/123
```

A. Yêu cầu server xóa resource user có id 123  
B. Lấy thông tin user 123  
C. Cập nhật email user 123  
D. Kiểm tra các method được hỗ trợ

### Câu 91
DELETE được gọi là idempotent vì sao?

A. Gửi lặp lại có cùng hiệu ứng như gửi một lần  
B. Gửi lặp lại luôn tạo thêm resource  
C. Nó không bao giờ có side effect  
D. Nó chỉ lấy dữ liệu

### Câu 92
HEAD làm gì?

A. Tương tự GET nhưng chỉ lấy headers, không lấy dữ liệu thực tế  
B. Tạo resource mới  
C. Xóa resource  
D. Sửa một field

### Câu 93
Đoạn nào là ví dụ gọi HEAD?

A. `HEAD /api/users/123`  
B. `POST /api/users/123`  
C. `DELETE /api/users/123`  
D. `PUT /api/users/123`

### Câu 94
OPTIONS dùng để làm gì?

A. Xác định các communication options, HTTP methods và headers mà resource hỗ trợ  
B. Cập nhật toàn bộ resource  
C. Xóa một resource  
D. Lấy dữ liệu trong body

### Câu 95
PATCH khác PUT thế nào theo slide?

A. PATCH áp dụng thay đổi một phần; phù hợp hơn PUT khi chỉ cập nhật một số field  
B. PATCH luôn gửi toàn bộ representation còn PUT chỉ gửi một field  
C. PATCH chỉ lấy headers  
D. PATCH chỉ dùng cho Git

### Câu 96
Ý nghĩa của đoạn sau là gì?

```http
PATCH /api/users/123
Content-Type: application/json
{
  "email": "newemail@example.com"
}
```

A. Chỉ cập nhật email của user 123  
B. Xóa toàn bộ user 123  
C. Lấy mọi headers của user 123  
D. Tạo package Node.js

**Đáp án phần G:** 74A, 75A, 76A, 77A, 78A, 79A, 80A, 81A, 82A, 83A, 84A, 85A, 86A, 87A, 88A, 89A, 90A, 91A, 92A, 93A, 94A, 95A, 96A.

**Giải thích:** Request gồm request line, headers và body; response có status line, headers và body tùy chọn. GET thiên về đọc dữ liệu; POST gửi dữ liệu trong body; PUT dùng cho representation đầy đủ và có thể tạo/cập nhật; PATCH sửa một phần; DELETE xóa và là idempotent theo slide; HEAD chỉ lấy headers; OPTIONS hỏi các khả năng được hỗ trợ.

---

# Phần H. Slide 07: Node.js HTTP Module và bài UserRole

### Câu 97
Một mục tiêu của slide 07 là gì?

A. Tìm hiểu Node.js HTTP Modules  
B. Học thiết kế mạch điện  
C. Học chỉnh sửa ảnh  
D. Học Git nâng cao בלבד

### Câu 98
Công cụ nào được liệt kê trong objectives của slide 07 để làm việc với request/API?

A. Postman  
B. Photoshop  
C. Excel  
D. BIOS

### Câu 99
Ngoài HTTP module và Postman, slide 07 còn đề cập nội dung nào?

A. File System Interaction và Axios  
B. Chỉ CSS animation  
C. Chỉ Git merge conflict  
D. Chỉ machine learning

### Câu 100
Entity của bài UserRole Management có các thuộc tính nào?

A. `username: string` và `role: string`  
B. `id: number` và `price: float`  
C. `email: image` và `password: CSS`  
D. `method: HTTP` và `port: Git`

### Câu 101
Dữ liệu UserAccount được lưu ở đâu?

A. File dạng JSON tên `data.db`  
B. Remote Git repository tên `data.db`  
C. Browser history  
D. HTTP header

### Câu 102
Bài tập UserRole Management yêu cầu hệ thống thực hiện nhóm thao tác nào?

A. CRUD operations  
B. Chỉ READ  
C. Chỉ DELETE  
D. Chỉ PUSH

### Câu 103
Kiến trúc được yêu cầu để thiết kế hệ thống là gì?

A. Service-Oriented Architecture (SOA)  
B. Chỉ client-side rendering  
C. Chỉ single-file script  
D. Chỉ version control architecture

### Câu 104: Đọc yêu cầu bài toán
Nếu cần thêm một UserRole mới vào dữ liệu JSON, thao tác HTTP nào phù hợp nhất theo mapping trong slide?

A. POST  
B. GET  
C. HEAD  
D. OPTIONS

### Câu 105: Đọc yêu cầu bài toán
Nếu cần lấy danh sách UserRole mà không thay đổi dữ liệu, thao tác nào phù hợp nhất?

A. GET  
B. DELETE  
C. PUT  
D. POST

### Câu 106: Đọc yêu cầu bài toán
Nếu cần xóa UserRole có định danh cụ thể, thao tác nào phù hợp nhất?

A. DELETE  
B. GET  
C. HEAD  
D. OPTIONS

### Câu 107: Đọc kiến trúc
Trong bài UserRole, việc tách phần xử lý service khỏi phần giao tiếp HTTP phù hợp với ý tưởng nào?

A. Service-oriented architecture và separation of concerns  
B. Browser history  
C. HTTP caching duy nhất  
D. Git staging area

**Đáp án phần H:** 97A, 98A, 99A, 100A, 101A, 102A, 103A, 104A, 105A, 106A, 107A.

**Giải thích:** Slide 07 đưa ra bài toán cụ thể: UserRole gồm username và role đều là string, dữ liệu UserAccount nằm trong `data.db` dạng JSON, hệ thống phải hỗ trợ CRUD và thiết kế theo SOA. Postman là công cụ trong objectives; Axios và tương tác file system cũng nằm trong phạm vi slide.

---

# Phần I. Câu tổng hợp và phân biệt dễ nhầm

### Câu 108
Phát biểu nào phân biệt đúng `git pull` và `git push`?

A. `pull` lấy từ remote và cố gắng merge; `push` đẩy dữ liệu lên remote  
B. Cả hai đều chỉ đưa file vào staging area  
C. `pull` khởi tạo package; `push` chạy Event Loop  
D. `pull` xóa remote; `push` xóa local

### Câu 109
Phát biểu nào phân biệt đúng `git add` và `git commit`?

A. `add` đưa nội dung vào staging area; `commit` ghi snapshot của staging area  
B. `add` đẩy lên GitHub; `commit` tải từ GitHub  
C. `add` chạy HTTP request; `commit` tạo response  
D. Hai lệnh có cùng mục đích

### Câu 110
Phát biểu nào phân biệt đúng HTTP stateless và HTTP caching?

A. Stateless nói về việc request không tự duy trì trạng thái; caching nói về việc lưu và tái sử dụng response  
B. Hai khái niệm đều là Git branch  
C. Stateless là lưu response; caching là xóa session  
D. Hai khái niệm chỉ liên quan đến Node package

### Câu 111
Đoạn nào mô tả đúng luồng xử lý bất đồng bộ trong Node.js theo slide?

A. JavaScript chạy trên call stack; I/O có thể được offload; Event Loop điều phối callback  
B. Mỗi callback bắt buộc tạo một repository mới  
C. Event Loop biến mọi code thành HTTP method  
D. JavaScript không thực thi tuần tự

### Câu 112
Một API cập nhật duy nhất trường `email` của user. Method nào sát với mô tả slide nhất?

A. PATCH  
B. PUT  
C. HEAD  
D. OPTIONS

### Câu 113
Một API cần kiểm tra headers trước khi tải toàn bộ resource. Method nào phù hợp nhất?

A. HEAD  
B. POST  
C. DELETE  
D. PATCH

### Câu 114
Một client muốn biết resource hỗ trợ method và header nào. Method nào phù hợp?

A. OPTIONS  
B. GET  
C. PUT  
D. DELETE

### Câu 115
Một request có dạng:

```http
GET /users?role=admin
```

Theo slide, phần `role=admin` là gì?

A. Parameter được truyền trong URL của GET  
B. Request body của POST  
C. HTTP status line  
D. Git commit hash

### Câu 116
Một request có dạng:

```http
POST /users
Content-Type: application/json
{
  "username": "anna",
  "role": "admin"
}
```

Đoạn JSON nằm ở đâu?

A. Request message body  
B. Request line  
C. Git staging area  
D. Response status line

### Câu 117
Nếu response có `Content-Type` và thông tin server, các trường này thuộc phần nào?

A. Response headers  
B. Response body bắt buộc  
C. Request line  
D. Commit snapshot

### Câu 118
Trong bài UserRole, định dạng `data.db` được nêu là gì?

A. JSON-formatted file  
B. Binary image  
C. Git object database  
D. HTML page

### Câu 119
Phát biểu nào đúng nhất về RESTful API theo slide?

A. Dùng HTTP methods thích hợp, URI nhận diện resource, tách client/server và tuân theo các constraint REST  
B. Không dùng URI  
C. Chỉ dùng POST cho mọi hành động  
D. Không thể cache

### Câu 120
Chuỗi thao tác nào phù hợp để tạo một project Node.js mới theo phần Environment Setup?

A. Cài Node.js -> vào thư mục project -> chạy `npm init` -> trả lời các prompt  
B. Chạy `git push` -> mở `data.db` -> chạy `npm diff`  
C. Chạy `npm commit` -> tạo HTTP status  
D. Chạy `npm clone` -> không cần package.json

**Đáp án phần I:** 108A, 109A, 110A, 111A, 112A, 113A, 114A, 115A, 116A, 117A, 118A, 119A, 120A.

**Giải thích:** Phần này kiểm tra các cặp dễ lẫn: `pull/push`, `add/commit`, stateless/caching, GET/POST, PUT/PATCH, HEAD/OPTIONS và request line/header/body. Khi làm bài code, trước hết xác định resource, mục tiêu thao tác và vị trí dữ liệu trong request.

---

# Bảng đáp án nhanh

| Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án |
|---:|:---:|---:|:---:|---:|:---:|---:|:---:|
| 1-8 | A | 9-16 | A | 17-24 | A | 25-32 | A |
| 33-40 | A | 41-48 | A | 49-56 | A | 57-64 | A |
| 65-72 | A | 73-80 | A | 81-88 | A | 89-96 | A |
| 97-104 | A | 105-112 | A | 113-120 | A |

> Lưu ý: Các lựa chọn được sắp xếp để dễ kiểm tra nội dung slide; khi tự luyện nên che phần đáp án và xáo trộn thứ tự lựa chọn để tránh ghi nhớ vị trí đáp án thay vì hiểu kiến thức.

# Checklist ôn trước khi thi

- [ ] Nói được HTTP là gì, port mặc định và mô hình client-server.
- [ ] Phân biệt stateless, connectionless, media independent và caching.
- [ ] Nhớ request line, headers, body và các thành phần tương ứng của response.
- [ ] Phân biệt GET, POST, PUT, DELETE, HEAD, OPTIONS và PATCH.
- [ ] Giải thích được status code 200 và 401 theo ví dụ trong slide.
- [ ] Nắm working directory, local repository, remote repository và HEAD.
- [ ] Biết vai trò của `git add`, `git commit`, `git status`, `git diff`, `git clone`, `git pull`, `git push`.
- [ ] Giải thích single-threaded, call stack, Event Loop, non-blocking I/O và callback.
- [ ] Biết `package.json`, `npm --version` và `npm init`.
- [ ] Phân biệt REST API và RESTful API, URI, separation of concerns và sáu REST constraints.
- [ ] Nhớ bài UserRole: `username`, `role`, file JSON `data.db`, CRUD và SOA.

---

# Phần J. Ngân hàng nâng cao: câu tình huống và đọc đoạn lệnh

> Phần này luyện cách suy luận từ nội dung slide. Với các trang chỉ có tiêu đề/hình minh họa mà không có mã nguồn đọc được, không suy diễn thêm cú pháp ngoài tài liệu.

### Câu 121
Một người sửa `server.js`, chạy `git add server.js`, nhưng chưa chạy commit. Thay đổi đang ở đâu?

A. Remote repository  
B. Staging area  
C. Chỉ browser history  
D. Đã thành snapshot trong commit

### Câu 122
Sau khi đã commit thay đổi vào local repository, muốn đưa branch và dữ liệu lên GitHub thì dùng lệnh nào?

A. `git diff`  
B. `git status`  
C. `git push`  
D. `git add`

### Câu 123
Một thành viên muốn lấy repository từ remote về máy để bắt đầu làm việc. Lệnh phù hợp nhất là gì?

A. `git clone url [dir]`  
B. `git commit`  
C. `git branch`  
D. `git diff`

### Câu 124
Trạng thái nào mô tả đúng ý nghĩa của `HEAD` trong slide?

A. Tên server GitHub  
B. File đang nằm trong staging area  
C. Current version trong working directory  
D. URI của HTTP request

### Câu 125
Một nhóm muốn tiếp tục phát triển release mới nhưng vẫn giữ release cũ. Khái niệm Git nào hỗ trợ trực tiếp mục tiêu này?

A. Cache  
B. Branch  
C. MIME type  
D. Callback

### Câu 126
Lệnh nào chỉ xem trạng thái file, không được slide mô tả là lệnh ghi snapshot?

A. `git status`  
B. `git commit`  
C. `git push`  
D. `git add`

### Câu 127
Theo mô hình repository trong slide, commit mới thường tạo thêm điều gì?

A. Một snapshot mới của toàn bộ file  
B. Một HTTP port mới  
C. Một NPM package mới  
D. Một response body bắt buộc

### Câu 128
Một client gửi request để lấy dữ liệu của resource và không muốn thay đổi trạng thái server. Method nào phù hợp nhất?

A. DELETE  
B. POST  
C. GET  
D. PUT

### Câu 129
Trong request sau, đâu là request line?

```http
GET /users?role=admin HTTP/1.1
Accept: application/json
```

A. `Accept: application/json`  
B. `GET /users?role=admin HTTP/1.1`  
C. `application/json`  
D. `role=admin`

### Câu 130
Trong cùng request ở câu 129, `Accept: application/json` thuộc phần nào?

A. Request header  
B. Request body  
C. Status line  
D. Git commit

### Câu 131
Đoạn nào thể hiện dữ liệu được gửi trong body thay vì gắn vào URL?

A. `GET /users?role=admin`  
B. `HEAD /users/1`  
C. `POST /users` kèm JSON bên dưới  
D. `OPTIONS /users`

### Câu 132
Response có status line, headers và body. Thành phần nào có thể không xuất hiện?

A. Status line  
B. Headers  
C. Body  
D. HTTP version trong status line

### Câu 133
Đọc response sau:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<html>...</html>
```

Status code và body lần lượt là gì?

A. `200`; `<html>...</html>`  
B. `text/html`; `200 OK`  
C. `HTTP/1.1`; `Content-Type`  
D. `OK`; `HTTP/1.1`

### Câu 134
Theo ví dụ trong slide, response có status code `401` nên được hiểu thế nào?

A. Request thành công  
B. Request thất bại/không được cấp quyền  
C. Resource vừa được tạo  
D. Response không có headers

### Câu 135
Muốn kiểm tra headers trước khi tải nội dung resource, chọn method nào?

A. POST  
B. PUT  
C. HEAD  
D. DELETE

### Câu 136
Muốn biết server/resource hỗ trợ những HTTP methods và headers nào, chọn method nào?

A. GET  
B. OPTIONS  
C. PATCH  
D. POST

### Câu 137
Request nào thể hiện cập nhật một phần resource?

A. `PATCH /api/users/123` với chỉ trường `email`  
B. `GET /api/users/123`  
C. `HEAD /api/users/123`  
D. `OPTIONS /api/users`

### Câu 138
Theo ví dụ PUT trong slide, vì sao body chứa cả `name` và `email`?

A. PUT thường gửi toàn bộ updated resource representation  
B. PUT chỉ được phép gửi headers  
C. PUT luôn là thao tác đọc  
D. PUT dùng để hỏi options

### Câu 139
Điều gì xảy ra theo mô tả slide nếu resource chưa tồn tại và client dùng PUT với dữ liệu phù hợp?

A. PUT có thể tạo resource mới  
B. PUT chỉ trả headers  
C. PUT luôn xóa server  
D. PUT biến thành Git commit

### Câu 140
Vì sao lặp lại DELETE trên cùng resource có thể có cùng hiệu ứng như một lần?

A. DELETE là cacheable  
B. DELETE là idempotent  
C. DELETE là media independent  
D. DELETE là callback

### Câu 141
Phát biểu nào đúng về HTTP/2.0 theo slide?

A. Các browser hiện đại trong slide hỗ trợ HTTP/2.0 và client có thể gửi nhiều query cùng lúc  
B. HTTP/2.0 hoàn toàn obsolete  
C. HTTP/2.0 chỉ có một request cho mọi TCP connection  
D. HTTP/2.0 không có response

### Câu 142
Nếu dữ liệu của request là hình ảnh hoặc JSON, điều kiện nào liên quan đến đặc tính Media Independent?

A. Client và server phải chỉ rõ format bằng MIME types  
B. Phải lưu dữ liệu vào GitHub  
C. Phải dùng method HEAD  
D. Phải tạo branch mới

### Câu 143
Một response đã được lưu để dùng lại nhằm cải thiện hiệu năng. Đây là ví dụ của đặc tính nào?

A. Branching  
B. Caching support  
C. Staging  
D. Code on Demand

**Đáp án 121-143:** 121B, 122C, 123A, 124C, 125B, 126A, 127A, 128C, 129B, 130A, 131C, 132C, 133A, 134B, 135C, 136B, 137A, 138A, 139A, 140B, 141A, 142A, 143B.

**Giải thích nhanh:** `add` đưa thay đổi vào staging area, `commit` ghi snapshot, `push` đưa dữ liệu lên remote. Trong HTTP, request có line/header/body; response có status line/header và body tùy chọn. GET đọc, POST gửi dữ liệu, PUT xử lý representation đầy đủ, PATCH sửa một phần, DELETE xóa, HEAD chỉ lấy headers và OPTIONS hỏi khả năng hỗ trợ.

### Câu 144
Trong Node.js, câu nào đúng nhất khi so sánh JavaScript và Event Loop?

A. JavaScript có một call stack; Event Loop điều phối callback và asynchronous operations  
B. JavaScript có nhiều call stack; Event Loop chỉ lưu file  
C. JavaScript không tuần tự; Event Loop chỉ quản lý Git  
D. JavaScript không hỗ trợ I/O

### Câu 145
Một thao tác system I/O đang chờ hoàn tất. Theo slide, Node.js có thể làm gì để tránh blocking?

A. Offload duties cho system kernel khi có thể  
B. Xóa thao tác I/O  
C. Đưa thao tác vào remote repository  
D. Đổi I/O thành CSS

### Câu 146
Trong mô hình callback, callback được gọi vào thời điểm nào?

A. Theo thứ tự thực thi do cơ chế bất đồng bộ/Event Loop điều phối  
B. Luôn trước khi thao tác chính bắt đầu  
C. Chỉ sau khi chạy `git push`  
D. Chỉ khi có status code 401

### Câu 147
Nhận định nào tránh hiểu sai về Node.js?

A. Single-threaded không đồng nghĩa với không thể xử lý concurrent operations  
B. Single-threaded nghĩa là không thể xử lý I/O  
C. Event Loop tạo nhiều JavaScript call stack cho mọi callback  
D. Mọi thao tác đều blocking

### Câu 148
Để khởi tạo `package.json`, người học cần đứng ở đâu khi chạy lệnh theo slide?

A. Trong project directory  
B. Trong browser history  
C. Trong remote repository bắt buộc  
D. Trong HTTP body

### Câu 149
Sau khi chạy `npm init`, người dùng cần làm gì theo hướng dẫn?

A. Trả lời các prompts để khởi tạo  
B. Chạy ngay `git diff`  
C. Xóa package.json  
D. Gửi POST bắt buộc

### Câu 150
Mối quan hệ nào đúng giữa NPM và package?

A. NPM cung cấp kho package/module online và CLI quản lý dependency; package có thể gồm JS files và manifest  
B. NPM là một HTTP status code  
C. Package chỉ là một Git branch  
D. NPM chỉ dùng để xem browser history

### Câu 151
RESTful API nhận diện từng resource bằng gì?

A. URI duy nhất  
B. Một call stack  
C. Một staging area  
D. Một NPM version

### Câu 152
Một API chỉ dùng GET, POST nhưng không thực hiện đầy đủ mọi REST constraint. Theo cách phân biệt trong slide, gọi mô tả nào phù hợp hơn?

A. REST API  
B. Chắc chắn là RESTful API đầy đủ  
C. Git repository  
D. Node package

### Câu 153
Một API tuân theo Stateless, Client-Server, Uniform Interface, Cacheable, Layered System và Code on Demand. Đây là mô tả của gì?

A. RESTful API  
B. Working directory  
C. HTTP body  
D. Local branch

### Câu 154
Trong sáu constraint được slide liệt kê, mục nào KHÔNG thuộc danh sách?

A. Client-Server  
B. Layered System  
C. Uniform Interface  
D. Version Control

### Câu 155
Tách client và server để mỗi phía tiến hóa độc lập là ví dụ của nguyên tắc nào?

A. Separation of Concerns  
B. Git clone  
C. HTTP status line  
D. NPM initialization

### Câu 156
Với entity `UserRole(username: string, role: string)`, request JSON nào phù hợp nhất để tạo một bản ghi mới theo bài tập?

A. `{"username":"anna","role":"admin"}` gửi bằng POST  
B. `{"method":"GET"}` gửi bằng DELETE  
C. `{"role":"admin"}` gửi bằng HEAD để tạo  
D. Không gửi body nào bằng OPTIONS

### Câu 157
Nếu UserAccount của bài tập được lưu trong `data.db`, định dạng dữ liệu cần chú ý là gì?

A. JSON-formatted  
B. HTTP status-formatted  
C. Git branch-formatted  
D. CSS-formatted

### Câu 158
Thao tác nào đại diện cho chữ U trong CRUD theo cách dùng HTTP method ở các slide?

A. PUT hoặc PATCH để cập nhật  
B. GET để xóa  
C. POST để đọc duy nhất  
D. HEAD để tạo

### Câu 159
Trong bài UserRole, vì sao cần File System Interaction?

A. Vì dữ liệu được mô tả là lưu trong file `data.db`  
B. Vì Git bắt buộc dùng file này  
C. Vì HTTP không có body  
D. Vì NPM không có package

### Câu 160
Bộ công cụ/nội dung nào được liệt kê trực tiếp trong objectives slide 07?

A. Node.js HTTP Modules, Postman, File System Interaction, SOA User-Role CRUD và Axios  
B. Chỉ Git branch và GitHub fork  
C. Chỉ CSS, HTML và SQL  
D. Chỉ HTTP/2.0 và browser history

**Đáp án 144-160:** 144A, 145A, 146A, 147A, 148A, 149A, 150A, 151A, 152A, 153A, 154D, 155A, 156A, 157A, 158A, 159A, 160A.

**Giải thích nhanh:** JavaScript chạy tuần tự trên một call stack, còn Event Loop điều phối asynchronous operations, system I/O và callbacks. `npm init` chạy trong project directory và khởi tạo `package.json`. RESTful API dùng URI, HTTP methods, separation of concerns và sáu constraint. Bài UserRole dùng `username`, `role`, file JSON `data.db`, CRUD và SOA.

## Câu tự luận ngắn để kiểm tra mức hiểu

1. Trình bày luồng `working directory -> local repository -> remote repository`. Từ khóa: sửa file, staging/commit, push.
2. Phân biệt `git add`, `git commit`, `git pull` và `git push`. Từ khóa: staging, snapshot, fetch/merge, remote.
3. Nêu ba thành phần của HTTP request. Từ khóa: request line, headers, body.
4. Nêu các thành phần của HTTP response và cho biết body có bắt buộc không. Từ khóa: status line, headers, optional body.
5. Chọn method cho bốn thao tác CRUD UserRole. Từ khóa: GET đọc, POST tạo, PUT/PATCH cập nhật, DELETE xóa.
6. Giải thích vì sao Node.js có thể xử lý non-blocking I/O dù JavaScript single-threaded. Từ khóa: call stack, Event Loop, system kernel.
7. Nêu sáu REST constraints trong slide. Từ khóa: Stateless, Client-Server, Uniform Interface, Cacheable, Layered System, Code on Demand.
8. Mô tả bài UserRole Management. Từ khóa: username/role string, `data.db`, JSON, CRUD, SOA.

## Ma trận tự chấm

| Mức | Cần làm được | Câu nên đạt |
|---|---|---|
| Nhận biết | Nhớ định nghĩa, tên lệnh, method và thành phần message | 1-20, 28-48, 51-73 |
| Thông hiểu | Phân biệt khái niệm gần nhau và giải thích mục đích | 74-96, 108-120 |
| Vận dụng | Đọc request/lệnh, chọn thao tác cho CRUD và Git | 49-50, 89-96, 121-160 |
| Tự trình bày | Tự giải thích luồng và kiến trúc bằng lời | Câu tự luận 1-8 |

### Mức điểm gợi ý

- **0-40%:** Học lại bảng thuật ngữ và sơ đồ Git/HTTP trước khi làm tiếp.
- **41-70%:** Đã nhớ nền tảng; tập trung các cặp dễ nhầm GET/POST, PUT/PATCH, pull/push.
- **71-90%:** Có thể giải thích phần lớn tình huống; luyện thêm câu tự luận và đọc request.
- **91-100%:** Có thể tự mô tả bài UserRole từ entity, file dữ liệu, CRUD đến SOA.

---

# Phần L. Trọng tâm có khả năng xuất hiện trong giữa kỳ

## 1. Nhóm câu hỏi cần học thuộc và hiểu bản chất

### Câu 161
HTTP là giao thức gì và được dùng để làm gì?

A. Giao thức tầng ứng dụng dùng trao đổi dữ liệu giữa client và server trên Web  
B. Hệ quản trị cơ sở dữ liệu dùng lưu UserRole  
C. Hệ thống quản lý phiên bản dùng lưu commit  
D. Công cụ quản lý package Node.js

### Câu 162
Port TCP mặc định của HTTP được nêu trong slide là gì?

A. 443  
B. 80  
C. 22  
D. 3000

### Câu 163
Hãy chọn tập đặc điểm đúng của HTTP theo slide.

A. Stateful, luôn mở kết nối, chỉ truyền HTML  
B. Stateless, connectionless, media independent và hỗ trợ caching  
C. Single-threaded, callback và staging  
D. Branch, commit, push và pull

### Câu 164
Vì sao HTTP được gọi là stateless?

A. Mỗi request được xử lý như request mới; trạng thái không tự được ghi nhớ nếu không dùng cookies, tokens hoặc sessions  
B. Server lưu mọi request vĩnh viễn  
C. Client không thể gửi request thứ hai  
D. Mọi response đều bị xóa

### Câu 165
Một HTTP request thường gồm những thành phần chính nào?

A. Request line, request headers và request message body  
B. Status line, response headers và response body  
C. Commit, branch và HEAD  
D. Package, module và dependency

### Câu 166
Một HTTP response thường gồm những thành phần nào?

A. Request line, request headers và request body  
B. Status line, response headers và response body tùy chọn  
C. Working directory, local repository và remote repository  
D. URI, callback và NPM version

### Câu 167
Phân biệt đúng nhất GET và POST là gì?

A. GET thường lấy dữ liệu, tham số có thể nằm trong URL; POST gửi dữ liệu trong request body và thường có side effect  
B. GET xóa resource, POST chỉ lấy headers  
C. GET luôn gửi body, POST luôn gửi dữ liệu trong URL  
D. GET và POST không khác nhau

### Câu 168
Phân biệt PUT và PATCH theo nội dung slide.

A. PUT thường gửi toàn bộ representation; PATCH áp dụng thay đổi một phần  
B. PUT chỉ đọc headers; PATCH xóa resource  
C. PUT dùng cho Git; PATCH dùng cho NPM  
D. Hai method chỉ khác tên

### Câu 169
HEAD và OPTIONS lần lượt dùng cho mục đích nào?

A. HEAD lấy headers; OPTIONS xác định các method và headers được hỗ trợ  
B. HEAD tạo resource; OPTIONS xóa resource  
C. HEAD cập nhật toàn bộ; OPTIONS cập nhật một phần  
D. HEAD đẩy code; OPTIONS kéo code

### Câu 170
Ý nghĩa của status code `200` và `401` trong ví dụ slide là gì?

A. `200` thành công; `401` thể hiện request thất bại/không được cấp quyền  
B. `200` xóa thành công; `401` tạo resource  
C. `200` là request body; `401` là response header  
D. Cả hai đều chỉ phiên bản HTTP

### Câu 171
Vì sao DELETE được gọi là idempotent theo slide?

A. Gửi lặp lại có cùng hiệu ứng như gửi một lần  
B. Gửi lặp lại tạo thêm resource  
C. DELETE không tạo side effect  
D. DELETE chỉ lấy dữ liệu

### Câu 172
Nêu đúng vai trò của VCS.

A. Theo dõi, quản lý và phân phối các revision của code  
B. Chỉ chạy asynchronous I/O  
C. Chỉ định MIME type  
D. Chỉ gửi HTTP response

### Câu 173
Ba lợi ích Backup, Branch và Collaborate của version control lần lượt là gì?

A. Hoàn tác/tham chiếu bản cũ; giữ release cũ khi làm release mới; làm việc song song với đồng đội  
B. Tạo API; tạo package; tạo callback  
C. Cache response; gửi body; lấy headers  
D. Tạo user; xóa user; sửa role

### Câu 174
Mô tả nào đúng về commit?

A. Commit là snapshot của toàn bộ file tại một thời điểm và có hash làm commit ID  
B. Commit là file JSON lưu UserAccount  
C. Commit là HTTP request gửi lên server  
D. Commit là một callback của Node.js

### Câu 175
Trình tự nào mô tả đúng một thay đổi đi từ file đến commit và remote?

A. Sửa file -> `git add` -> `git commit` -> `git push`  
B. `git push` -> `git commit` -> sửa file -> `git add`  
C. `git diff` -> `npm init` -> `git clone` -> `git pull`  
D. `git status` -> xóa file -> `git push` -> `git init`

### Câu 176
Phân biệt `git pull` và `git push`.

A. `pull` fetch từ remote và cố gắng merge; `push` đẩy branch và dữ liệu lên remote  
B. `pull` đưa file vào staging; `push` ghi local snapshot  
C. `pull` tạo package.json; `push` chạy callback  
D. Hai lệnh đều chỉ xem trạng thái file

### Câu 177
JavaScript và Node.js Event Loop được mô tả thế nào?

A. JavaScript thực thi tuần tự trên một call stack; Event Loop điều phối asynchronous operations, system I/O và callbacks  
B. JavaScript luôn có nhiều call stack; Event Loop chỉ quản lý Git  
C. JavaScript không có call stack; Event Loop chỉ chạy CSS  
D. Node.js không thể xử lý concurrent operations

### Câu 178
Node.js có thể thực hiện non-blocking I/O dù JavaScript single-threaded nhờ đâu?

A. Offload duties cho system kernel khi có thể và để Event Loop điều phối tiếp  
B. Tạo một repository cho mỗi I/O  
C. Đưa mọi I/O vào browser history  
D. Biến I/O thành một HTTP status code

### Câu 179
NPM và `package.json` có quan hệ gì?

A. NPM là kho package/module và CLI quản lý dependency; `package.json` chỉ định properties của package/project  
B. NPM là một status code; `package.json` là một Git branch  
C. NPM chỉ dùng để tạo HTTP response  
D. `package.json` thay thế Event Loop

### Câu 180
Lệnh nào khởi tạo `package.json` theo slide?

A. `npm init`  
B. `npm clone`  
C. `git package`  
D. `node init-http`

### Câu 181
RESTful API có những đặc điểm nào trong slide?

A. Tuân theo sáu REST constraints, dùng HTTP methods thích hợp, nhận diện resource bằng URI và tách client/server  
B. Chỉ dùng POST và không có URI  
C. Không dùng HTTP  
D. Chỉ lưu commit trong local repository

### Câu 182
Sáu REST architectural constraints được liệt kê là gì?

A. Stateless, Client-Server, Uniform Interface, Cacheable, Layered System, Code on Demand  
B. GET, POST, PUT, DELETE, HEAD, PATCH  
C. Add, commit, push, pull, clone, diff  
D. HTML, CSS, JS, SQL, JSON, NPM

### Câu 183
URI có vai trò gì trong RESTful API?

A. Nhận diện duy nhất một resource để client có thể truy cập và thao tác  
B. Lưu toàn bộ callback  
C. Ghi snapshot Git  
D. Khởi tạo `package.json`

### Câu 184
Bài UserRole Management trong slide yêu cầu những gì?

A. CRUD cho entity có `username: string`, `role: string`, lưu UserAccount trong JSON `data.db` và thiết kế theo SOA  
B. Chỉ hiển thị HTML và không lưu dữ liệu  
C. Chỉ tạo Git branch  
D. Chỉ kiểm tra HTTP/2.0

**Đáp án phần L:** 161B, 162B, 163B, 164A, 165A, 166B, 167A, 168A, 169A, 170A, 171A, 172A, 173A, 174A, 175A, 176A, 177A, 178A, 179A, 180A, 181A, 182A, 183A, 184A.

## 2. Câu hỏi mở giữa kỳ kèm đáp án gợi ý

### Câu mở 1: HTTP và mô hình client-server
**Đề:** Trình bày HTTP là gì, client và server trao đổi với nhau như thế nào. Nêu port mặc định và ít nhất ba đặc điểm của HTTP.

**Đáp án gợi ý:** HTTP là Hypertext Transfer Protocol, một giao thức tầng ứng dụng dựa trên TCP/IP để truyền dữ liệu giữa client và server trên Web. Client gửi request, server xử lý và trả response. Port TCP mặc định là 80. Các đặc điểm có thể nêu: stateless, connectionless, media independent và caching support. Stateless có thể dùng cookies, tokens hoặc sessions để bổ sung việc duy trì trạng thái.

**Thang điểm gợi ý 1,0 điểm:** định nghĩa và tầng ứng dụng 0,2; client/request và server/response 0,3; port 80 0,1; nêu đúng ba đặc điểm 0,3; giải thích rõ một đặc điểm 0,1.

### Câu mở 2: Cấu trúc HTTP request/response
**Đề:** So sánh cấu trúc HTTP request và HTTP response. Giải thích vai trò của line, headers và body.

**Đáp án gợi ý:** Request gồm request line, request headers và request message body. Request line cho biết method/resource; headers chứa thông tin bổ sung; body có thể chứa dữ liệu gửi lên server. Response gồm status line, headers và body tùy chọn. Status line chứa HTTP version, status code và mô tả ngắn; headers chứa thông tin như server hoặc content type; body chứa nội dung trả về như HTML hoặc dữ liệu nhị phân.

**Thang điểm gợi ý 1,0 điểm:** nêu đúng ba phần của request 0,3; nêu đúng ba phần của response 0,3; giải thích status line 0,2; giải thích headers/body 0,2.

### Câu mở 3: HTTP methods
**Đề:** Trình bày mục đích của GET, POST, PUT, PATCH, DELETE, HEAD và OPTIONS. Cho mỗi method một tình huống ngắn.

**Đáp án gợi ý:** GET lấy dữ liệu; POST gửi dữ liệu trong body và thường tạo hoặc gây side effect; PUT gửi representation đầy đủ để tạo/cập nhật; PATCH cập nhật một phần; DELETE xóa resource và là idempotent theo slide; HEAD lấy headers không lấy dữ liệu thực tế; OPTIONS hỏi các method/header mà resource hỗ trợ. Ví dụ có thể dùng `/api/users/123` như các đoạn minh họa trong slide.

**Thang điểm gợi ý 1,5 điểm:** mỗi method đúng mục đích 0,15 x 7 = 1,05; nêu đúng khác biệt PUT/PATCH 0,2; nêu đúng DELETE idempotent 0,15; tình huống phù hợp 0,1.

### Câu mở 4: Phân tích đoạn HTTP
**Đề:** Phân tích đoạn sau và giải thích nó làm gì:

```http
PATCH /api/users/123
Content-Type: application/json
{
  "email": "newemail@example.com"
}
```

**Đáp án gợi ý:** Đây là request dùng PATCH đến resource user có id 123. Header `Content-Type` cho biết dữ liệu trong body có định dạng JSON. Body chỉ chứa trường `email`, vì vậy theo slide đây là cập nhật một phần resource, không phải gửi toàn bộ representation như PUT.

**Thang điểm gợi ý 1,0 điểm:** xác định PATCH 0,2; xác định URI/user 123 0,2; giải thích header 0,2; đọc đúng JSON body 0,2; phân biệt partial update với PUT 0,2.

### Câu mở 5: Git workflow
**Đề:** Mô tả quy trình từ lúc sửa file trong working directory đến lúc chia sẻ thay đổi trên remote repository. Giải thích vai trò của `git add`, `git commit` và `git push`.

**Đáp án gợi ý:** Người dùng sửa file trong working directory, chạy `git add files` để đưa nội dung vào staging area, chạy `git commit` để ghi snapshot của staging area vào local repository, sau đó chạy `git push` để đẩy branch và dữ liệu lên remote repository như GitHub. `git status` dùng xem trạng thái; `git diff` dùng xem khác biệt của phần đã sửa/staged theo mô tả slide.

**Thang điểm gợi ý 1,0 điểm:** đúng ba khu vực repository 0,2; đúng thứ tự 0,3; giải thích `add` 0,15; `commit` 0,15; `push` 0,15; nêu một lệnh kiểm tra 0,05.

### Câu mở 6: Event Loop
**Đề:** Giải thích vì sao Node.js có thể xử lý asynchronous operations và non-blocking I/O dù JavaScript là single-threaded.

**Đáp án gợi ý:** JavaScript thực thi tuần tự trên một call stack. Trong Node.js, Event Loop là cơ chế điều phối asynchronous operations, system I/O và thứ tự callback. Khi có thể, công việc được offload cho system kernel. Sau đó Event Loop điều phối callback khi công việc phù hợp để tiếp tục, giúp xử lý concurrent operations và mô phỏng hành vi multi-threaded thông qua môi trường chạy.

**Thang điểm gợi ý 1,0 điểm:** single-threaded/call stack 0,2; Event Loop 0,3; system I/O/offload 0,2; callback 0,2; concurrent operations 0,1.

### Câu mở 7: RESTful API
**Đề:** REST API và RESTful API khác nhau thế nào theo slide? Trình bày sáu REST constraints.

**Đáp án gợi ý:** REST API có thể theo nhiều nguyên tắc REST và dùng HTTP methods nhưng không nhất thiết thực hiện đầy đủ mọi constraint. RESTful API có các đặc trưng của REST architecture và tuân theo sáu constraint: Stateless, Client-Server, Uniform Interface, Cacheable, Layered System và Code on Demand. RESTful API dùng method phù hợp, URI để nhận diện resource và tách client/server.

**Thang điểm gợi ý 1,0 điểm:** phân biệt REST/RESTful 0,3; kể đúng sáu constraint 0,4; URI và HTTP methods 0,15; separation of concerns 0,15.

### Câu mở 8: UserRole Management
**Đề:** Thiết kế mô tả ngắn cho hệ thống UserRole Management đúng theo slide 07.

**Đáp án gợi ý:** Entity UserRole có `username: string` và `role: string`. UserAccount data được lưu trong file JSON tên `data.db`. Hệ thống phải thực hiện CRUD operations và được thiết kế theo Service-Oriented Architecture. Có thể dùng Node.js HTTP Module để nhận request, File System Interaction để làm việc với file dữ liệu, Postman để kiểm tra request/API và Axios là một nội dung được nêu trong objectives.

**Thang điểm gợi ý 1,0 điểm:** entity/kiểu dữ liệu 0,2; file và định dạng 0,2; CRUD 0,2; SOA 0,2; nêu đúng công cụ/nội dung slide 0,2.

## 3. Đề mô phỏng giữa kỳ

### Phần 1: Trắc nghiệm 4 điểm

Chọn 8 câu bất kỳ trong nhóm câu 161-184, mỗi câu 0,5 điểm. Ưu tiên tự làm mà không nhìn đáp án.

### Phần 2: Tự luận 6 điểm

1. **HTTP (1,5 điểm):** Trình bày request/response và phân biệt GET với POST.
2. **HTTP methods (1,5 điểm):** Chọn method và giải thích cho các thao tác: lấy user, tạo UserRole, cập nhật riêng email, xóa user.
3. **Git (1,0 điểm):** Viết và giải thích chuỗi lệnh từ sửa file đến push lên remote.
4. **Node.js (1,0 điểm):** Giải thích call stack, Event Loop, callback và non-blocking I/O.
5. **REST/UserRole (1,0 điểm):** Nêu sáu REST constraints và mô tả entity/file/kiến trúc của bài UserRole.

### Đáp án khung cho đề mô phỏng

- Lấy user: GET; tạo UserRole: POST; cập nhật riêng email: PATCH; xóa user: DELETE.
- Chuỗi Git: sửa file -> `git add` -> `git commit` -> `git push`.
- Node.js: một call stack; Event Loop điều phối asynchronous operations/callback; I/O có thể được offload cho system kernel.
- UserRole: `username: string`, `role: string`, JSON `data.db`, CRUD, SOA.
