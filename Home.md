# DESIGN PATTERN

## Explain

### MVC

MVC là viết tắt của "Model-View-Controller," và đó là một mẫu thiết kế phát triển phần mềm phổ biến và mạnh mẽ được sử dụng để tạo cấu trúc và quản lý các ứng dụng phức tạp. Mô hình này giúp tách biệt các thành phần của ứng dụng thành ba phần chính: Model, View, và Controller.

Dưới đây là giải thích chi tiết về mỗi thành phần trong mô hình MVC:
1. Model:
   - Model đại diện cho dữ liệu và logic của ứng dụng. Nó bao gồm các đối tượng dữ liệu, tương tác với cơ sở dữ liệu, và logic xử lý dữ liệu.
   - Model không biết gì về giao diện người dùng hoặc cách dữ liệu được hiển thị. Nó chỉ chịu trách nhiệm cho việc quản lý dữ liệu và cung cấp các phương thức để truy cập và cập nhật dữ liệu.
2. View:
   - View là phần của ứng dụng hiển thị dữ liệu cho người dùng. Nó có nhiệm vụ biểu diễn dữ liệu từ Model và hiển thị nó dưới dạng giao diện người dùng.
   - View không chứa logic kinh doanh hoặc dữ liệu của riêng nó. Nó chỉ hiển thị thông tin mà nó nhận được từ Model và tương tác với người dùng.
3. Controller:
   - Controller là phần trung gian trong quá trình giao tiếp giữa Model và View. Nó nhận các yêu cầu từ người dùng, xử lý yêu cầu đó và tương tác với Model để lấy dữ liệu cần thiết.
   - Controller sau đó chọn View thích hợp để hiển thị dữ liệu cho người dùng. Nó chịu trách nhiệm điều hướng và quản lý luồng làm việc của ứng dụng.

Lợi ích của mô hình MVC bao gồm:
- Tách biệt logic kinh doanh, giao diện người dùng và dữ liệu, giúp dễ dàng quản lý và bảo trì mã nguồn.
- Cho phép tái sử dụng thành phần dễ dàng. Ví dụ, có thể sử dụng cùng một Model với nhiều giao diện người dùng khác nhau.
- Độc lập phát triển: Các nhóm phát triển Model, View và Controller có thể làm việc độc lập với nhau.
MVC là một trong những mô hình thiết kế phát triển phần mềm phổ biến và mạnh mẽ, và nó được sử dụng trong nhiều ngôn ngữ lập trình và framework phát triển ứng dụng web.

### MVVM

MVVM là viết tắt của "Model-View-ViewModel," và đó là một mẫu thiết kế phát triển phần mềm được sử dụng phổ biến trong phát triển ứng dụng giao diện người dùng (UI), đặc biệt là trong việc phát triển ứng dụng di động và ứng dụng máy tính để bàn. MVVM chú trọng đến việc tách biệt dữ liệu, giao diện người dùng và logic điều khiển, tạo ra một cách hiệu quả để quản lý và phát triển ứng dụng.

Dưới đây là giải thích chi tiết về từng phần của mô hình MVVM:
1. Model:
   - Model trong MVVM tương tự như Model trong mô hình MVC. Nó đại diện cho dữ liệu và logic của ứng dụng, bao gồm cách lấy dữ liệu từ cơ sở dữ liệu hoặc các nguồn dữ liệu khác và cung cấp các phương thức để truy cập và cập nhật dữ liệu.
   - Model không biết gì về giao diện người dùng hoặc cách dữ liệu được hiển thị.
2. View:
   - View trong MVVM là phần hiển thị giao diện người dùng cho người dùng cuối. Nó chịu trách nhiệm về việc hiển thị dữ liệu từ ViewModel và tương tác với người dùng.
   - View trong MVVM thường được viết bằng ngôn ngữ đánh dấu (ví dụ: XML cho ứng dụng di động hoặc XAML cho ứng dụng máy tính để bàn).
3. ViewModel:
   - ViewModel là một lớp trung gian giữa Model và View. Nó chịu trách nhiệm lấy dữ liệu từ Model và biến đổi nó thành một định dạng phù hợp cho View. ViewModel cũng chứa logic điều khiển và xử lý sự kiện từ giao diện người dùng.
   - ViewModel thường chứa các thuộc tính dữ liệu (binding properties) mà View sử dụng để hiển thị dữ liệu và các lệnh (commands) để xử lý sự kiện từ người dùng.
