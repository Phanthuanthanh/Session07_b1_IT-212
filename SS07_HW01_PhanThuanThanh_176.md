# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

**Đáp án lựa chọn:** Phương án B

---

### 1. Phân tích chi tiết tại sao Phương án B là tối ưu nhất

Phương án B là một prompt xuất sắc, tuân thủ chặt chẽ nguyên tắc thiết kế prompt cho tác vụ lập trình (Code Generation) thông qua **cấu trúc 4 cấu phần kỹ thuật** và kỹ thuật **Suy luận theo các bước (CoT - Chain-of-Thought)**:

* **Đầu vào (Input):** Định nghĩa cực kỳ rõ ràng dữ liệu đầu vào là chuỗi XML chứa các thẻ `<id>`, `<amount>`, `<status>`. Việc cung cấp cấu trúc này giúp AI không phải tự bịa ra (hallucinate) các trường dữ liệu không tồn tại.
* **Đầu ra (Output):** Yêu cầu cụ thể trả về `List<TransactionDTO>` và định nghĩa luôn `TransactionDTO` là một Java 17 `record`. Điều này tận dụng tối đa cú pháp hiện đại và ngắn gọn của Java 17.
* **Xử lý logic & Ngôn ngữ (Processing & Language):** Chỉ định rõ việc sử dụng công cụ tích hợp sẵn (DOM/SAX) thay vì thư viện bên ngoài, đồng thời liệt kê chi tiết các điều kiện biên cần kiểm tra (amount > 0, id không null/rỗng) và các ngoại lệ cần ném ra (`InvalidTransactionException`).
* **Quy trình Dry-run CoT:** Đây là "vũ khí" mạnh nhất. Bằng cách ép AI không viết code ngay mà phải phác thảo thuật toán (Pseudocode) và chạy thử bằng tay (Dry-run) một ca lỗi cú pháp (thiếu thẻ đóng `</id>`), chúng ta buộc AI phải rà soát trước logic bắt lỗi `SAXParseException`. Điều này đảm bảo mã nguồn sinh ra có khả năng chống chịu lỗi (robust) cực cao.

---

### 2. Phân tích lý do loại trừ các phương án còn lại

* **Phương án A (Quá mơ hồ - Zero-shot):** Thiếu vắng hoàn toàn các cấu phần Input, Output, và logic kiểm duyệt. AI sẽ tự động sinh ra một hàm với cách parse XML lỏng lẻo, bỏ qua việc bắt lỗi các trường hợp giá trị âm hoặc rỗng. Nó cũng không định nghĩa cấu trúc của `TransactionDTO`, dẫn đến việc lập trình viên mất thêm thời gian để tự viết class này.
* **Phương án C (Lạm dụng công nghệ / Ảo giác yêu cầu):** Phương án này mắc lỗi định hướng sai (misdirection). Việc xử lý chuỗi XML đơn thuần không nhất thiết và không nên dùng "Java Stream API song song" vì việc parse XML mang tính tuần tự. Việc yêu cầu "bỏ qua các dòng lỗi và lưu thẳng vào database" vi phạm nghiêm trọng bối cảnh bài toán là phải bắt điều kiện biên và ném ra `InvalidTransactionException`. Hệ quả là AI sẽ sinh ra một đoạn code cồng kềnh, sai nghiệp vụ và tiềm ẩn lỗi dữ liệu trên Production.

---

### 3. Phản hồi do AI sinh ra dựa trên Prompt B

Dưới đây là phần mô phỏng kết quả đầu ra khi chạy Phương án B với AI:

