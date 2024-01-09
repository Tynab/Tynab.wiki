# DESIGN PATTERN

## Explain

### MVC

- Model: Đây là phần "lõi" của ứng dụng, nơi xử lý dữ liệu và quy tắc nghiệp vụ. Nó chịu trách nhiệm truy xuất dữ liệu từ cơ sở dữ liệu, xử lý (ví dụ, tính toán, thực hiện các quy tắc nghiệp vụ) và sau đó gửi dữ liệu đó trở lại controller hoặc view.

- View: Giao diện người dùng của ứng dụng. Nó chịu trách nhiệm hiển thị dữ liệu từ model cho người dùng. Trong MVC, views chỉ làm việc với dữ liệu để hiển thị, chúng không xử lý hoặc lưu trữ dữ liệu.

- Controller: Làm trung gian giữa model và view. Nó nhận yêu cầu từ người dùng, quyết định nên làm gì với yêu cầu đó (ví dụ, nào là cập nhật dữ liệu, nào là chỉ hiển thị thông tin), gọi model để lấy dữ liệu và sau đó chọn một view để hiển thị dữ liệu đó.

### MVVM

- Model: Tương tự như trong MVC, model trong MVVM chứa dữ liệu và quy tắc nghiệp vụ. Nó không biết gì về giao diện người dùng hay cách dữ liệu được trình bày.

- View: Là giao diện người dùng, hiển thị dữ liệu cho người dùng và thu thập các tương tác người dùng. Trong MVVM, view liên kết (bind) trực tiếp tới ViewModel, cho phép cập nhật tự động giữa giao diện và dữ liệu.

- ViewModel: Là một lớp trung gian giữa Model và View. Nó chứa logic giao diện người dùng và trình bày dữ liệu từ Model dưới dạng có thể hiển thị và tương tác được trên View. ViewModel xử lý tất cả các tương tác của giao diện người dùng và chuyển đổi dữ liệu từ Model để hiển thị trong View, giúp giảm bớt gánh nặng logic trên giao diện và đơn giản hóa việc kiểm thử.

### CQRS

- Command: Phần này xử lý các yêu cầu thay đổi dữ liệu, chẳng hạn như thêm, cập nhật hoặc xóa thông tin. Các lệnh không trả về dữ liệu và chỉ tập trung vào việc thực hiện một hành động cụ thể.

- Query: Phần này chuyên trách việc đọc dữ liệu. Các truy vấn không thay đổi trạng thái của dữ liệu mà chỉ trả về thông tin cần thiết.

### DDD

- Domain: Đây là trọng tâm của DDD. Domain là lĩnh vực kinh doanh hoặc lĩnh vực chuyên môn mà phần mềm đang được xây dựng để phục vụ. Phân tích và hiểu rõ domain là chìa khóa để xây dựng một giải pháp phần mềm hiệu quả.

- Model: DDD nhấn mạnh việc xây dựng một mô hình phần mềm phản ánh sát với thực tế kinh doanh. Mô hình này bao gồm tất cả các khái niệm, quy tắc và logic liên quan đến lĩnh vực kinh doanh.

- Ubiquitous Language: DDD khuyến khích việc sử dụng một "ngôn ngữ chung" giữa nhóm phát triển và các chuyên gia kinh doanh. Ngôn ngữ này giúp đảm bảo rằng mọi người đều hiểu các khái niệm giống nhau và giao tiếp một cách hiệu quả.

- Bounded Contexts: Là phần chia nhỏ của domain, nơi một mô hình nhất định được áp dụng. Mỗi Bounded Context có mô hình riêng và không phụ thuộc vào các mô hình khác, giúp quản lý sự phức tạp và rõ ràng trong mô hình hóa.

- Entities and Value Objects: Trong DDD, dữ liệu được mô hình hóa dưới dạng các "thực thể" (có danh tính duy nhất) và "đối tượng giá trị" (được xác định bởi thuộc tính của chúng).

- Repositories and Services: Repositories quản lý việc truy cập dữ liệu cho các thực thể, trong khi Services chứa logic nghiệp vụ không thuộc về một thực thể cụ thể nào.

### Clean Architecture

- Tách biệt Các mối quan tâm: Clean Architecture nhấn mạnh việc tách biệt rõ ràng các mối quan tâm trong ứng dụng, chẳng hạn như logic nghiệp vụ, giao diện người dùng, lưu trữ dữ liệu, v.v.

