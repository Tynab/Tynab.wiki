# PRINCIPLE

## SOLID

### SRP

Single Responsibility Principle: Mỗi lớp (class) nên chỉ có một lý do để thay đổi. Điều này có nghĩa là một lớp nên chỉ thực hiện một chức năng cụ thể.

> Ví dụ: Một lớp User chỉ quản lý thông tin người dùng, trong khi một lớp UserDatabase quản lý tất cả các hoạt động liên quan đến lưu trữ và truy xuất thông tin người dùng từ cơ sở dữ liệu.

### OCP

Open/Closed Principle: Các phần mềm nên mở cho việc mở rộng nhưng đóng cho việc sửa đổi. Nói cách khác, bạn nên có thể thêm chức năng mới mà không cần sửa đổi mã hiện có.

> Ví dụ: Sử dụng kỹ thuật kế thừa và đa hình để mở rộng chức năng của một lớp mà không cần sửa đổi lớp đó.

### LSP

Liskov Substitution Principle: Các lớp con nên có thể thay thế cho lớp cha mà không làm ảnh hưởng đến tính chính xác của chương trình.

> Ví dụ: Nếu có một lớp Bird và một lớp con Duck, bạn nên có thể sử dụng lớp Duck ở mọi nơi mà lớp Bird được sử dụng mà không ảnh hưởng đến chức năng của chương trình.

### ISP

Interface Segregation Principle: Không nên buộc các lớp phải sử dụng các phương thức mà chúng không cần. Các giao diện nhỏ hơn, chuyên biệt hơn thường tốt hơn.

> Ví dụ: Thay vì có một giao diện lớn với nhiều phương thức, chia nó thành nhiều giao diện nhỏ hơn, mỗi giao diện phục vụ một mục đích cụ thể.

### DIP

Dependency Inversion Principle: Các module cấp cao không nên phụ thuộc vào các module cấp thấp. Cả hai nên phụ thuộc vào các trừu tượng. Trừu tượng không nên phụ thuộc vào chi tiết, nhưng chi tiết nên phụ thuộc vào trừu tượng.

> Ví dụ: Thay vì lớp EmailService phụ thuộc trực tiếp vào lớp SmtpClient, cả hai nên phụ thuộc vào một giao diện IEmailService.

## Dependency Injection

### Singleton

Đối tượng được khởi tạo một lần duy nhất trong vòng đời của một ứng dụng. Mỗi lần yêu cầu đối tượng, Dependency Injection sẽ cung cấp cùng một thực thể đó.

> Ví dụ: Một lớp ConfigurationManager được sử dụng để quản lý cấu hình ứng dụng. Khi đặt là Singleton, tất cả các thành phần trong ứng dụng sẽ chia sẻ cùng một ConfigurationManager, đảm bảo rằng cấu hình được đồng bộ trên toàn bộ ứng dụng.

### Transient

Mỗi khi đối tượng được yêu cầu, một thực thể mới sẽ được khởi tạo. Điều này có nghĩa là hai yêu cầu khác nhau sẽ nhận được hai đối tượng hoàn toàn độc lập.

> Ví dụ: Một lớp DatabaseConnection cung cấp kết nối đến cơ sở dữ liệu. Khi đặt là Transient, mỗi lần một đối tượng yêu cầu kết nối đến cơ sở dữ liệu, một DatabaseConnection mới sẽ được tạo, đảm bảo rằng không có xung đột giữa các kết nối.

### Scoped

Đối tượng được khởi tạo một lần cho mỗi "scope", thường là mỗi yêu cầu trong môi trường web. Điều này có nghĩa là trong phạm vi một yêu cầu, cùng một thực thể sẽ được sử dụng, nhưng một yêu cầu mới sẽ có một thực thể riêng.

> Ví dụ: Một lớp UserContext quản lý thông tin về người dùng đang tương tác với ứng dụng. Khi đặt là Scoped, mỗi yêu cầu sẽ có một UserContext riêng, đảm bảo rằng dữ liệu người dùng không bị xung đột giữa các yêu cầu.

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

