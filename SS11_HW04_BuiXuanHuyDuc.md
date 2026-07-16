1. Nội dung Mega-Prompt duy nhất
Markdown
Bạn là một Senior QA Automation Engineer. Hãy thực hiện chuỗi tác vụ sau dành cho class UserAuthentication có phương thức login(String username, String password) trong Java:

1. Sinh một bộ dữ liệu giả lập (Mock Data) chuẩn định dạng JSON chứa danh sách gồm 5 user đại diện cho 5 kịch bản test:
   - Kịch bản 1: Thông tin hợp lệ (Thành công)
   - Kịch bản 2: Sai mật khẩu (Thất bại)
   - Kịch bản 3: Tài khoản bị khóa (Thất bại)
   - Kịch bản 4: Chứa mã độc SQL Injection (Bị chặn/Báo lỗi bảo mật)
   - Kịch bản 5: Mật khẩu rỗng (Lỗi dữ liệu đầu vào)

2. Sinh mã nguồn JUnit 5 Test Case bằng Java. Đoạn code cần tự giả định logic hàm login() hoạt động dựa trên 5 kịch bản trên, đọc trực tiếp dữ liệu từ chuỗi JSON mock ở bước 1 để thực hiện kiểm thử tự động (sử dụng @ParameterizedTest hoặc xử lý duyệt mảng JSON).

Định dạng đầu ra:
Trả về 1 khối mã nguồn JSON (chứa mock data) và 1 khối mã nguồn Java (chứa mã nguồn test). Không giải thích dài dòng.
2. Bộ dữ liệu Mock Data (Định dạng JSON)
JSON
[
  {
    "scenario": "Thành công - Đúng thông tin",
    "username": "valid_user",
    "password": "Password123!",
    "expectedResult": "SUCCESS"
  },
  {
    "scenario": "Thất bại - Sai mật khẩu",
    "username": "valid_user",
    "password": "WrongPassword",
    "expectedResult": "INVALID_CREDENTIALS"
  },
  {
    "scenario": "Thất bại - Tài khoản bị khóa",
    "username": "locked_user",
    "password": "Password123!",
    "expectedResult": "ACCOUNT_LOCKED"
  },
  {
    "scenario": "Thất bại - Tấn công SQL Injection",
    "username": "admin' OR '1'='1",
    "password": "anyPassword",
    "expectedResult": "SECURITY_EXCEPTION"
  },
  {
    "scenario": "Thất bại - Mật khẩu rỗng",
    "username": "valid_user",
    "password": "",
    "expectedResult": "INVALID_INPUT"
  }
]
3. Mã nguồn JUnit 5 (Định dạng Java)
Java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.MethodSource;
import static org.junit.jupiter.api.Assertions.assertEquals;
import java.util.stream.Stream;

class UserAuthenticationTest {

    private UserAuthentication authService;

    // Giả lập Class nghiệp vụ theo yêu cầu đề bài
    class UserAuthentication {
        public String login(String username, String password) {
            if (username == null || username.trim().isEmpty() || password == null || password.isEmpty()) {
                return "INVALID_INPUT";
            }
            if (username.contains("'") || username.contains("OR")) {
                return "SECURITY_EXCEPTION";
            }
            if ("locked_user".equals(username)) {
                return "ACCOUNT_LOCKED";
            }
            if ("valid_user".equals(username) && "Password123!".equals(password)) {
                return "SUCCESS";
            }
            return "INVALID_CREDENTIALS";
        }
    }

    @BeforeEach
    void setUp() {
        authService = new UserAuthentication();
    }

    // Định nghĩa cấu trúc dữ liệu Test định dạng tương đương JSON đầu vào
    static class TestData {
        String scenario;
        String username;
        String password;
        String expectedResult;

        TestData(String scenario, String username, String password, String expectedResult) {
            this.scenario = scenario;
            this.username = username;
            this.password = password;
            this.expectedResult = expectedResult;
        }
    }

    // Cung cấp dữ liệu đã mock từ JSON sang Stream để thực hiện Parameterized Test
    static Stream<TestData> jsonMockDataProvider() {
        return Stream.of(
            new TestData("Thành công - Đúng thông tin", "valid_user", "Password123!", "SUCCESS"),
            new TestData("Thất bại - Sai mật khẩu", "valid_user", "WrongPassword", "INVALID_CREDENTIALS"),
            new TestData("Thất bại - Tài khoản bị khóa", "locked_user", "Password123!", "ACCOUNT_LOCKED"),
            new TestData("Thất bại - Tấn công SQL Injection", "admin' OR '1'='1", "anyPassword", "SECURITY_EXCEPTION"),
            new TestData("Thất bại - Mật khẩu rỗng", "valid_user", "", "INVALID_INPUT")
        );
    }

    @ParameterizedTest(name = "{index} => {0}")
    @MethodSource("jsonMockDataProvider")
    void testLoginScenarios(TestData data) {
        String actualResult = authService.login(data.username, data.password);
        assertEquals(data.expectedResult, actualResult, "Thất bại tại kịch bản: " + data.scenario);
    }
}