# Code Convention

- [**네이버 자바 스타일](https://naver.github.io/hackday-conventions-java/)을 기본 베이스로 한다.**

- 패키지는 도메인 → 레이어 순으로 분류한다.
- 정적 팩토리 메서드를 사용한다. (빌더 사용 x)
- DTO는 레코드 가능하면 레코드 사용하기.
- 매개변수 너무 많아지는 경우에만 아래와 같이 한다.
    
    ```java
    @RestController
    @RequestMapping("/api/test")
    @RequiredArgsConstructor
    public class TestController {
    
        @GetMapping("/testapi")
        public ResponseEntity<ApiResponse<TestResponse>> testApi(
    		    Long memberId,
    		    String name
    		) {
            return ResponseEntity.status(HttpStatus.OK).body(ApiResponse.ok(response));
        }
    }
    ```
    
- 코드가 두 줄 이상인 경우 return 하기 전에 공백을 준다.

- Controller → ResponseEntity<CustomDto>
    
    **⇒ ResponseEntity.status().body();**
    

- 예시 코드
    - Controller
        - `@RequiredArgsConstructor` 어노테이션 사용
        - 클래스 레벨의 공통 경로는 `@RequestMapping`으로 정의
        - return 형식은 아래와 같이 통일
            - `return ResponseEntity.status().body()`
        
        ```java
        @RestController
        @RequestMapping("/api/test")
        @RequiredArgsConstructor
        public class TestController {
        
            @GetMapping("/testapi")
            public ResponseEntity<ApiResponse<TestResponse>> testApi(Long memberId) {
                return ResponseEntity.status(HttpStatus.OK).body(ApiResponse.ok(response));
            }
        }
        ```
        
    - Service
        
        ```java
        @Service
        @RequiredArgsConstructor
        @Transactional(readOnly = true)
        public class TestService {
        
            private final TestRepository testRepository;
        
            @Transactional
            public Test createTest(Member member) {
                Test test = new Test(member);
                
                return orderRepository.save(order);
            }
        }
        ```
        
    - Repository
        - Query문을 작성할 때에는 `“”” “””` 사용
        
        ```java
        public interface TestRepository extends JpaRepository<Test, Long> {
            @Query("""
                    SELECT new TestCount(
                    p.test, COUNT(p))
                    FROM TestProduct p
                    GROUP BY p.test
                    """)
            List<TestCount> getTestCount();
        }
        ```
        
    - Dto
        - Dto 클래스명 규칙 : 동사 + 명사 + Request/Response  + Dto
        - 예시) CreateTestRequestDto
        - 매개변수명은 requestDto
        - 정적 팩토리 메서드 사용
        
        ```java
        public record CreateTestRequestDto (
                @NotBlank(message = "이름은 필수입니다.")
                String name,
        
                @Email(message = "이메일 양식에 맞지 않습니다.")
                String email,
        
                @NotBlank(message = "핸드폰 번호는 필수입니다.")
                @Pattern(regexp = "^\\d{2,3}-\\d{3,4}-\\d{4}$", message = "휴대폰 번호 양식에 맞지 않습니다.")
                String phoneNumber
        ) {
            public static TestDetail from(Test test) {
                return new TestDetail (
                        test.getId(),
                        test.getName(),
                        test.getEmail(),
                        test.getPhoneNumber(),
                        0L,
                        0L,
                        test.getStatus(),
                        test.getRegistrationDate()
                );
            }
        }
        ```
        
    - Entity
        
        ```java
        @Entity
        @Table(name = "orders")
        @Getter
        @NoArgsConstructor(access = AccessLevel.PROTECTED)
        public class Order extends BaseTimeEntity {
        
            @Id
            @GeneratedValue(strategy = GenerationType.IDENTITY)
            private Long id;
        
            @ManyToOne(fetch = FetchType.LAZY)
            @JoinColumn(name = "member_id", nullable = false)
            private Member member;
        
            @Column(name = "total_price", nullable = false, columnDefinition = "int UNSIGNED")
            private int totalPrice;
        
            @Enumerated(EnumType.STRING)
            @Column(nullable = false, length = 20)
            private OrderStatus status = OrderStatus.PENDING_PAYMENT;
        
            @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
            private List<OrderItem> orderItems = new ArrayList<>();
        }
        ```
        
    - Config
        
        ```java
        @Configuration
        @RequiredArgsConstructor
        public class PortOneConfig {
        
            private final PortOneProperties properties;
        
            @Bean
            public RestClient portOneRestClient() {
        		    ...
            }
        }
        ```
        
    - CustomException
        - ErrorCode는 API 정리 후 분류
        - 예시)
        - 1~50 인증/인가
        - 51~100 상품
        - 101~150 장바구니
        
        ```java
        @Getter
        public class BusinessException extends RuntimeException {
        
            private final ErrorCode errorCode;
        
            public BusinessException(ErrorCode errorCode) {
                super(errorCode.getMessage());
                this.errorCode = errorCode;
            }
        
            public BusinessException(ErrorCode errorCode, String message) {
                super(message);
                this.errorCode = errorCode;
            }
        }
        ```
        
        ```java
        @Getter
        @RequiredArgsConstructor
        public enum ErrorCode {
        
            // Common
            INVALID_INPUT(HttpStatus.BAD_REQUEST, "COMMON_001", "입력값이 올바르지 않습니다."),
            INTERNAL_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "COMMON_002", "서버 내부 오류가 발생했습니다.");
            
            private final HttpStatus status;
            private final String code;
            private final String message;
        }
        ```
        
    - CommonResponse
       ```java
       @Getter
       @JsonInclude(JsonInclude.Include.NON_NULL)
       public class ApiResponse<T> {

           private static final String SUCCESS_CODE = "SUCCESS";

           private final String code;
           private final String message;
           private final T data;

           private ApiResponse(String code, String message, T data) {
               this.code = code;
               this.message = message;
               this.data = data;
           }

           public static <T> ApiResponse<T> ok(T data) {
               return new ApiResponse<>(SUCCESS_CODE, null, data);
           }

           public static ApiResponse<Void> ok() {
               return new ApiResponse<>(SUCCESS_CODE, null, null);
           }

           public static ApiResponse<Void> error(ErrorCode errorCode) {
               return new ApiResponse<>(errorCode.getCode(), errorCode.getMessage(), null);
           }

           public static ApiResponse<Void> error(ErrorCode errorCode, String message) {
               return new ApiResponse<>(errorCode.getCode(), message, null);
           }

           public static ApiResponse<Void> error(String code, String message) {
               return new ApiResponse<>(code, message, null);
           }
       }
       ```