MVVM giúp tạo ra sự tách biệt giữa logic ứng dụng và giao diện người dùng, giúp dễ dàng kiểm thử, bảo trì và mở rộng ứng dụng. Nó cũng cho phép tái sử dụng logic xử lý và hiển thị trong các phần khác nhau của ứng dụng hoặc trong các ứng dụng khác.

MVVM thường được sử dụng trong các framework phát triển ứng dụng giao diện người dùng như WPF (Windows Presentation Foundation), Xamarin, và Angular, và nó đã trở thành một mô hình thiết kế quan trọng trong phát triển ứng dụng di động và máy tính để bàn.

### CQRS

CQRS là viết tắt của "Command-Query Responsibility Segregation," và đó là một mô hình kiến trúc phần mềm sử dụng trong phát triển hệ thống thông tin và ứng dụng. Mô hình này tách biệt quá trình xử lý các lệnh (commands) từ quá trình truy vấn dữ liệu (queries). CQRS tập trung vào việc tối ưu hóa và đơn giản hóa việc đọc và ghi dữ liệu trong ứng dụng.

Dưới đây là một số khái niệm quan trọng liên quan đến CQRS:
1. Command (Lệnh): Là yêu cầu thay đổi dữ liệu hoặc thực hiện một hành động trên dữ liệu. Ví dụ, thêm một mục mới vào cơ sở dữ liệu hoặc cập nhật một bản ghi.
2. Query (Truy vấn): Là yêu cầu truy xuất dữ liệu từ hệ thống mà không thay đổi dữ liệu. Ví dụ, lấy thông tin từ cơ sở dữ liệu để hiển thị lên giao diện người dùng.
3. Responsibility Segregation (Tách biệt Trách nhiệm): CQRS tách biệt trách nhiệm của việc xử lý lệnh (command) và truy vấn (query). Một lớp hoặc thành phần trong ứng dụng chịu trách nhiệm xử lý lệnh và cập nhật dữ liệu, trong khi lớp hoặc thành phần khác chịu trách nhiệm xử lý truy vấn và đọc dữ liệu.
4. Event Sourcing: Một khái niệm phổ biến kết hợp với CQRS là "Event Sourcing." Event Sourcing là việc lưu trữ toàn bộ lịch sử các sự kiện (events) liên quan đến thay đổi dữ liệu, thay vì lưu trữ trạng thái hiện tại. Sự kiện này sau đó được sử dụng để xây dựng lại trạng thái hiện tại của dữ liệu khi cần.
5. Asynchronous Processing (Xử lý Bất đồng bộ): CQRS thường kết hợp với xử lý bất đồng bộ để tăng hiệu suất và mở rộng khả năng của ứng dụng. Các lệnh có thể được gửi và xử lý bất đồng bộ, cho phép ứng dụng phản hồi nhanh hơn đối với người dùng.

Lợi ích của CQRS bao gồm:
- Tối ưu hóa hiệu suất: CQRS cho phép tối ưu hóa việc đọc và ghi dữ liệu mà không cần phải lo lắng về sự xung đột giữa các hoạt động.
- Mở rộng khả năng: Bằng cách tách biệt việc xử lý lệnh và truy vấn, CQRS giúp ứng dụng dễ dàng mở rộng và tải tải đối với các yêu cầu khác nhau.
- Linh hoạt trong việc xử lý truy vấn: CQRS cho phép ứng dụng dựng lại dữ liệu truy vấn theo cách tốt nhất cho từng yêu cầu, giúp tối ưu hóa hiệu suất của truy vấn.

Tuy nhiên, CQRS cũng đặt ra một số thách thức, bao gồm phức tạp hóa mã nguồn và quản lý sự xung đột dữ liệu trong mô hình Event Sourcing. Do đó, việc áp dụng CQRS cần phải được xem xét kỹ lưỡng dựa trên yêu cầu cụ thể của ứng dụng.

### DDD

DDD là viết tắt của "Domain-Driven Design" (Thiết kế dựa trên miền). Đây là một phương pháp thiết kế phần mềm tập trung vào việc hiểu và mô hình hóa các vấn đề kinh doanh cốt lõi của một ứng dụng. DDD giúp tạo ra các mô hình phần mềm có khả năng phản ánh chính xác các quy trình kinh doanh và nhu cầu của một tổ chức hoặc miền ngữ cảnh cụ thể.

