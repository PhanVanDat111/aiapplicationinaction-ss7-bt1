# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

## 1. Đáp án lựa chọn
**Đáp án: B**

---

## 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
Phương án B tối ưu nhất nhờ việc áp dụng chặt chẽ **4 cấu phần kỹ thuật của một Prompt sinh mã nguồn chuẩn** kết hợp với **Quy trình Dry-run CoT**:
1. **Đầu vào (Input):** Chỉ rõ chuỗi XML biểu diễn danh sách giao dịch gồm các trường `<id>`, `<amount>`, `<status>`.
2. **Đầu ra (Output):** Trả về đối tượng `List<TransactionDTO>` và định nghĩa rõ ràng kiểu dữ liệu `TransactionDTO` dưới dạng Java record (đúng chuẩn Java 17).
3. **Logic xử lý & Ràng buộc (Processing & Language):** 
   - Chỉ định rõ phiên bản ngôn ngữ: Java 17.
   - Giới hạn công nghệ: Sử dụng thư viện XML tích hợp sẵn (DOM hoặc SAX Parser) để tránh nhập các thư viện bên ngoài không mong muốn.
   - Các điều kiện biên kiểm duyệt rõ ràng: `amount` > 0, `id` không null/rỗng, nếu sai ném `InvalidTransactionException`.
   - Xử lý lỗi an toàn: Phải bắt `XMLStreamException` hoặc `ParserConfigurationException` để tránh sập ứng dụng khi XML bị hỏng định dạng.
4. **Quy trình Dry-run CoT:** Yêu cầu AI vẽ mã giả (pseudocode), sau đó chạy thử bằng tay với trường hợp XML thiếu thẻ đóng `</id>` trước khi xuất mã nguồn. Việc này giúp AI nhận diện trước các điểm dễ phát sinh lỗi cú pháp XML để đưa ra cấu trúc bắt lỗi chuẩn xác nhất.

---

## 3. Phân tích lý do loại trừ các phương án còn lại
- **Phương án A:** *"Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch và trả về danh sách TransactionDTO. Hãy bắt các lỗi dữ liệu."*
  - **Nhược điểm:** Thiếu hầu hết các cấu phần kỹ thuật quan trọng. Không nêu rõ cấu trúc XML đầu vào, không chỉ định phiên bản Java, không quy định kiểu DTO, và yêu cầu "bắt các lỗi dữ liệu" quá mơ hồ làm AI không thể biết cần ném ra ngoại lệ gì và khi nào.
- **Phương án C:** *"Hãy viết một class Java sử dụng Java Stream API song song và Spring XML Reader để đọc chuỗi XML giao dịch với hiệu năng cực cao, bỏ qua các dòng lỗi và lưu thẳng vào database."*
  - **Nhược điểm:** Phức tạp hóa công nghệ vô ích (dùng Spring XML Reader và Parallel Stream) cho một hàm parse cơ bản. Hơn nữa, việc "bỏ qua các dòng lỗi và lưu thẳng vào database" vi phạm nghiêm trọng yêu cầu nghiệp vụ là phải ném ra ngoại lệ `InvalidTransactionException` để cảnh báo hệ thống khi phát hiện giao dịch không hợp lệ.

---

## 4. Mã nguồn Java hoàn chỉnh do AI sinh ra dựa trên Prompt tối ưu

```java
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.Node;
import org.w3c.dom.NodeList;
import org.xml.sax.InputSource;

public class XmlTransactionParser {

    public static List<TransactionDTO> parseTransactions(String xmlContent) throws InvalidTransactionException {
        if (xmlContent == null || xmlContent.trim().isEmpty()) {
            throw new IllegalArgumentException("Dữ liệu XML đầu vào không được để trống");
        }

        List<TransactionDTO> transactions = new ArrayList<>();

        try {
            // Khởi tạo DocumentBuilder của DOM Parser mặc định trong Java
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            // Cấu hình an toàn để chống tấn công XML External Entity (XXE)
            factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
            DocumentBuilder builder = factory.newDocumentBuilder();
            
            // Parse chuỗi XML đầu vào
            Document doc = builder.parse(new InputSource(new StringReader(xmlContent)));
            doc.getDocumentElement().normalize();

            NodeList nodeList = doc.getElementsByTagName("transaction");

            for (int i = 0; i < nodeList.getLength(); i++) {
                Node node = nodeList.item(i);

                if (node.getNodeType() == Node.ELEMENT_NODE) {
                    Element element = (Element) node;

                    String id = getElementValue(element, "id");
                    String amountStr = getElementValue(element, "amount");
                    String status = getElementValue(element, "status");

                    // Ràng buộc 1: id không được null hoặc rỗng
                    if (id == null || id.trim().isEmpty()) {
                        throw new InvalidTransactionException("Giao dịch không hợp lệ: ID bị rỗng hoặc null");
                    }

                    // Ràng buộc 2: amount phải là số hợp lệ và lớn hơn 0
                    double amount;
                    try {
                        amount = Double.parseDouble(amountStr);
                    } catch (NumberFormatException e) {
                        throw new InvalidTransactionException("Giao dịch không hợp lệ: Định dạng số tiền amount sai");
                    }

                    if (amount <= 0) {
                        throw new InvalidTransactionException("Giao dịch không hợp lệ: Số tiền amount phải lớn hơn 0");
                    }

                    // Thêm vào danh sách kết quả sử dụng Java Record
                    transactions.add(new TransactionDTO(id, amount, status));
                }
            }

        } catch (Exception e) {
            // Bắt các lỗi XML hỏng định dạng (như thiếu thẻ đóng)
            throw new InvalidTransactionException("Lỗi cú pháp định dạng XML: " + e.getMessage(), e);
        }

        return transactions;
    }

    private static String getElementValue(Element parent, String tagName) {
        NodeList list = parent.getElementsByTagName(tagName);
        if (list != null && list.getLength() > 0) {
            Node node = list.item(0);
            if (node != null && node.getFirstChild() != null) {
                return node.getFirstChild().getNodeValue();
            }
        }
        return null;
    }
}
```

#### Định nghĩa Java Record TransactionDTO:
```java
public record TransactionDTO(String id, double amount, String status) {}
```

#### Định nghĩa ngoại lệ InvalidTransactionException:
```java
public class InvalidTransactionException extends Exception {
    public InvalidTransactionException(String message) {
        super(message);
    }
    public InvalidTransactionException(String message, Throwable cause) {
        super(message, cause);
    }
}
```
