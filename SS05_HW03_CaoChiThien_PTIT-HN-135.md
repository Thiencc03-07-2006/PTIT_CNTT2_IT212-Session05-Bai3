# 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

## A. Thiếu Validation dữ liệu đầu vào

### Không kiểm tra tài khoản tồn tại

```java
Account from = accountRepository.findById(fromAccountId).orElse(null);
Account to = accountRepository.findById(toAccountId).orElse(null);
```

Nếu một tài khoản không tồn tại:

```java
from.setBalance(...)
```

sẽ gây:

```text
NullPointerException
```

---

### Không kiểm tra số tiền chuyển

Code hiện tại cho phép:

```java
transfer(1L, 2L, -1000);
```

Kết quả:

```java
from.balance = from.balance + 1000
to.balance   = to.balance - 1000
```

⇒ Logic nghiệp vụ bị đảo ngược.

---

### Không kiểm tra số dư

Ví dụ:

```text
Tài khoản A: 1.000.000
Chuyển:      5.000.000
```

Sau khi thực hiện:

```text
A = -4.000.000
```

Hệ thống cho phép số dư âm ngoài ý muốn.

---

## B. Không có Transaction (ACID Violation)

Đây là lỗi nghiêm trọng nhất.

Hiện tại:

```java
accountRepository.save(from);
accountRepository.save(to);
```

Giả sử:

```text
save(from) thành công
save(to) thất bại
```

Kết quả:

```text
Tiền bị trừ ở A
Tiền chưa cộng ở B
```

Tiền "biến mất".

Vi phạm:

* Atomicity
* Consistency

Trong hệ thống ngân hàng đây là lỗi mức Production Critical.

---

## C. Không xử lý Exception

Hiện tại:

```java
public void transfer(...)
```

không có:

```java
try-catch
```

hoặc

```java
Custom Exception
```

Nên:

* Khó xác định nguyên nhân lỗi
* API chỉ trả 500 Internal Server Error
* Không phân biệt lỗi nghiệp vụ và lỗi hệ thống

---

## D. Không Logging

Không có log:

```java
logger.info(...)
logger.error(...)
```

Hậu quả:

* Không audit được giao dịch
* Không truy vết khi khách hàng khiếu nại
* Khó điều tra Production Incident

---

## E. Dùng double cho tiền tệ

```java
double amount
```

là lựa chọn nguy hiểm.

Ví dụ:

```java
0.1 + 0.2
```

cho kết quả:

```text
0.30000000000000004
```

Trong hệ thống tài chính nên dùng:

```java
BigDecimal
```

---

# 2. Chuỗi Prompt cải tiến qua 3 vòng

## Vòng 1 — Robustness

Bạn là Senior Java Developer.

Hãy refactor đoạn code chuyển tiền giữa hai tài khoản.

Yêu cầu:

1. Kiểm tra tài khoản nguồn và đích phải tồn tại.
2. Kiểm tra số tiền chuyển > 0.
3. Kiểm tra tài khoản nguồn đủ số dư.
4. Không sử dụng NullPointerException.
5. Tạo các Custom Exception riêng:

   * AccountNotFoundException
   * InvalidTransferAmountException
   * InsufficientBalanceException
6. Sử dụng BigDecimal thay cho double.
7. Giải thích ngắn gọn các thay đổi trước khi sinh code.

---

## Vòng 2 — Maintainability & Clean Code

Tiếp tục cải tiến đoạn code ở vòng trước.

Yêu cầu:

1. Chuyển sang Spring Boot Service hoàn chỉnh.
2. Bổ sung @Transactional để đảm bảo tính Atomicity của giao dịch.
3. Sử dụng Lombok:

   * @RequiredArgsConstructor
   * @Slf4j
4. Ghi log:

   * Bắt đầu giao dịch
   * Giao dịch thành công
   * Giao dịch thất bại
5. Áp dụng Clean Code:

   * Hàm ngắn gọn
   * Tách validation thành method riêng
   * Tên biến rõ nghĩa
6. Giải thích tại sao @Transactional giải quyết được lỗi mất tiền khi save một bên thất bại.

---

## Vòng 3 — Context-specific Tuning