#### Bước 1: Phác thảo thuật toán (Pseudocode)
```text
1. Khởi tạo danh sách kết quả transactionList.
2. Khởi tạo DocumentBuilderFactory và DocumentBuilder để phân tích chuỗi XML.
3. Parse chuỗi XML thành đối tượng Document. Bắt ngoại lệ ParserConfigurationException, SAXException, IOException.
4. Trích xuất danh sách các Node có tên "transaction" (hoặc duyệt các node con trực tiếp).
5. Vòng lặp qua từng Node giao dịch:
   a. Lấy giá trị của thẻ <id>, <amount>, <status>.
   b. Kiểm duyệt dữ liệu:
      - Nếu id là null hoặc rỗng -> Ném InvalidTransactionException.
      - Nếu amount <= 0 -> Ném InvalidTransactionException.
   c. Tạo đối tượng TransactionDTO.
   d. Thêm vào transactionList.
6. Trả về transactionList.

- Ca dữ liệu mẫu:
  <transactions>
      <transaction>
          <id>TXN001<amount>1000.5</amount>
          <status>SUCCESS</status>
      </transaction>
  </transactions>
- Phân tích: Khi luồng phân tích cú pháp của DocumentBuilder đọc đến phần `<id>TXN001<amount>`, nó sẽ mong đợi một thẻ đóng `</id>`. Do không tìm thấy, bộ phân tích cú pháp (SAX Parser bên dưới DOM) sẽ lập tức văng ra ngoại lệ `SAXParseException` (thuộc họ `SAXException`).
- Cách code bắt lỗi: Luồng thực thi sẽ nhảy vào khối `catch (SAXException e)` đã được chuẩn bị sẵn, sau đó gói ngoại lệ này lại và ném ra một thông báo rõ ràng cho hệ thống biết rằng chuỗi XML đầu vào bị sai định dạng chuẩn, ngăn chặn việc xử lý dữ liệu rác.

import org.w3c.dom.*;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;
import javax.xml.parsers.*;
import java.io.StringReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

// Định nghĩa DTO bằng Record (Java 14+)
record TransactionDTO(String id, double amount, String status) {}

// Custom Exception
class InvalidTransactionException extends RuntimeException {
    public InvalidTransactionException(String message) {
        super(message);
    }
    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class TransactionSyncService {

    public List<TransactionDTO> parseTransactions(String xmlData) {
        List<TransactionDTO> transactionList = new ArrayList<>();

        if (xmlData == null || xmlData.isBlank()) {
            throw new InvalidTransactionException("Chuỗi XML đầu vào không được rỗng.");
        }

        try {
            // Khởi tạo XML Parser an toàn
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            // Vô hiệu hóa DTD để chống tấn công XXE (XML External Entity)
            factory.setFeature("[http://apache.org/xml/features/disallow-doctype-decl](http://apache.org/xml/features/disallow-doctype-decl)", true); 
            DocumentBuilder builder = factory.newDocumentBuilder();
            
            Document document = builder.parse(new InputSource(new StringReader(xmlData)));
            document.getDocumentElement().normalize();

            // Lấy danh sách các giao dịch (Giả sử thẻ cha là <transaction>)
            NodeList nodeList = document.getElementsByTagName("transaction");

            for (int i = 0; i < nodeList.getLength(); i++) {
                Node node = nodeList.item(i);

                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;

                    String id = getTagValue("id", element);
                    String amountStr = getTagValue("amount", element);
                    String status = getTagValue("status", element);

                    // Kiểm duyệt điều kiện biên
                    if (id == null || id.trim().isEmpty()) {
                        throw new InvalidTransactionException("Mã giao dịch (id) không được để trống tại index: " + i);
                    }

                    double amount;
                    try {
                        amount = Double.parseDouble(amountStr != null ? amountStr : "0");
                    } catch (NumberFormatException e) {
                        throw new InvalidTransactionException("Định dạng số tiền không hợp lệ cho giao dịch ID: " + id);
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException("Số tiền giao dịch phải lớn hơn 0 cho giao dịch ID: " + id);
                    }

                    // Ánh xạ thành đối tượng Record
                    transactionList.add(new TransactionDTO(id, amount, status));
                }
            }

        } catch (ParserConfigurationException | SAXException | IOException e) {
            // Bắt triệt để các lỗi liên quan đến phân tích cú pháp XML (bao gồm lỗi thiếu thẻ đóng)
            throw new InvalidTransactionException("Lỗi phân tích cú pháp XML: " + e.getMessage(), e);
        }

        return transactionList;
    }

    // Hàm tiện ích để đọc giá trị text bên trong thẻ XML
    private String getTagValue(String tag, Element element) {
        NodeList nodeList = element.getElementsByTagName(tag);
        if (nodeList != null && nodeList.getLength() > 0) {
            Node node = nodeList.item(0).getChildNodes().item(0);
            return node != null ? node.getNodeValue() : null;
        }
        return null;
    }
}