# Bài 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

## 1. Phân tích lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn code ban đầu trông có vẻ "chạy được" ở điều kiện lý tưởng, nhưng lại chứa đầy lỗ hổng chí mạng nếu đưa lên môi trường Production (nhất là với hệ thống tài chính):

1. **Thiếu tính toàn vẹn dữ liệu (Không có Transaction):** 
   Hàm không được đánh dấu `@Transactional`. Nếu lệnh `accountRepository.save(from)` thành công nhưng đến lệnh `save(to)` lại xảy ra sự cố (đứt mạng, lỗi DB, crash server), người gửi sẽ bị trừ tiền nhưng người nhận không nhận được tiền. Dữ liệu bị sai lệch, vi phạm tính nguyên tử (Atomicity - một phần của nguyên lý ACID).
2. **Không Validate dữ liệu đầu vào (Lỗ hổng logic):** 
   Không có kiểm tra biến `amount`. Kẻ gian có thể truyền vào số tiền âm (ví dụ `amount = -1000`). Khi đó: người gửi `(- (-1000))` = được cộng tiền, người nhận `(+ (-1000))` = bị trừ tiền. Đây là lỗi cực kỳ nguy hiểm có thể phá hủy hệ thống ngân hàng.
3. **Lỗi NullPointerException (Xử lý Exception kém):**
   Việc dùng `.orElse(null)` sau đó gọi `from.getBalance()` ở những dòng dưới sẽ ngay lập tức gây ra lỗi `NullPointerException` (HTTP 500) nếu ID tài khoản không tồn tại. Hệ thống chết ngang mà không trả về được một lỗi logic cụ thể cho Client.
4. **Không kiểm tra số dư khả dụng:** 
   Không kiểm tra xem `from.getBalance() >= amount` hay không. Hậu quả là tài khoản của người gửi có thể bị trừ thủng, chuyển thành số âm.
5. **Thiếu Logging (Mất dấu vết Audit):** 
   Trong giao dịch ngân hàng, mọi luồng xử lý đều phải được ghi Log (ai chuyển, chuyển cho ai, bao nhiêu tiền, lúc nào, thành công hay thất bại) để phục vụ việc tra soát (tracing & audit) sau này. Đoạn code hoàn toàn không ghi nhận trạng thái.

---

## 2. Chuỗi Prompt Cải tiến đầu ra (3 Vòng)

### Vòng 1 (Robustness - Tăng tính mạnh mẽ)
> **Prompt 1:** 
> "Đoạn code Java xử lý chuyển tiền sau đây có quá nhiều rủi ro. Hãy giúp tôi viết lại nó bằng cách bổ sung các bước xác thực (validation) nghiêm ngặt sau:
> 1. Kiểm tra nếu `fromAccountId` hoặc `toAccountId` không tồn tại trong Database, hãy ném ra ngoại lệ `AccountNotFoundException`.
> 2. Kiểm tra nếu số tiền chuyển `amount <= 0`, ném ra ngoại lệ `InvalidAmountException`.
> 3. Kiểm tra nếu số dư tài khoản nguồn không đủ (`balance < amount`), ném ra ngoại lệ `InsufficientBalanceException`.
> 
> [Chèn đoạn code gốc vào đây]"

### Vòng 2 (Maintainability/Clean Code - Đảm bảo ACID & Dễ bảo trì)
> **Prompt 2:**
> "Rất tốt. Bây giờ hãy giúp tôi nâng cấp mã nguồn của bạn lên tiêu chuẩn Production của Spring Boot:
> 1. Đảm bảo tính nguyên tử (Atomicity) của cơ sở dữ liệu bằng cách đóng gói toàn bộ logic chuyển tiền vào một Transaction (gợi ý: sử dụng Annotation `@Transactional`).
> 2. Sử dụng thư viện Lombok (cụ thể là annotation `@Slf4j`) để thêm các dòng log chuyên nghiệp: log lại thời điểm bắt đầu giao dịch, log cảnh báo (warn/error) khi xảy ra lỗi như không đủ số dư hay số tiền không hợp lệ, và log thông tin khi hoàn tất giao dịch."

