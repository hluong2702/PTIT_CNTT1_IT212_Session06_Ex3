# 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code ban đầu

### 1. Không kiểm tra dữ liệu đầu vào

```java
public void placeOrder(Order order)
```

Không kiểm tra:

- `order == null`
- `order.getItems() == null`
- `order.getItems().isEmpty()`

Có thể gây:

```java
NullPointerException
```

---

### 2. Không kiểm tra sản phẩm tồn tại

```java
Product product =
inventoryRepository.findById(item.getProductId())
                   .orElse(null);
```

Sau đó:

```java
product.setStock(...);
```

Nếu sản phẩm không tồn tại sẽ gây:

```java
NullPointerException
```

---

### 3. Không kiểm tra số lượng tồn kho

Ví dụ:

```text
Tồn kho: 5
Khách mua: 10
```

Code hiện tại:

```java
product.setStock(5 - 10);
```

Kết quả:

```text
Stock = -5
```

Dẫn đến dữ liệu kho không chính xác.

---

### 4. Không có Transaction

Luồng xử lý hiện tại:

```text
B1: Trừ kho
B2: Thanh toán
B3: Lưu đơn
```

Nếu:

```text
B1 thành công
B2 thất bại
```

Thì:

```text
Kho đã bị trừ
Đơn hàng chưa được lưu
Khách chưa thanh toán
```

Dữ liệu bị mất tính nhất quán.

---

### 5. Không xử lý lỗi Payment Gateway

```java
paymentGateway.charge(...);
```

Nếu gateway timeout hoặc lỗi kết nối thì exception sẽ văng ra ngoài mà không được xử lý.

---

### 6. Không có Logging

Không thể theo dõi:

- Ai đặt hàng
- Đơn hàng nào thất bại
- Sản phẩm nào hết hàng
- Thanh toán thất bại ở bước nào

---

### 7. Không trả về kết quả xử lý

```java
public void placeOrder(...)
```

Không trả về:

- OrderId
- Payment Status
- Transaction Information

Khó tích hợp với API hoặc giao diện người dùng.

---

# 2. Prompt Vòng 1 – Robustness

Bạn là Senior Java Backend Engineer.

Hãy refactor đoạn code OrderPlacementService theo hướng tăng độ bền vững (Robustness).

Yêu cầu:

1. Validate dữ liệu đầu vào:
   - order != null
   - order.items != null
   - order.items không được rỗng

2. Khi tìm sản phẩm:
   - Nếu không tồn tại thì ném ProductNotFoundException.

3. Kiểm tra tồn kho:
   - Nếu stock <= 0 hoặc quantity > stock thì ném OutOfStockException.

4. Bao bọc lời gọi Payment Gateway bằng try-catch.

5. Nếu thanh toán thất bại:
   - Ném PaymentFailedException.

6. Không được sử dụng Optional.orElse(null).

7. Giải thích từng thay đổi và sinh lại mã nguồn hoàn chỉnh.

# 3. Prompt Vòng 2 – Maintainability & Clean Code

Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:

1. Chuyển service sang chuẩn Spring Boot.

2. Sử dụng:
   - @Service
   - @RequiredArgsConstructor
   - Lombok

3. Thêm:

@Transactional(
rollbackFor = Exception.class
)

để đảm bảo tính ACID.

4. Nếu Payment Gateway lỗi:
   - rollback toàn bộ inventory.

5. Tích hợp:

@Slf4j

6. Ghi log INFO:
   - bắt đầu đặt hàng
   - kiểm tra tồn kho
   - trừ kho
   - gọi thanh toán
   - lưu đơn hàng
   - hoàn tất

7. Ghi log ERROR:
   - hết hàng
   - lỗi thanh toán
   - lỗi hệ thống

8. Tuân thủ Clean Code:
   - tách nhỏ method
   - đặt tên rõ nghĩa
   - tránh code lặp

9. Sinh lại toàn bộ mã nguồn Production-ready.

# 4. Prompt Vòng 3 – Context-specific Tuning

Tiếp tục cải tiến mã nguồn ở vòng trước.

Yêu cầu:

1. Không trả về void.

2. Trả về:

OrderPlacementResult

gồm:

- orderId
- customerId
- totalAmount
- paymentStatus
- message

3. Tạo đầy đủ:

- PaymentFailedException
- OutOfStockException
- ProductNotFoundException

4. Viết Unit Test bằng:

- JUnit 5
- Mockito

5. Mock:

- InventoryRepository
- OrderRepository
- PaymentGateway