Dưới đây là một số khái niệm và nguyên tắc quan trọng trong DDD:
1. Miền (Domain): Miền là một phần của thế giới thực hoặc lĩnh vực kinh doanh mà ứng dụng đang xây dựng phục vụ. Miền bao gồm các thực thể (Entities), giá trị (Value Objects), các dịch vụ (Services), và các quy trình kinh doanh.
2. Entities (Thực thể): Là các đối tượng có thể xác định bằng một ID duy nhất và có thể thay đổi trạng thái trong thời gian. Ví dụ, một đối tượng "Khách hàng" có thể là một Entity vì có một ID duy nhất và có thể thay đổi thông tin.
3. Value Objects (Giá trị): Là các đối tượng không thay đổi sau khi được tạo ra và không cần có ID duy nhất. Ví dụ, một địa chỉ hoặc ngày tháng là các Value Objects.
4. Services (Dịch vụ): Là các thành phần chứa logic kinh doanh, thường không thuộc về bất kỳ Entity hoặc Value Object cụ thể nào. Các dịch vụ giúp thực hiện các hoạt động phức tạp và tích hợp các thành phần của hệ thống.
5. Aggregate Roots (Gốc tổng hợp): Là các Entity chủ đạo trong một nhóm liên quan các Entity và Value Objects. Gốc tổng hợp làm nhiệm vụ quản lý tính nhất quán của các thành phần trong nhóm.
6. Repositories (Kho): Là các thành phần giúp truy xuất và lưu trữ dữ liệu của các Aggregate Roots. Repository giúp ẩn đi chi tiết về cách lưu trữ dữ liệu.
7. Ubiquitous Language (Ngôn ngữ thường xuyên): Là việc sử dụng cùng một ngôn ngữ trong cả quá trình phân tích, thiết kế và triển khai. Điều này giúp đảm bảo rằng cả nhóm phát triển và người kinh doanh hiểu mô hình và các thành phần của nó.

DDD không chỉ là một phương pháp thiết kế, mà còn là một triết lý và cách tiếp cận cho việc phát triển ứng dụng phức tạp. Nó giúp tạo ra các mô hình phần mềm hiệu quả, dễ bảo trì và dễ mở rộng bằng cách đặt sự tập trung vào cốt lõi của ứng dụng, nắm bắt rõ các quy tắc kinh doanh, và sử dụng ngôn ngữ thường xuyên để đảm bảo sự hiểu biết chung trong toàn bộ dự án.

## Compare

### MVC vs MVVM

1. Tách biệt giữa View và Logic:
   - MVC: Trong MVC, View chịu trách nhiệm hiển thị giao diện người dùng và Controller chịu trách nhiệm về logic điều khiển. Logic kinh doanh thường nằm trong Controller.
   - MVVM: Trong MVVM, View chỉ chịu trách nhiệm hiển thị giao diện người dùng, còn ViewModel chứa logic điều khiển và xử lý dữ liệu. ViewModel tách biệt logic kinh doanh khỏi View.
2. Data Binding:
   - MVC: MVC không cung cấp cơ chế tự động để kết nối dữ liệu giữa Model và View. Thường cần có mã để cập nhật và đồng bộ hóa dữ liệu giữa các thành phần.
   - MVVM: MVVM thường sử dụng Data Binding để kết nối ViewModel và View. Điều này tức là khi dữ liệu trong ViewModel thay đổi, nó được tự động cập nhật trong View và ngược lại.
3. Tích hợp với Frameworks:
   - MVC: MVC thường được sử dụng trong các framework như ASP.NET MVC, Express.js, hoặc Spring MVC cho phát triển ứng dụng web.
   - MVVM: MVVM thường được sử dụng trong các framework phát triển ứng dụng giao diện người dùng như WPF, Xamarin, Angular, hoặc Vue.js.
4. Phù hợp với Loại Ứng Dụng:
   - MVC: MVC thích hợp cho phát triển ứng dụng web truyền thống và ứng dụng máy tính để bàn. Nó tách biệt logic điều khiển khỏi giao diện người dùng.
   - MVVM: MVVM thích hợp cho phát triển ứng dụng di động và ứng dụng giao diện người dùng phức tạp, nơi data binding và tách biệt logic kinh doanh từ View là quan trọng.
