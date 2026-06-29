## **Prompt tối ưu:**

Vai trò: Act as a System Analyst chuyên về phân tích yêu cầu phần mềm.

Mục tiêu: Sinh ra tài liệu Functional Requirements cho module Authentication của dự án Shop AI, đảm bảo đầy đủ logic nghiệp vụ và xử lý triệt để các trường hợp ngoại lệ.

Ngữ cảnh: Hệ thống Shop AI sử dụng chuẩn bảo mật JWT (JSON Web Token) kết hợp RBAC (Role-Based Access Control). Module Authentication bao gồm chức năng đăng nhập, cấp phát token, và kiểm tra phân quyền người dùng.

Ràng buộc: 

\- Phải đặc tả rõ cách hệ thống xử lý 3 trường hợp ngoại lệ:

1\. Người dùng nhập sai mật khẩu quá 5 lần.

2\. Token JWT hết hạn trong lúc phiên làm việc đang diễn ra.

3\. Tài khoản người dùng ở trạng thái khóa (Inactive) nhưng cố tình thực hiện đăng nhập.

\- Tài liệu phải có cấu trúc chuẩn Functional Requirements, không được bỏ sót edge cases.

\- Ngôn ngữ trình bày: tiếng Việt, rõ ràng, súc tích, theo phong cách tài liệu SRS.

Định dạng: Xuất bản tài liệu Functional Requirements với các mục:  

1\. Mô tả tổng quan chức năng  

2\. Các yêu cầu chức năng chính (Functional Requirements)  

3\. Các trường hợp ngoại lệ (Exception Handling)  

4\. Ràng buộc bảo mật và phân quyền

**AI trả lời:**

# **Functional Requirements (FR)**

## **Module: Authentication**

### **Dự án: Shop AI**

---

# **1\. Mô tả tổng quan chức năng**

## **1.1 Mục đích**

Module Authentication chịu trách nhiệm xác thực danh tính người dùng và kiểm soát quyền truy cập vào hệ thống Shop AI thông qua cơ chế JWT (JSON Web Token) kết hợp RBAC (Role-Based Access Control).

Module đảm bảo:

* Chỉ người dùng hợp lệ được phép truy cập hệ thống.  
* Phân quyền theo vai trò của người dùng.  
* Bảo vệ API khỏi truy cập trái phép.  
* Đảm bảo tính toàn vẹn và bảo mật của phiên đăng nhập.

---

## **1.2 Phạm vi chức năng**

Module Authentication bao gồm:

* Đăng nhập người dùng.  
* Kiểm tra thông tin xác thực.  
* Sinh Access Token và Refresh Token.  
* Xác thực JWT.  
* Gia hạn Access Token bằng Refresh Token.  
* Thu hồi Token (Logout).  
* Kiểm tra quyền truy cập theo Role.  
* Xử lý các tình huống bất thường liên quan đến xác thực.

---

# **2\. Các yêu cầu chức năng chính (Functional Requirements)**

## **FR-01. Đăng nhập (Login)**

### **Mô tả**

Cho phép người dùng đăng nhập bằng Email/Username và Password.

### **Luồng xử lý**

1. Người dùng nhập Email/Username và Password.  
2. Hệ thống kiểm tra:  
   * Người dùng có tồn tại.  
   * Tài khoản còn hoạt động.  
   * Password đúng.  
3. Nếu hợp lệ:  
   * Sinh Access Token.  
   * Sinh Refresh Token.  
   * Ghi nhận thời gian đăng nhập.  
   * Reset số lần nhập sai mật khẩu.  
4. Trả về thông tin người dùng và Token.

### **Input**

* Email hoặc Username  
* Password

### **Output**

* Access Token  
* Refresh Token  
* User ID  
* Username  
* Role  
* Thời gian hết hạn Token

---

## **FR-02. Sinh JWT**

### **Mô tả**

Sau khi xác thực thành công, hệ thống sinh JWT.

### **Access Token chứa**

* User ID  
* Username  
* Role  
* Issued Time  
* Expiration Time  
* JWT ID (JTI)

### **Refresh Token chứa**

* User ID  
* Token ID  
* Expiration Time

### **Quy tắc**

* Access Token có thời hạn ngắn.  
* Refresh Token có thời hạn dài hơn.  
* Refresh Token được lưu để phục vụ việc thu hồi hoặc xoay vòng (rotation).