- Cấu trúc hình tròn tập trung: Trong mô hình này, mã nguồn được tổ chức theo các lớp hình tròn, với lõi là các quy tắc nghiệp vụ (business rules) và mỗi lớp ngoại vi phục vụ một mục đích cụ thể (ví dụ: giao diện người dùng, cơ sở dữ liệu, thiết bị ngoại vi). Các lớp ngoại biên phụ thuộc vào các lớp nằm ở trung tâm, chứ không ngược lại.

- Tự do về công nghệ: Clean Architecture không ràng buộc với một công nghệ cụ thể nào, cho phép dễ dàng thay đổi hoặc nâng cấp công nghệ mà không ảnh hưởng nhiều đến phần còn lại của hệ thống.

- Ổn định và bảo trì: Với cách tổ chức này, mã nguồn trở nên dễ ổn định và bảo trì hơn. Các thay đổi trong giao diện người dùng hoặc cơ sở dữ liệu có thể được thực hiện mà không ảnh hưởng đến logic nghiệp vụ.

- Nguyên tắc phụ thuộc đảo ngược: Trong Clean Architecture, sự phụ thuộc giữa các thành phần là từ bên ngoài vào bên trong. Điều này có nghĩa là các thành phần ở tầng ngoài cùng (ví dụ: giao diện người dùng) phụ thuộc vào code ở tầng trong cùng (ví dụ: logic nghiệp vụ), chứ không ngược lại.

### N-Layer
N-Tier Architecture

- Presentation Layer: Đây là lớp giao diện người dùng (UI). Nó chịu trách nhiệm hiển thị dữ liệu cho người dùng và thu thập thông tin nhập từ người dùng. Lớp này tương tác với Business Layer để gửi và nhận dữ liệu.

- Business Logic Layer: Là trái tim của ứng dụng, nơi xử lý tất cả các quy tắc và logic nghiệp vụ. Nó nhận thông tin từ Presentation Layer, xử lý (như tính toán, thực hiện quyết định kinh doanh), và có thể truy xuất hoặc lưu trữ dữ liệu thông qua Data Access Layer.

- Data Access Layer: Lớp này chịu trách nhiệm tương tác với cơ sở dữ liệu hoặc bất kỳ nguồn dữ liệu nào khác. Nó cung cấp một giao diện để Business Layer có thể truy cập và thao tác dữ liệu mà không cần biết chi tiết về cách dữ liệu được lưu trữ và truy xuất.

### EDA
Event-Driven Architecture

- Event: Là trung tâm của EDA. Một sự kiện là một đối tượng nhẹ, thường chứa thông tin về một thay đổi hoặc hành động nào đó xảy ra trong hệ thống. Ví dụ: một sự kiện có thể là "Đơn hàng mới", "Cập nhật hàng tồn kho", v.v.

- Event Producers: Đây là các thành phần của hệ thống phát ra sự kiện. Chúng có thể là bất kỳ thứ gì từ một ứng dụng người dùng, một dịch vụ, hoặc thậm chí là một cảm biến trong một hệ thống IoT.

- Event Processing: Khi một sự kiện được phát ra, nó được xử lý bởi một hoặc nhiều thành phần xử lý sự kiện. Những xử lý này có thể thực hiện nhiều hành động khác nhau dựa trên thông tin trong sự kiện.

- Event Listeners/Subscribers: Đây là các thành phần đăng ký để lắng nghe và phản ứng với các sự kiện cụ thể. Khi sự kiện xảy ra, những người nghe này sẽ được thông báo và có thể thực hiện hành động tương ứng.

- Decoupling: Một trong những lợi ích lớn của EDA là nó giúp tách rời các thành phần hệ thống. Thành phần phát sự kiện không cần biết ai sẽ xử lý sự kiện, và người nghe không cần biết ai đã phát sự kiện.

- Scalability & Flexibility: EDA cho phép hệ thống dễ dàng mở rộng và thích ứng với các thay đổi. Các thành phần có thể được thêm vào hoặc thay đổi mà không ảnh hưởng đến phần còn lại của hệ thống.

### SOA
Service-Oriented Architecture

- Services: Trong SOA, một dịch vụ là một đơn vị chức năng độc lập và tự chứa. Mỗi dịch vụ cung cấp một chức năng kinh doanh cụ thể, như xử lý đơn hàng, quản lý khách hàng, v.v.