5. Testability (Khả năng kiểm thử):
   - MVC: MVC thường dễ kiểm thử bởi vì logic điều khiển có thể được kiểm thử độc lập.
   - MVVM: MVVM cũng dễ kiểm thử vì logic kinh doanh được đặt trong ViewModel, có thể kiểm thử mà không cần tới giao diện người dùng.
6. Sự Phức Tạp của Ứng Dụng:
   - MVC: MVC thường được sử dụng cho các ứng dụng có tính đơn giản hơn, ví dụ như trang web hoặc ứng dụng máy tính để bàn.
   - MVVM: MVVM thường được sử dụng cho các ứng dụng có độ phức tạp cao hơn, đặc biệt là ứng dụng di động và ứng dụng giao diện người dùng phức tạp.

### MVC vs CQRS

1. Mục tiêu chính:
   - MVC: Mục tiêu chính của MVC là tách biệt logic điều khiển (Controller) và giao diện người dùng (View) trong một ứng dụng. Nó không tập trung vào việc tách biệt trách nhiệm xử lý lệnh và truy vấn dữ liệu.
   - CQRS: Mục tiêu chính của CQRS là tách biệt việc xử lý lệnh (command) và truy vấn dữ liệu (query). Nó chia sẻ cơ sở dữ liệu cho cả hai mục đích, nhưng tách biệt cách dữ liệu được đọc và cách nó được cập nhật.
2. Lưu trữ dữ liệu:
   - MVC: MVC thường sử dụng cơ sở dữ liệu duy nhất cho cả việc đọc và ghi dữ liệu. Nó dựa vào mô hình trạng thái hiện tại để hiển thị dữ liệu trên giao diện người dùng.
   - CQRS: CQRS thường sử dụng cơ sở dữ liệu cho việc ghi dữ liệu (command) và lưu trữ sự kiện (events), trong khi việc đọc dữ liệu (query) có thể dựa trên sự kiện hoặc có thể được lưu trữ tách biệt.
3. Data Consistency (Tính nhất quán dữ liệu):
   - MVC: MVC đảm bảo tính nhất quán dữ liệu dựa trên mô hình trạng thái hiện tại của cơ sở dữ liệu.
   - CQRS: CQRS có thể đối mặt với thách thức về tính nhất quán dữ liệu do việc tách biệt đọc và ghi. Cần có các cơ chế để đảm bảo tính nhất quán, chẳng hạn như xử lý sự xung đột.
4. Hiệu suất và mở rộng:
   - MVC: MVC có thể phù hợp cho các ứng dụng đơn giản và truyền thống. Nó không đặt nặng vấn đề hiệu suất và mở rộng.
   - CQRS: CQRS thường được sử dụng trong các ứng dụng có độ phức tạp cao hơn hoặc đòi hỏi hiệu suất cao. Nó cho phép tối ưu hóa đọc và ghi dữ liệu riêng biệt để đạt được hiệu suất tốt hơn và mở rộng ứng dụng dễ dàng hơn.
6. Khả năng kiểm thử:
   - MVC: MVC dễ kiểm thử vì nó tách biệt logic điều khiển và giao diện người dùng.
   - CQRS: CQRS cũng dễ kiểm thử vì logic xử lý lệnh và truy vấn được tách biệt và có thể được kiểm thử độc lập.

### MVVM vs CQRS

1. Mục tiêu:
   - MVVM: MVVM tập trung vào việc tách biệt logic điều khiển (ViewModel) và giao diện người dùng (View). Mục tiêu chính là tạo ra giao diện người dùng thân thiện và tách biệt logic kinh doanh khỏi giao diện.
   - CQRS: CQRS tập trung vào tách biệt quá trình xử lý lệnh (commands) từ quá trình truy vấn dữ liệu (queries). Mục tiêu chính là tối ưu hóa việc đọc và ghi dữ liệu trong ứng dụng.
2. Dữ liệu và Trạng thái:
   - MVVM: MVVM sử dụng mô hình trạng thái hiện tại để hiển thị và quản lý dữ liệu. ViewModel chứa các thuộc tính dữ liệu và logic kết nối giữa Model và View.
   - CQRS: CQRS thường sử dụng mô hình Event Sourcing hoặc tách biệt trạng thái đọc và ghi. CQRS có thể sử dụng cơ sở dữ liệu cho việc ghi (commands) và cơ sở dữ liệu hoặc sự kiện (events) cho việc đọc (queries).