---

## **FR-03. Xác thực JWT**

### **Mô tả**

Mọi API được bảo vệ phải xác thực JWT trước khi xử lý nghiệp vụ.

### **Hệ thống kiểm tra**

* Token tồn tại.  
* Định dạng hợp lệ.  
* Chữ ký số hợp lệ.  
* Chưa hết hạn.  
* Chưa bị thu hồi.  
* Người dùng còn hoạt động.  
* Token thuộc đúng người dùng.

### **Kết quả**

Nếu hợp lệ:

* Cho phép truy cập.

Nếu không hợp lệ:

* Trả về HTTP 401 Unauthorized.

---

## **FR-04. Refresh Access Token**

### **Mô tả**

Cho phép người dùng lấy Access Token mới khi Access Token hết hạn.

### **Điều kiện**

* Refresh Token hợp lệ.  
* Chưa hết hạn.  
* Chưa bị thu hồi.  
* Thuộc đúng người dùng.  
* Người dùng còn hoạt động.

### **Kết quả**

* Sinh Access Token mới.  
* Thu hồi Refresh Token cũ (rotation).  
* Sinh Refresh Token mới.  
* Cập nhật kho lưu trữ Token.

---

## **FR-05. Đăng xuất (Logout)**

### **Mô tả**

Cho phép người dùng kết thúc phiên làm việc.

### **Xử lý**

* Thu hồi Access Token.  
* Thu hồi Refresh Token.  
* Xóa thông tin phiên đăng nhập.  
* Ghi log đăng xuất.

---

## **FR-06. Kiểm tra phân quyền (Authorization)**

### **Mô tả**

Sau khi xác thực thành công, hệ thống kiểm tra quyền truy cập.

### **Quy trình**

1. Đọc Role từ JWT.  
2. Đối chiếu với RBAC.  
3. Kiểm tra quyền đối với API yêu cầu.

### **Kết quả**

Nếu có quyền:

* Cho phép thực hiện.

Nếu không có quyền:

* Trả về HTTP 403 Forbidden.

---

# **3\. Các trường hợp ngoại lệ (Exception Handling)**

## **EX-01. Nhập sai mật khẩu quá 5 lần**

### **Điều kiện**

Người dùng nhập sai Password liên tiếp từ 5 lần trở lên.

### **Xử lý**

1. Mỗi lần sai:  
   * Tăng bộ đếm số lần đăng nhập thất bại.  
   * Ghi log bảo mật.  
2. Khi đạt 5 lần:  
   * Khóa tài khoản tạm thời.  
   * Từ chối mọi yêu cầu đăng nhập.  
   * Trả về thông báo:  
     "Tài khoản đã bị khóa tạm thời do nhập sai mật khẩu quá số lần cho phép."  
3. Sau khi khóa:  
   * Không sinh JWT.  
   * Không sinh Refresh Token.  
   * Không tạo phiên đăng nhập.

### **Mã lỗi đề xuất**

* HTTP 423 Locked  
* Hoặc HTTP 429 Too Many Requests (nếu áp dụng chính sách giới hạn tần suất)

### **Edge Cases**

* Đăng nhập đúng sau lần sai thứ 4 → Reset bộ đếm.  
* Đăng nhập bằng tài khoản khác → Không bị ảnh hưởng.  
* Đồng thời nhiều yêu cầu đăng nhập → Bộ đếm phải được cập nhật đồng bộ để tránh bỏ sót hoặc tăng sai số lần thất bại.

---

## **EX-02. JWT hết hạn trong lúc phiên làm việc**

### **Điều kiện**

Access Token hết hạn khi người dùng đang thao tác.

### **Xử lý**

Nếu Refresh Token còn hợp lệ:

1. Trả về HTTP 401\.  
2. Client gọi API Refresh Token.  
3. Sinh Access Token mới.  
4. Thu hồi Refresh Token cũ.  
5. Sinh Refresh Token mới.  
6. Tiếp tục phiên làm việc.

Nếu Refresh Token cũng hết hạn:

* Buộc đăng nhập lại.  
* Xóa toàn bộ thông tin phiên.  
* Thu hồi các Token còn hiệu lực (nếu có).

### **Edge Cases**