Tiếp tục cải tiến đoạn code ở vòng trước.

Yêu cầu:

1. Không trả về void.
2. Thiết kế DTO TransactionResult gồm:

   * transactionId
   * fromAccountId
   * toAccountId
   * amount
   * status
   * timestamp
3. Service phải trả về TransactionResult khi thành công.
4. Viết JUnit 5 + Mockito test case cho tình huống:

   * tài khoản nguồn không đủ số dư
   * mong đợi ném InsufficientBalanceException
5. Giải thích cách test này giúp tránh regression bug trong tương lai.

---

# 3. Mã nguồn Java tối ưu sau 3 vòng cải tiến

```java
package com.bank.service;

import com.bank.dto.TransactionResult;
import com.bank.entity.Account;
import com.bank.exception.AccountNotFoundException;
import com.bank.exception.InsufficientBalanceException;
import com.bank.exception.InvalidTransferAmountException;
import com.bank.repository.AccountRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.UUID;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {

        log.info(
                "Transfer started. from={}, to={}, amount={}",
                fromAccountId,
                toAccountId,
                amount
        );

        validateAmount(amount);

        Account fromAccount = findAccount(fromAccountId);
        Account toAccount = findAccount(toAccountId);

        validateBalance(fromAccount, amount);

        fromAccount.setBalance(
                fromAccount.getBalance().subtract(amount));

        toAccount.setBalance(
                toAccount.getBalance().add(amount));

        accountRepository.save(fromAccount);
        accountRepository.save(toAccount);

        log.info(
                "Transfer success. from={}, to={}, amount={}",
                fromAccountId,
                toAccountId,
                amount
        );

        return TransactionResult.builder()
                .transactionId(UUID.randomUUID().toString())
                .fromAccountId(fromAccountId)
                .toAccountId(toAccountId)
                .amount(amount)
                .status("SUCCESS")
                .timestamp(LocalDateTime.now())
                .build();
    }

    private Account findAccount(Long accountId) {
        return accountRepository.findById(accountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(
                                "Account not found: " + accountId));
    }

    private void validateAmount(BigDecimal amount) {

        if (amount == null ||
                amount.compareTo(BigDecimal.ZERO) <= 0) {

            throw new InvalidTransferAmountException(
                    "Transfer amount must be greater than zero");
        }
    }

    private void validateBalance(
            Account account,
            BigDecimal amount) {

        if (account.getBalance().compareTo(amount) < 0) {

            throw new InsufficientBalanceException(
                    "Insufficient balance");
        }
    }
}
```

## DTO TransactionResult

```java
package com.bank.dto;

import lombok.Builder;
import lombok.Data;

import java.math.BigDecimal;
import java.time.LocalDateTime;

@Data
@Builder
public class TransactionResult {

    private String transactionId;

    private Long fromAccountId;

    private Long toAccountId;

    private BigDecimal amount;

    private String status;

    private LocalDateTime timestamp;
}
```

## JUnit 5 + Mockito Test

```java
package com.bank.service;

import com.bank.entity.Account;
import com.bank.exception.InsufficientBalanceException;
import com.bank.repository.AccountRepository;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void shouldThrowExceptionWhenBalanceIsInsufficient() {

        Account fromAccount = new Account();
        fromAccount.setId(1L);
        fromAccount.setBalance(
                new BigDecimal("1000"));

        Account toAccount = new Account();
        toAccount.setId(2L);
        toAccount.setBalance(
                new BigDecimal("500"));

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(fromAccount));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(toAccount));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L,
                        2L,
                        new BigDecimal("5000"))
        );
    }
}
```

### Giá trị của bản tối ưu

So với phiên bản ban đầu, phiên bản mới đã đáp ứng các yêu cầu quan trọng của hệ thống ngân hàng:

* Có validation đầy đủ.
* Không còn NullPointerException tiềm ẩn.
* Dùng `BigDecimal` thay cho `double`.
* Có `Custom Exception` rõ ràng.
* Có `@Transactional` đảm bảo ACID và Atomicity.
* Có logging phục vụ audit và troubleshooting.
* Trả về `TransactionResult` thay vì `void`.
* Có unit test chống regression khi thay đổi mã nguồn trong tương lai.