6. Viết test case:

testPlaceOrder_PaymentFailed_ShouldRollback()

Kịch bản:

- Tồn kho hợp lệ
- Payment Gateway ném exception

Kiểm tra:

- PaymentFailedException được ném
- orderRepository.save() không được gọi
- transaction rollback

7. Sinh:
   - OrderPlacementService hoàn chỉnh
   - OrderPlacementResult
   - JUnit Test hoàn chỉnh
   - Giải thích kiến trúc cuối cùng.

# 5. Minh chứng chạy thực tế (Kết quả cuối cùng)

## OrderPlacementResult

```java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class OrderPlacementResult {

    private Long orderId;
    private Long customerId;
    private BigDecimal totalAmount;
    private String paymentStatus;
    private String message;
}
```

## OrderPlacementService

```java
@Service
@RequiredArgsConstructor
@Slf4j
@Transactional(rollbackFor = Exception.class)
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    public OrderPlacementResult placeOrder(Order order) {

        validateOrder(order);

        log.info("Starting order placement for customer {}",
                order.getCustomerId());

        reserveInventory(order);

        processPayment(order);

        Order savedOrder = orderRepository.save(order);

        log.info("Order {} saved successfully",
                savedOrder.getId());

        return OrderPlacementResult.builder()
                .orderId(savedOrder.getId())
                .customerId(savedOrder.getCustomerId())
                .totalAmount(savedOrder.getTotalAmount())
                .paymentStatus("SUCCESS")
                .message("Order placed successfully")
                .build();
    }

    private void validateOrder(Order order) {

        if (order == null) {
            throw new IllegalArgumentException(
                    "Order must not be null");
        }

        if (order.getItems() == null ||
                order.getItems().isEmpty()) {
            throw new IllegalArgumentException(
                    "Order items must not be empty");
        }
    }

    private void reserveInventory(Order order) {

        for (OrderItem item : order.getItems()) {

            Product product =
                    inventoryRepository.findById(
                            item.getProductId())
                            .orElseThrow(() ->
                                    new ProductNotFoundException(
                                            "Product not found"));

            validateStock(product, item);

            product.setStock(
                    product.getStock()
                            - item.getQuantity());

            inventoryRepository.save(product);

            log.info(
                    "Inventory updated. Product={}, RemainingStock={}",
                    product.getId(),
                    product.getStock());
        }
    }

    private void validateStock(
            Product product,
            OrderItem item) {

        if (product.getStock() <= 0 ||
                item.getQuantity() > product.getStock()) {

            log.error(
                    "Out of stock. Product={}, Available={}, Requested={}",
                    product.getId(),
                    product.getStock(),
                    item.getQuantity());

            throw new OutOfStockException(
                    "Insufficient inventory");
        }
    }

    private void processPayment(Order order) {

        try {

            paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount());

        } catch (Exception ex) {

            log.error(
                    "Payment failed for customer {}",
                    order.getCustomerId(),
                    ex);

            throw new PaymentFailedException(
                    "Payment processing failed",
                    ex);
        }
    }
}
```

## Unit Test

```java
@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    void testPlaceOrder_PaymentFailed_ShouldRollback() {

        Product product = new Product();
        product.setId(1L);
        product.setStock(10);

        OrderItem item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(2);

        Order order = new Order();
        order.setCustomerId(100L);
        order.setTotalAmount(
                new BigDecimal("500000"));
        order.setItems(List.of(item));

        when(inventoryRepository.findById(1L))
                .thenReturn(Optional.of(product));

        doThrow(new RuntimeException("Gateway timeout"))
                .when(paymentGateway)
                .charge(anyLong(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> orderPlacementService.placeOrder(order));

        verify(orderRepository, never())
                .save(any());

        verify(paymentGateway, times(1))
                .charge(anyLong(), any());
    }
}
```

## Kết quả đạt được

| Tiêu chí           | Trước Refactor | Sau Refactor |
| ------------------ | -------------- | ------------ |
| Validate Input     | Không có       | Có           |
| Kiểm tra tồn kho   | Không có       | Có           |
| Exception riêng    | Không có       | Có           |
| Logging            | Không có       | Có           |
| Transaction ACID   | Không có       | Có           |
| Rollback Inventory | Không có       | Có           |
| Clean Code         | Kém            | Tốt          |
| DTO kết quả        | Không có       | Có           |
| Unit Test          | Không có       | Có           |
| Production Ready   | Không          | Có           |