* Gửi đồng thời nhiều yêu cầu Refresh → Chỉ một yêu cầu thành công; các yêu cầu còn lại bị từ chối do Refresh Token đã được xoay vòng.  
* Refresh Token bị thu hồi → Yêu cầu đăng nhập lại.  
* Token giả mạo → Trả HTTP 401 Unauthorized và ghi log sự kiện bảo mật.

---

## **EX-03. Tài khoản Inactive đăng nhập**

### **Điều kiện**

Trạng thái người dùng là:

* Inactive  
* Locked  
* Disabled  
* Suspended

### **Xử lý**

1. Kiểm tra trạng thái tài khoản trước khi xác minh mật khẩu hoặc cấp Token.  
2. Nếu tài khoản không hoạt động:  
   * Từ chối đăng nhập.  
   * Không sinh JWT.  
   * Không sinh Refresh Token.  
   * Ghi log bảo mật.

### **Thông báo**

"Tài khoản hiện không hoạt động. Vui lòng liên hệ quản trị viên."

### **HTTP Status**

* 403 Forbidden

### **Edge Cases**

* Tài khoản bị khóa sau khi người dùng đã đăng nhập → Các Access Token và Refresh Token hiện có phải bị thu hồi; các yêu cầu tiếp theo sử dụng Token cũ sẽ bị từ chối.  
* Quản trị viên kích hoạt lại tài khoản → Người dùng phải đăng nhập lại để nhận Token mới.

---

## **EX-04. Các ngoại lệ bổ sung**

### **Sai Username/Email**

* HTTP 401 Unauthorized  
* Không tiết lộ Username hay Password sai nhằm hạn chế dò quét tài khoản.  
* Ghi log bảo mật.

---

### **JWT không hợp lệ**

Bao gồm:

* Sai chữ ký.  
* Sai thuật toán.  
* Token bị sửa đổi.  
* Thiếu Claims bắt buộc.  
* Không đúng định dạng.

Kết quả:

* HTTP 401 Unauthorized  
* Ghi log.

---

### **Token đã bị thu hồi**

* HTTP 401 Unauthorized  
* Yêu cầu đăng nhập lại.

---

### **Không gửi JWT**

* HTTP 401 Unauthorized

---

### **Không có quyền truy cập**

* HTTP 403 Forbidden

---

# **4\. Ràng buộc bảo mật và phân quyền**

## **4.1 Bảo mật**

Hệ thống phải:

* Mã hóa Password bằng thuật toán mạnh (ví dụ: BCrypt hoặc Argon2).  
* Không lưu Password dạng rõ (Plain Text).  
* JWT phải được ký bằng khóa bí mật hoặc cặp khóa bất đối xứng phù hợp.  
* Chỉ truyền Token qua HTTPS.  
* Kiểm tra chữ ký JWT trong mọi yêu cầu.  
* Ghi log các sự kiện bảo mật như đăng nhập thất bại, khóa tài khoản, làm mới Token và đăng xuất.

---

## **4.2 Phân quyền RBAC**

Mỗi người dùng phải được gán tối thiểu một Role.

Ví dụ:

| Role | Quyền |
| ----- | ----- |
| ADMIN | Quản lý toàn bộ hệ thống |
| MANAGER | Quản lý đơn hàng, sản phẩm |
| STAFF | Xử lý đơn hàng |
| CUSTOMER | Mua hàng, xem lịch sử đơn |

Hệ thống phải:

* Kiểm tra Role trước khi xử lý API.  
* Từ chối truy cập nếu không đủ quyền.  
* Không cho phép người dùng tự thay đổi Role thông qua JWT hoặc yêu cầu từ phía Client.

---

## **4.3 Yêu cầu Audit**

Hệ thống phải ghi nhận các sự kiện sau:

* Đăng nhập thành công.  
* Đăng nhập thất bại.  
* Khóa tài khoản.  
* Mở khóa tài khoản.  
* Làm mới Token.  
* Đăng xuất.  
* Truy cập trái phép.  
* Token không hợp lệ.  
* Token hết hạn.  
* Token bị thu hồi.

Mỗi bản ghi Audit tối thiểu gồm:

* Thời gian.  
* User ID (nếu xác định được).  
* Địa chỉ IP.  
* User Agent.  
* Hành động.  
* Kết quả.  
* Mã lỗi (nếu có).

---

**Kết thúc tài liệu Functional Requirements – Module Authentication (Shop AI).**