### CA

Clean Architecture

- Separation of Concerns: Clean Architecture nhấn mạnh việc tách biệt rõ ràng các mối quan tâm trong ứng dụng, chẳng hạn như logic nghiệp vụ, giao diện người dùng, lưu trữ dữ liệu, v.v.

- Concentric Circle Structure: Trong mô hình này, mã nguồn được tổ chức theo các lớp hình tròn, với lõi là các quy tắc nghiệp vụ (business rules) và mỗi lớp ngoại vi phục vụ một mục đích cụ thể (ví dụ: giao diện người dùng, cơ sở dữ liệu, thiết bị ngoại vi). Các lớp ngoại biên phụ thuộc vào các lớp nằm ở trung tâm, chứ không ngược lại.

- Technology Agnosticism: Clean Architecture không ràng buộc với một công nghệ cụ thể nào, cho phép dễ dàng thay đổi hoặc nâng cấp công nghệ mà không ảnh hưởng nhiều đến phần còn lại của hệ thống.

- Stability and Maintenance: Với cách tổ chức này, mã nguồn trở nên dễ ổn định và bảo trì hơn. Các thay đổi trong giao diện người dùng hoặc cơ sở dữ liệu có thể được thực hiện mà không ảnh hưởng đến logic nghiệp vụ.

- Dependency Inversion Principle: Trong Clean Architecture, sự phụ thuộc giữa các thành phần là từ bên ngoài vào bên trong. Điều này có nghĩa là các thành phần ở tầng ngoài cùng (ví dụ: giao diện người dùng) phụ thuộc vào code ở tầng trong cùng (ví dụ: logic nghiệp vụ), chứ không ngược lại.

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

### CA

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

# MQ

Message Queue

## Explain

### Kafka

- Streaming Data: Kafka cho phép ứng dụng đọc và ghi dữ liệu dưới dạng luồng liên tục. Nó thường được sử dụng trong việc thu thập và xử lý dữ liệu từ nhiều nguồn khác nhau (ví dụ: logs từ máy chủ, dữ liệu từ ứng dụng di động).

- Publish/Subscribe: Giống như RabbitMQ, Kafka hoạt động theo mô hình phát hành và đăng ký. Các nhà sản xuất (producers) gửi thông điệp đến các chủ đề (topics), và người tiêu dùng (consumers) đăng ký để nhận thông điệp từ các chủ đề này.

- Durability and Scalability: Kafka được thiết kế để xử lý dữ liệu lớn và mở rộng dễ dàng. Nó có khả năng lưu trữ dữ liệu trong thời gian dài mà không làm giảm hiệu suất.

- Distributed Nature: Kafka hoạt động trên một cụm máy chủ, giúp tăng cường độ tin cậy và khả năng chịu lỗi. Các thông điệp được sao chép trên nhiều máy chủ để đảm bảo dữ liệu không bị mất khi có sự cố.

### RabbitMQ

- Publish: Một ứng dụng gửi thông điệp (message) đến RabbitMQ. Thông điệp này có thể chứa dữ liệu hoặc thông tin mà ứng dụng muốn truyền đi.

- Queue: RabbitMQ lưu trữ các thông điệp trong các hàng đợi. Hàng đợi đóng vai trò như một kênh chứa, giúp quản lý và lưu trữ thông điệp cho đến khi được xử lý.

- Subscribe: Các ứng dụng khác (consumers) đăng ký nhận thông điệp từ hàng đợi. Khi một thông điệp được gửi đến hàng đợi, RabbitMQ sẽ chuyển nó đến các ứng dụng đã đăng ký.

### Pulsar

- Publish/Subscribe: Pulsar sử dụng mô hình này, nơi các nhà sản xuất (producers) phát hành thông điệp đến các chủ đề (topics), và người tiêu dùng (consumers) đăng ký nhận thông điệp từ các chủ đề đó.