3. Phân tách trách nhiệm:
   - MVVM: MVVM tách biệt trách nhiệm giữa View (giao diện người dùng) và ViewModel (logic điều khiển). View chỉ cần hiển thị dữ liệu và kiểm soát sự kiện, trong khi ViewModel quản lý logic kinh doanh và tương tác với Model.
   - CQRS: CQRS tách biệt trách nhiệm giữa quá trình xử lý lệnh (commands) và truy vấn dữ liệu (queries). CQRS có thể sử dụng cơ sở dữ liệu khác nhau hoặc cơ chế xử lý khác nhau cho từng loại yêu cầu.
4. Hiệu suất và mở rộng:
   - MVVM: MVVM thường sử dụng mô hình trạng thái hiện tại và không tối ưu hóa việc đọc và ghi dữ liệu. Nó không đặt nặng vấn đề hiệu suất và mở rộng.
   - CQRS: CQRS thường sử dụng để tối ưu hóa đọc và ghi dữ liệu riêng biệt. Nó giúp đạt được hiệu suất tốt hơn và dễ dàng mở rộng ứng dụng.
5. Loại ứng dụng:
   - MVVM: MVVM thường được sử dụng trong phát triển ứng dụng di động và giao diện người dùng phức tạp, nơi tách biệt dữ liệu và giao diện quan trọng.
   - CQRS: CQRS thường được sử dụng trong các ứng dụng có độ phức tạp cao hơn hoặc đòi hỏi hiệu suất cao hơn.

### CQRS vs DDD

1. Mục tiêu chính:
   - CQRS: Mục tiêu chính của CQRS là tách biệt việc xử lý lệnh (commands) từ việc truy vấn dữ liệu (queries). CQRS giúp tối ưu hóa việc đọc và ghi dữ liệu bằng cách sử dụng cơ sở dữ liệu riêng cho từng mục đích và có thể kết hợp với Event Sourcing.
   - DDD: Mục tiêu chính của DDD là tạo ra mô hình phần mềm chính xác và hiểu được các vấn đề kinh doanh cốt lõi của ứng dụng. DDD tập trung vào việc mô hình hóa miền và tạo ra các Entity, Value Objects, và Aggregate Roots để biểu diễn dữ liệu và logic kinh doanh.
2. Data Modeling (Mô hình dữ liệu):
   - CQRS: CQRS thường không tập trung vào cách mô hình dữ liệu trong miền kinh doanh mà chủ yếu quan tâm đến cách lưu trữ và truy xuất dữ liệu một cách tối ưu cho mục đích đọc và ghi.
   - DDD: DDD chú trọng vào việc mô hình hóa dữ liệu kinh doanh và tạo ra các mô hình phần mềm (Entities, Value Objects) để phản ánh dữ liệu và logic kinh doanh.
3. Tính nhất quán dữ liệu:
   - CQRS: CQRS có thể đối mặt với thách thức về tính nhất quán dữ liệu do việc tách biệt đọc và ghi. Cần phải có các cơ chế để đảm bảo tính nhất quán dữ liệu, chẳng hạn như xử lý sự xung đột.
   - DDD: DDD giúp đảm bảo tính nhất quán dữ liệu trong phạm vi miền kinh doanh bằng cách sử dụng các Aggregate Roots để quản lý các thay đổi dữ liệu.
4. Phân tách trách nhiệm:
   - CQRS: CQRS tách biệt trách nhiệm giữa quá trình xử lý lệnh và truy vấn dữ liệu. Các lệnh và truy vấn có thể sử dụng các cơ sở dữ liệu và logic xử lý khác nhau.
   - DDD: DDD tách biệt trách nhiệm giữa logic kinh doanh và cơ sở dữ liệu bằng cách sử dụng Repository cho việc truy xuất và lưu trữ dữ liệu.
5. Linh hoạt và hiệu suất:
   - CQRS: CQRS giúp tối ưu hóa hiệu suất bằng cách cho phép xử lý đọc và ghi tách biệt, điều này đặc biệt hữu ích trong các ứng dụng đòi hỏi hiệu suất cao hoặc có yêu cầu đọc và ghi không cân bằng.
   - DDD: DDD giúp tạo ra mô hình phần mềm dễ bảo trì và mở rộng, tập trung vào việc hiểu và biểu diễn các quy trình kinh doanh.