- Loose Coupling: Dịch vụ trong SOA được thiết kế để có ít sự phụ thuộc vào nhau nhất có thể (loose coupling). Điều này có nghĩa là một dịch vụ có thể được thay đổi hoặc thay thế mà không ảnh hưởng nhiều đến các dịch vụ khác.

- Interoperability: Các dịch vụ trong SOA thường sử dụng các chuẩn mở và giao thức chung (như HTTP, REST, SOAP) để đảm bảo tính tương thích, cho phép chúng dễ dàng tương tác với các ứng dụng và hệ thống khác.

- Reusability: Một trong những mục tiêu của SOA là tạo ra các dịch vụ có thể tái sử dụng trong các tình huống và ứng dụng khác nhau, giúp giảm chi phí và thời gian phát triển.

- Scalability: SOA hỗ trợ việc mở rộng ứng dụng bằng cách thêm các dịch vụ mới hoặc mở rộng các dịch vụ hiện tại mà không làm ảnh hưởng đến toàn bộ hệ thống.

- Standardization: SOA thường sử dụng các tiêu chuẩn và giao thức đã được chuẩn hóa, làm cho việc tích hợp và bảo trì trở nên dễ dàng hơn.

## Compare

### MVC

- Ưu điểm: Rõ ràng, tách biệt trách nhiệm giữa giao diện người dùng, logic nghiệp vụ, và truy cập dữ liệu.

- Nhược điểm: Có thể khó mở rộng với các ứng dụng lớn và phức tạp.

- Ứng dụng: Chủ yếu cho các ứng dụng web, giúp quản lý mã nguồn và bảo trì dễ dàng.

### MVVM

- Ưu điểm: Hỗ trợ ràng buộc dữ liệu (data binding), giảm mã boilerplate, tốt cho các ứng dụng có giao diện phức tạp.

- Nhược điểm: Cần thời gian để hiểu và triển khai đúng cách.

- Ứng dụng: Phổ biến trong WPF, Xamarin, và các ứng dụng cần tương tác giao diện người dùng mạnh mẽ.

### CQRS

- Ưu điểm: Tối ưu hóa hiệu suất bằng cách tách rõ ràng giữa hành động đọc và viết.

- Nhược điểm: Tăng phức tạp, không phù hợp với mọi loại ứng dụng.

- Ứng dụng: Hữu ích cho các hệ thống có yêu cầu cao về hiệu suất và phân tách logic đọc/viết.

### DDD

- Ưu điểm: Tập trung vào logic kinh doanh và mô hình hóa phức tạp, tăng cường khả năng bảo trì và mở rộng.

- Nhược điểm: Cần sự tham gia của chuyên gia kinh doanh, có thể quá phức tạp cho các ứng dụng nhỏ.

- Ứng dụng: Phù hợp với các ứng dụng phức tạp cần sự hiểu biết sâu sắc về lĩnh vực kinh doanh.

### Clean Architecture:

- Ưu điểm: Tách biệt mối quan tâm, dễ thay đổi công nghệ, tăng khả năng bảo trì và mở rộng.

- Nhược điểm: Có thể tốn công sức để thiết lập và duy trì.

- Ứng dụng: Thích hợp cho các ứng dụng cần mức độ cao về sự tách biệt và linh hoạt.

### N-Layer

- Ưu điểm: Cấu trúc rõ ràng và đơn giản, dễ hiểu và triển khai.

- Nhược điểm: Có thể gặp vấn đề về hiệu suất và mở rộng với lớp dữ liệu và kinh doanh.

- Ứng dụng: Phù hợp cho hầu hết các loại ứng dụng, từ nhỏ đến lớn.

### EDA

- Ưu điểm: Linh hoạt, phản ứng nhanh với sự kiện, tốt cho môi trường phân tán và thời gian thực.

- Nhược điểm: Quản lý sự kiện có thể trở nên phức tạp, khó debug.

- Ứng dụng: Hữu ích cho IoT, microservices, và các hệ thống cần xử lý sự kiện nhanh chóng.

### SOA

- Ưu điểm: Tích hợp linh hoạt, tái sử dụng dịch vụ, tốt cho tích hợp hệ thống lớn.

- Nhược điểm: Quản lý và bảo mật dịch vụ có thể phức tạp.

- Ứng dụng: Hữu ích cho các doanh nghiệp cần tích hợp nhiều hệ thống và dịch vụ.