- Streaming Data: Pulsar mạnh mẽ trong việc xử lý dữ liệu dưới dạng luồng, làm cho nó phù hợp cho các ứng dụng cần xử lý dữ liệu thời gian thực như thu thập log, xử lý sự kiện, v.v.

- Scalability and High Reliability: Pulsar được thiết kế để mở rộng dễ dàng, hỗ trợ hàng triệu chủ đề và có khả năng chịu lỗi cao, đảm bảo độ tin cậy trong việc truyền thông điệp.

- Separation of Storage and Computation: Một trong những đặc điểm nổi bật của Pulsar là sự tách biệt giữa lưu trữ dữ liệu và xử lý luồng, giúp tối ưu hóa hiệu suất và linh hoạt trong việc quản lý dữ liệu.

- Multi-tenancy: Pulsar hỗ trợ đa tenancy, cho phép nhiều người dùng hoặc ứng dụng chia sẻ cùng một hệ thống một cách an toàn và cô lập.

### Azure Service Bus

- Messaging: Service Bus cho phép ứng dụng gửi và nhận tin nhắn. Điều này hữu ích trong việc trao đổi dữ liệu giữa các ứng dụng và dịch vụ khác nhau, đặc biệt là trong các hệ thống phức tạp hoặc phân tán.

- Queues and Topics: Service Bus cung cấp hàng đợi (queues) cho việc giao tiếp điểm-điểm (point-to-point) và chủ đề (topics) cho mô hình phát hành/đăng ký (publish/subscribe), giúp quản lý việc phân phối tin nhắn.

- Reliability and Transactions: Nó hỗ trợ giao dịch và bảo đảm tin nhắn không bị mất hoặc gửi trùng lặp, điều này quan trọng trong các giao dịch kinh doanh và ứng dụng quan trọng.

- Integration and Scalability: Dễ dàng tích hợp với các dịch vụ khác của Azure và có khả năng mở rộng để xử lý lượng lớn tin nhắn và giao dịch.

## Compare

### Kafka

- Mục đích chính: Xử lý luồng dữ liệu (stream processing) và hệ thống truyền thông điệp phân tán.

- Mạnh mẽ ở: Xử lý dữ liệu thời gian thực, lượng dữ liệu lớn, độ tin cậy và khả năng mở rộng.

- Ứng dụng: Thích hợp cho việc xây dựng hệ thống thu thập dữ liệu lớn, giám sát, và phân tích dữ liệu thời gian thực.

### RabbitMQ

- Mục đích chính: Truyền thông điệp hướng tin nhắn (message-oriented middleware).

- Mạnh mẽ ở: Linh hoạt, hỗ trợ nhiều giao thức, dễ sử dụng và triển khai.

- Ứng dụng: Thích hợp cho hệ thống cần tích hợp nhiều loại ứng dụng, xử lý giao dịch đơn giản và đảm bảo giao tiếp tin cậy.

### Pulsar:

- Mục đích chính: Hệ thống truyền thông điệp và xử lý luồng dữ liệu phân tán.

- Mạnh mẽ ở: Tách biệt giữa lưu trữ và xử lý, mở rộng linh hoạt, đa tenancy.

- Ứng dụng: Thích hợp cho các hệ thống cần xử lý lượng dữ liệu lớn, phức tạp và đa dạng, cũng như xử lý dữ liệu thời gian thực.

### Azure Service Bus

- Mục đích chính: Dịch vụ truyền thông điệp tích hợp đám mây.

- Mạnh mẽ ở: Tích hợp với các dịch vụ đám mây khác của Microsoft, bảo mật và đáng tin cậy.

- Ứng dụng: Thích hợp cho các giải pháp doanh nghiệp sử dụng các dịch vụ Azure, cần đảm bảo giao tiếp an toàn và quản lý tin nhắn phức tạp.