###### CURD

CRUD là viết tắt của bốn từ tiếng Anh: Create, Read, Update và Delete. Nó là một thuật ngữ phổ biến trong lĩnh vực quản lý dữ liệu và là một tập hợp các thao tác cơ bản để tương tác với cơ sở dữ liệu hoặc hệ thống lưu trữ dữ liệu. Mỗi phần của CRUD đại diện cho một hoạt động cụ thể:
1. Create (Tạo): Thao tác này cho phép bạn tạo mới một bản ghi hoặc đối tượng dữ liệu trong cơ sở dữ liệu. Nó tương ứng với việc thêm dữ liệu mới vào hệ thống.
2. Read (Đọc): Thao tác này cho phép bạn truy xuất và đọc dữ liệu từ cơ sở dữ liệu hoặc hệ thống lưu trữ dữ liệu. Nó tương ứng với việc lấy thông tin từ hệ thống.
3. Update (Cập nhật): Thao tác này cho phép bạn cập nhật thông tin của một bản ghi hoặc đối tượng dữ liệu đã tồn tại trong cơ sở dữ liệu. Nó tương ứng với việc sửa đổi dữ liệu hiện có.
4. Delete (Xóa): Thao tác này cho phép bạn xóa một bản ghi hoặc đối tượng dữ liệu khỏi cơ sở dữ liệu hoặc hệ thống lưu trữ dữ liệu. Nó tương ứng với việc loại bỏ dữ liệu.

CRUD là một khái niệm quan trọng trong phát triển phần mềm và quản lý dữ liệu, và nó thường được sử dụng để mô tả các hoạt động cơ bản khi làm việc với dữ liệu trong các ứng dụng và hệ thống thông tin. Đây là những hoạt động cơ bản và quan trọng để thực hiện các chức năng quản lý dữ liệu trong ứng dụng.

###### CSRF

CSRF là viết tắt của "Cross-Site Request Forgery," nó là một cuộc tấn công bảo mật trong lĩnh vực phát triển web. Cuộc tấn công CSRF xảy ra khi một kẻ tấn công tạo ra một yêu cầu giả mạo hoặc độc hại đối với một trang web hoặc ứng dụng web mà người dùng đã được ủy quyền và sau đó thực hiện yêu cầu đó thông qua tài khoản của người dùng mà không họ biết hoặc không chấp nhận.

Cuộc tấn công CSRF thường đánh vào tính không xác định và tự động thực hiện các yêu cầu mà người dùng không cần phải tương tác trực tiếp. Điều này có thể dẫn đến các hậu quả nghiêm trọng, bao gồm:
1. Thay đổi dữ liệu không được ủy quyền: Kẻ tấn công có thể thực hiện các yêu cầu sửa đổi dữ liệu hoặc cài đặt thông tin không mong muốn trong tài khoản của người dùng.
2. Thực hiện các giao dịch không mong muốn: Kẻ tấn công có thể thực hiện các giao dịch tài chính hoặc thay đổi mật khẩu mà người dùng không muốn.
3. Xóa dữ liệu quan trọng: Kẻ tấn công có thể thực hiện các yêu cầu xóa dữ liệu quan trọng.

Để bảo vệ khỏi cuộc tấn công CSRF, các ứng dụng web cần thực hiện các biện pháp bảo mật như sử dụng token CSRF (CSRF token). Token này được tạo ra và gửi kèm với mỗi yêu cầu từ máy chủ đến trình duyệt của người dùng và sau đó được kiểm tra khi yêu cầu được gửi lại từ trình duyệt đến máy chủ. Nếu token không hợp lệ hoặc bị thiếu, yêu cầu sẽ bị từ chối.

Token CSRF là một phần quan trọng trong bảo vệ ứng dụng web khỏi cuộc tấn công CSRF và nên được triển khai chính xác để đảm bảo tính bảo mật của ứng dụng.

###### SSO