### Vòng 3 (Context-specific Tuning - Thiết kế Output chuẩn & Unit Test)
> **Prompt 3:**
> "Tuyệt vời! Ở bước cuối cùng, để hệ thống đồng bộ API tốt với phía Frontend và đảm bảo code hoạt động không sai sót:
> 1. Hãy sửa kiểu trả về của hàm `transfer` từ `void` sang một đối tượng `TransactionResult` bao gồm 3 trường: `transactionId` (chữ số UUID), `status` (chuỗi thành công/thất bại), và `message`.
> 2. Dùng framework JUnit 5 và Mockito để viết một Test Case kiểm thử riêng cho trường hợp: **Chuyển tiền thất bại do người gửi không đủ số dư**. Phải assert (kiểm chứng) được rằng `InsufficientBalanceException` đã thực sự được ném ra và hàm `accountRepository.save()` tuyệt đối KHÔNG được gọi bất kỳ lần nào."

---

## 3. Mã nguồn tối ưu do AI sinh ra (Java & JUnit Test)

Dựa trên chuỗi 3 Prompt tinh chỉnh liên tục, dưới đây là phiên bản mã nguồn cực kỳ an toàn do AI cung cấp:

### Mã nguồn Service đã tối ưu

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Slf4j
@Service
public class AccountService {

    private final AccountRepository accountRepository;

    public AccountService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {
        log.info("Bắt đầu giao dịch: Chuyển {} từ tài khoản {} sang {}", amount, fromAccountId, toAccountId);

        if (amount <= 0) {
            log.warn("Giao dịch bị từ chối: Số tiền chuyển không hợp lệ (amount = {})", amount);
            throw new InvalidAmountException("Số tiền chuyển phải lớn hơn 0");
        }

        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản nguồn: " + fromAccountId));
        
        Account to = accountRepository.findById(toAccountId)
                .orElseThrow(() -> new AccountNotFoundException("Không tìm thấy tài khoản đích: " + toAccountId));

        if (from.getBalance() < amount) {
            log.error("Giao dịch thất bại: Tài khoản {} không đủ số dư. (Hiện có: {})", fromAccountId, from.getBalance());
            throw new InsufficientBalanceException("Số dư không đủ để thực hiện giao dịch");
        }

        // Thực hiện logic trừ/cộng tiền an toàn
        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        String transactionId = UUID.randomUUID().toString();
        log.info("Giao dịch thành công: TransactionID [{}]", transactionId);

        return new TransactionResult(transactionId, "SUCCESS", "Chuyển tiền thành công");
    }
}
```

### Mã nguồn JUnit 5 Test Case (Kiểm chứng tính đúng đắn)

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    public void testTransfer_Fail_InsufficientBalance() {
        // Arrange: Chuẩn bị dữ liệu đầu vào (Given)
        Long fromId = 1L;
        Long toId = 2L;
        double amount = 5000.0;

        Account fromAccount = new Account(fromId, 1000.0); // Chỉ có 1000, nhưng muốn chuyển 5000
        Account toAccount = new Account(toId, 2000.0);

        // Giả lập (Mock) hành vi trả về của Database
        when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));

        // Act & Assert: Thực thi và Kiểm chứng (When/Then)
        InsufficientBalanceException exception = assertThrows(
            InsufficientBalanceException.class, 
            () -> accountService.transfer(fromId, toId, amount)
        );

        // Kiểm tra xem message lỗi có đúng chuẩn không
        assertEquals("Số dư không đủ để thực hiện giao dịch", exception.getMessage());

        // Verify: Đảm bảo rằng hàm save() của DB KHÔNG được gọi (Bảo vệ dữ liệu không bị trừ tiền oan)
        verify(accountRepository, never()).save(any(Account.class));
    }
}
```
