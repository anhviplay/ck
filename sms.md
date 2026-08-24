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
Cặp cơ sở dữ liệu nào được nêu trong phần prerequisite?

A. MS-SQL Server và MongoDB  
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