SSO là viết tắt của "Single Sign-On," nó là một phương pháp bảo mật cho phép người dùng đăng nhập vào một ứng dụng hoặc hệ thống và sau đó truy cập các ứng dụng hoặc dịch vụ khác mà không cần phải đăng nhập lại. SSO giúp người dùng tiết kiệm thời gian và tạo trải nghiệm đăng nhập dễ dàng hơn trong môi trường nhiều ứng dụng.

Các ứng dụng hoặc dịch vụ được tích hợp với hệ thống SSO chia sẻ thông tin đăng nhập và phiên làm việc của người dùng với nhau. Khi người dùng đăng nhập vào một ứng dụng, hệ thống SSO xác thực danh tính của họ và sau đó cấp cho họ một phiên làm việc (session). Khi họ truy cập ứng dụng hoặc dịch vụ khác, hệ thống SSO xác minh danh tính của họ mà không yêu cầu họ đăng nhập lại và cung cấp quyền truy cập.

Lợi ích chính của SSO bao gồm:
1. Tiết kiệm thời gian: Người dùng không cần phải nhớ và nhập thông tin đăng nhập cho mỗi ứng dụng riêng lẻ.
2. Quản lý an toàn: SSO giúp quản lý quyền truy cập và danh tính người dùng dễ dàng hơn và giảm nguy cơ lạm dụng thông tin đăng nhập.
3. Trải nghiệm người dùng tốt hơn: SSO cung cấp trải nghiệm đăng nhập và truy cập dễ dàng cho người dùng, tạo ra sự thuận tiện.
4. Kiểm soát đăng nhập: SSO cho phép kiểm soát đăng nhập người dùng từ một vị trí tập trung, điều này giúp theo dõi và kiểm soát đăng nhập và hoạt động của họ.

SSO có thể triển khai bằng cách sử dụng các giao thức và tiêu chuẩn như OAuth, OpenID Connect, SAML (Security Assertion Markup Language) và CAS (Central Authentication Service). Các hệ thống SSO phổ biến bao gồm Microsoft Azure AD, Okta, và Auth0, cũng như các giải pháp doanh nghiệp tùy chỉnh.

###### CORS

CORS là viết tắt của "Cross-Origin Resource Sharing" (Chia sẻ tài nguyên giữa các nguồn gốc khác nhau), và nó là một cơ chế trong web phát triển để cho phép tài nguyên (chẳng hạn như tệp tin, font chữ, hoặc dữ liệu JSON) được yêu cầu từ một trang web trang khác (origin) mà không vi phạm chính sách same-origin policy. Same-origin policy là một cơ chế an toàn trong trình duyệt ngăn chặn các trang web từ một nguồn (origin) truy cập tài nguyên trên một trang web khác có nguồn gốc khác nhau.

CORS làm cho các trình duyệt có khả năng kiểm tra quyền truy cập trước khi cho phép tài nguyên từ một trang web truy cập bởi một trang web khác. Nó hoạt động bằng cách thêm các tiêu đề HTTP chứa thông tin quyền truy cập trong các yêu cầu và phản hồi HTTP.

Các khái niệm quan trọng trong CORS bao gồm:

1. Origin: Origin là sự kết hợp của ba yếu tố: giao thức (http:// hoặc https://), tên miền và cổng. Ví dụ: [https://example.com:443](https://example.com/).

2. Same-Origin Policy: Chính sách same-origin ngăn chặn trang web tải tài nguyên từ một origin khác mà không có sự cho phép. Điều này ngăn chặn các cuộc tấn công giả mạo và bảo vệ dữ liệu người dùng.

3. Cross-Origin Request: Là các yêu cầu từ một origin khác so với trang web nguồn. Ví dụ, khi một trang web tải một hình ảnh từ một máy chủ ảnh khác.

4. CORS Headers: Đây là các tiêu đề HTTP, chẳng hạn như Origin, Access-Control-Allow-Origin, và Access-Control-Allow-Methods, được sử dụng để xác định và kiểm soát quyền truy cập tài nguyên từ các origin khác nhau.

Để cấu hình CORS, máy chủ phải được thiết lập để gửi các tiêu đề CORS phù hợp trong phản hồi HTTP. Trình duyệt sẽ xác định xem yêu cầu có quyền truy cập tài nguyên từ origin khác hay không dựa trên các tiêu đề này. CORS giúp các ứng dụng web có thể tương tác và truy cập tài nguyên từ nhiều nguồn gốc khác nhau mà không đặt nguy cơ bảo mật.