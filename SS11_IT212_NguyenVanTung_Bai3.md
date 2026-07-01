Prompt *“Tìm lỗi và sửa code giúp tôi”* thất bại vì:

* Không cung cấp Business Rule nên AI không biết điều kiện đúng là `>= 500000`.  
* AI dễ tập trung tối ưu cú pháp thay vì kiểm tra logic nghiệp vụ.  
* Không có ngữ cảnh → khó phát hiện lỗi toán tử (`>` thay vì `>=`).

### 2\. Prompt mới :

Đóng vai Senior Java Developer \+ Business Analyst.

Nhiệm vụ:  
Phân tích đoạn code kiểm tra điều kiện Freeship và đối chiếu với luật nghiệp vụ.

Business Rule:  
\- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên (\>= 500000\) được miễn phí vận chuyển.

Yêu cầu:  
1\. Xác định xem code hiện tại có vi phạm nghiệp vụ không.  
2\. Chỉ rõ lỗi logic (nếu có).  
3\. Refactor lại code theo Clean Code.  
4\. Loại bỏ if-else dư thừa nhưng không thay đổi nghiệp vụ.  
5\. Giải thích ngắn gọn trước khi sinh code.

\[ĐOẠN CODE\]

### 3\. Kết quả Refactor

public class ShippingService {

   private static final double FREESHIP\_THRESHOLD \= 500\_000;

   public boolean isEligibleForFreeShip(Order order) {  
       if (order \== null) {  
           throw new IllegalArgumentException("Order cannot be null");  
       }

       return order.getTotalAmount() \>= FREESHIP\_THRESHOLD;  
   }  
}  
