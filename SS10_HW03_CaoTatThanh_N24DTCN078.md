Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống
1. Prompt thiết kế để đưa vào Antigravity
Bạn hãy đóng vai trò là System Analyst kiêm Backend Reviewer có kinh nghiệm phân tích mã nguồn Java Spring Boot và cập nhật tài liệu SRS từ hiện trạng code.

Bối cảnh:
Hệ thống Guai-api đã được index trong Antigravity. Tôi đang review module Giỏ hàng (Cart), đặc biệt là class CartService.java xử lý chức năng thêm sản phẩm vào giỏ hàng.

Đoạn logic hiện tại trong CartService.java:

@Service
public class CartService {

    @Autowired
    private CartRepository cartRepository;

    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {

        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));

        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);

        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }

        cartRepository.save(item);
    }
}

Mục tiêu:
Hãy phân tích logic hiện tại của phương thức addToCart và thực hiện đồng thời 2 nhiệm vụ sau:

Nhiệm vụ 1 - Dò lỗi logic:
- Chỉ ra các lỗ hổng logic hoặc rủi ro nghiệp vụ trong code hiện tại.
- Đặc biệt kiểm tra các trường hợp:
  1. quantity <= 0.
  2. quantity bị âm làm giảm số lượng sản phẩm trong giỏ.
  3. quantity vượt quá số lượng tồn kho Inventory/Product stock.
  4. Khi item đã tồn tại trong giỏ, tổng số lượng mới = số lượng hiện tại + quantity có thể vượt quá tồn kho.
  5. userId hoặc productId null.
  6. Product không tồn tại hoặc đã bị inactive/deleted.
  7. Không có thông báo lỗi nghiệp vụ rõ ràng cho Dev/Tester.

Nhiệm vụ 2 - Cập nhật tài liệu SRS:
Từ các lỗi logic đã phát hiện, hãy xuất ra danh sách Business Rules theo chuẩn SRS để bộ phận Dev có căn cứ thực hiện bản vá.

Ràng buộc đầu ra:
- Viết bằng tiếng Việt.
- Trình bày thành 2 phần:
  1. Phân tích lỗ hổng logic hiện tại.
  2. Business Rules cập nhật cho module Cart.
- Business Rules phải có mã rule theo format CART-BR-01, CART-BR-02...
- Mỗi Business Rule cần có:
  - Mã rule.
  - Tên rule.
  - Nội dung quy tắc.
  - Điều kiện áp dụng.
  - Hành vi hệ thống mong muốn.
  - Exception/Error message gợi ý.
  - Mức độ ưu tiên.
- Không viết code vá lỗi ngay. Chỉ tập trung phân tích và đặc tả nghiệp vụ để cập nhật tài liệu SRS.
- Các rule phải đủ rõ để Developer có thể sửa code và QA có thể viết test case.
2. Business Rules do AI trả về
2.1. Phân tích lỗ hổng logic hiện tại
Sau khi đọc phương thức addToCart trong CartService.java, có thể xác định một số lỗ hổng logic quan trọng như sau:

1. Chưa kiểm tra quantity <= 0
- Code hiện tại cho phép quantity bằng 0 hoặc số âm.
- Nếu quantity = 0, thao tác thêm giỏ hàng không có ý nghĩa nghiệp vụ.
- Nếu quantity < 0, người dùng có thể làm giảm số lượng sản phẩm trong giỏ hàng thông qua API addToCart.

2. Có thể làm sai số lượng sản phẩm trong giỏ
- Khi CartItem đã tồn tại, hệ thống thực hiện:
  item.setQuantity(item.getQuantity() + quantity)
- Nếu quantity âm, tổng số lượng trong giỏ có thể bị giảm hoặc thậm chí thành số âm.

3. Chưa kiểm tra tồn kho
- Code đã lấy Product từ productRepository nhưng chưa dùng product để kiểm tra số lượng tồn kho.
- Người dùng có thể thêm số lượng sản phẩm lớn hơn số lượng còn lại trong kho.

4. Chưa kiểm tra tổng số lượng sau khi cộng dồn
- Trường hợp item đã tồn tại trong giỏ, cần kiểm tra:
  currentCartQuantity + requestedQuantity <= product.stock
- Code hiện tại chỉ cộng quantity mà không kiểm tra tổng mới có vượt tồn kho hay không.

5. Chưa kiểm tra userId và productId null
- Nếu userId hoặc productId null, hệ thống có thể phát sinh lỗi không rõ ràng ở tầng repository hoặc database.
- Cần validate đầu vào trước khi truy vấn.

6. Chưa kiểm tra trạng thái sản phẩm
- Product có thể tồn tại nhưng đã bị inactive, deleted hoặc không còn được bán.
- Code hiện tại vẫn cho phép thêm vào giỏ nếu product tồn tại trong database.

7. Thiếu exception nghiệp vụ rõ ràng
- Hiện chỉ có ResourceNotFoundException cho product không tồn tại.
- Chưa có InvalidQuantityException, OutOfStockException hoặc ProductUnavailableException.
- Điều này gây khó khăn cho frontend và QA khi xử lý lỗi.
2.2. Danh sách Business Rules cập nhật cho module Cart
Mã Rule	Tên Rule	Nội dung quy tắc	Điều kiện áp dụng	Hành vi hệ thống mong muốn	Exception/Error message gợi ý	Ưu tiên
CART-BR-01	Kiểm tra userId bắt buộc	Khi thêm sản phẩm vào giỏ hàng, userId không được null	Áp dụng cho API thêm sản phẩm vào giỏ hàng	Nếu userId null, hệ thống từ chối xử lý trước khi gọi repository	InvalidCartRequestException: User id must not be null	High
CART-BR-02	Kiểm tra productId bắt buộc	Khi thêm sản phẩm vào giỏ hàng, productId không được null	Áp dụng cho API thêm sản phẩm vào giỏ hàng	Nếu productId null, hệ thống từ chối xử lý trước khi tìm product	InvalidCartRequestException: Product id must not be null	High
CART-BR-03	Kiểm tra sản phẩm tồn tại	Hệ thống chỉ cho phép thêm sản phẩm tồn tại trong database vào giỏ hàng	Khi người dùng gửi productId	Nếu không tìm thấy Product, hệ thống trả lỗi không tìm thấy tài nguyên	ResourceNotFoundException: Product not found	High
CART-BR-04	Kiểm tra trạng thái sản phẩm	Chỉ sản phẩm đang hoạt động và còn được phép bán mới được thêm vào giỏ hàng	Product tồn tại nhưng có trạng thái inactive/deleted/unavailable	Hệ thống từ chối thêm sản phẩm vào giỏ	ProductUnavailableException: Product is not available for purchase	High
CART-BR-05	Số lượng thêm vào phải lớn hơn 0	Trường quantity phải là số nguyên dương	Khi người dùng thêm sản phẩm vào giỏ hàng	Nếu quantity <= 0, hệ thống từ chối xử lý	InvalidQuantityException: Quantity must be greater than 0	High
CART-BR-06	Không cho phép quantity âm làm giảm giỏ hàng	API addToCart không được dùng để giảm số lượng sản phẩm trong giỏ	Khi request có quantity âm	Hệ thống phải reject request, không cập nhật CartItem	InvalidQuantityException: Negative quantity is not allowed	High
CART-BR-07	Kiểm tra tồn kho khi thêm mới CartItem	Nếu sản phẩm chưa có trong giỏ, quantity yêu cầu không được vượt quá tồn kho hiện tại	Khi CartItem chưa tồn tại	Nếu quantity > product.stock, hệ thống từ chối thêm vào giỏ	OutOfStockException: Requested quantity exceeds available stock	High
CART-BR-08	Kiểm tra tồn kho khi cộng dồn CartItem	Nếu sản phẩm đã có trong giỏ, tổng số lượng sau khi cộng thêm không được vượt quá tồn kho	Khi CartItem đã tồn tại	Hệ thống tính newQuantity = currentQuantity + requestedQuantity; nếu newQuantity > product.stock thì từ chối cập nhật	OutOfStockException: Total cart quantity exceeds available stock	High
CART-BR-09	Không cho phép số lượng trong giỏ nhỏ hơn 1	Sau mọi thao tác thêm sản phẩm, số lượng của CartItem phải luôn >= 1	Sau khi tính quantity mới	Nếu quantity mới nhỏ hơn 1, không lưu CartItem	InvalidQuantityException: Cart item quantity must be at least 1	High
CART-BR-10	Không thay đổi dữ liệu khi request không hợp lệ	Nếu request thêm sản phẩm không hợp lệ, hệ thống không được lưu thay đổi vào cartRepository	Khi có lỗi validate hoặc lỗi tồn kho	Không gọi cartRepository.save(item)	Trả về exception tương ứng với lỗi nghiệp vụ	High
CART-BR-11	Thông báo lỗi rõ ràng cho frontend	Mỗi lỗi nghiệp vụ khi thêm sản phẩm vào giỏ cần có thông báo rõ ràng, dễ hiển thị cho người dùng	Khi xảy ra lỗi validation hoặc tồn kho	API trả mã lỗi và message phù hợp	Ví dụ: INSUFFICIENT_STOCK, INVALID_QUANTITY, PRODUCT_NOT_FOUND	Medium
CART-BR-12	Ghi log thao tác thêm giỏ hàng	Hệ thống cần ghi log khi người dùng thêm sản phẩm vào giỏ và khi xảy ra lỗi nghiệp vụ	Khi gọi addToCart	Log userId, productId, quantity, kết quả xử lý; không log dữ liệu nhạy cảm	Log ở mức INFO cho thành công, WARN/ERROR cho lỗi	Medium
CART-BR-13	Đảm bảo tính nhất quán khi cập nhật giỏ hàng	Việc kiểm tra tồn kho và lưu CartItem cần được xử lý nhất quán trong một transaction	Khi cập nhật hoặc tạo mới CartItem	Nếu có lỗi xảy ra trong quá trình xử lý, không được lưu trạng thái giỏ hàng dở dang	Có thể dùng @Transactional ở tầng Service	High
CART-BR-14	Tách API tăng/giảm số lượng nếu cần	API addToCart chỉ phục vụ thêm hoặc tăng số lượng sản phẩm. Nếu muốn giảm số lượng, cần dùng API updateCartItem hoặc removeCartItem riêng	Khi thiết kế Cart API	Tránh dùng quantity âm trong addToCart để giảm sản phẩm	Negative quantity is not supported by addToCart API	Medium
3. Business Rules viết theo chuẩn SRS chi tiết
CART-BR-01: Kiểm tra userId bắt buộc
Nội dung quy tắc: Người dùng phải có userId hợp lệ khi thực hiện thao tác thêm sản phẩm vào giỏ hàng.
Điều kiện áp dụng: Khi API addToCart được gọi.
Hành vi hệ thống mong muốn: Nếu userId null, hệ thống phải dừng xử lý và không gọi repository.
Exception/Error message: InvalidCartRequestException: User id must not be null.
Mức độ ưu tiên: High.
CART-BR-02: Kiểm tra productId bắt buộc
Nội dung quy tắc: Sản phẩm cần thêm vào giỏ phải có productId hợp lệ.
Điều kiện áp dụng: Khi người dùng gửi request thêm sản phẩm.
Hành vi hệ thống mong muốn: Nếu productId null, hệ thống không thực hiện truy vấn ProductRepository.
Exception/Error message: InvalidCartRequestException: Product id must not be null.
Mức độ ưu tiên: High.
CART-BR-03: Kiểm tra sản phẩm tồn tại
Nội dung quy tắc: Chỉ sản phẩm tồn tại trong hệ thống mới được phép thêm vào giỏ hàng.
Điều kiện áp dụng: Sau khi validate productId.
Hành vi hệ thống mong muốn: Nếu không tìm thấy sản phẩm, hệ thống ném ResourceNotFoundException.
Exception/Error message: ResourceNotFoundException: Product not found.
Mức độ ưu tiên: High.
CART-BR-04: Kiểm tra trạng thái sản phẩm
Nội dung quy tắc: Sản phẩm chỉ được thêm vào giỏ nếu đang ở trạng thái còn bán.
Điều kiện áp dụng: Sau khi tìm thấy Product.
Hành vi hệ thống mong muốn: Nếu Product đang inactive, deleted hoặc unavailable, hệ thống từ chối thêm vào giỏ.
Exception/Error message: ProductUnavailableException: Product is not available for purchase.
Mức độ ưu tiên: High.
CART-BR-05: Số lượng thêm vào phải lớn hơn 0
Nội dung quy tắc: Giá trị quantity phải là số nguyên dương.
Điều kiện áp dụng: Khi người dùng thêm sản phẩm vào giỏ.
Hành vi hệ thống mong muốn: Nếu quantity <= 0, hệ thống ném lỗi và không thay đổi giỏ hàng.
Exception/Error message: InvalidQuantityException: Quantity must be greater than 0.
Mức độ ưu tiên: High.
CART-BR-06: Không cho phép quantity âm làm giảm số lượng giỏ hàng
Nội dung quy tắc: API addToCart không được dùng quantity âm để giảm số lượng sản phẩm.
Điều kiện áp dụng: Khi request có quantity < 0.
Hành vi hệ thống mong muốn: Hệ thống phải từ chối request.
Exception/Error message: InvalidQuantityException: Negative quantity is not allowed.
Mức độ ưu tiên: High.
CART-BR-07: Kiểm tra tồn kho khi thêm sản phẩm mới vào giỏ
Nội dung quy tắc: Nếu sản phẩm chưa có trong giỏ, số lượng yêu cầu không được vượt quá tồn kho hiện tại.
Điều kiện áp dụng: Khi CartItem chưa tồn tại.
Hành vi hệ thống mong muốn: Nếu quantity > product.stock, hệ thống ném OutOfStockException.
Exception/Error message: OutOfStockException: Requested quantity exceeds available stock.
Mức độ ưu tiên: High.
CART-BR-08: Kiểm tra tồn kho khi sản phẩm đã có trong giỏ
Nội dung quy tắc: Nếu sản phẩm đã có trong giỏ, tổng số lượng mới không được vượt quá tồn kho.
Điều kiện áp dụng: Khi CartItem đã tồn tại.
Công thức kiểm tra:
newQuantity = currentCartQuantity + requestedQuantity
newQuantity <= product.stock
Hành vi hệ thống mong muốn: Nếu newQuantity > product.stock, hệ thống không lưu thay đổi vào giỏ hàng.
Exception/Error message: OutOfStockException: Total cart quantity exceeds available stock.
Mức độ ưu tiên: High.
CART-BR-09: Không thay đổi dữ liệu khi request không hợp lệ
Nội dung quy tắc: Nếu dữ liệu request không hợp lệ, hệ thống không được lưu bất kỳ thay đổi nào vào giỏ hàng.
Điều kiện áp dụng: Khi có lỗi validation, product unavailable hoặc out of stock.
Hành vi hệ thống mong muốn: Không gọi cartRepository.save(item).
Exception/Error message: Trả về lỗi tương ứng.
Mức độ ưu tiên: High.
CART-BR-10: Đảm bảo transaction khi cập nhật giỏ hàng
Nội dung quy tắc: Quá trình kiểm tra và lưu CartItem cần được xử lý trong một transaction ở tầng Service.
Điều kiện áp dụng: Khi tạo mới hoặc cập nhật CartItem.
Hành vi hệ thống mong muốn: Nếu có lỗi trong quá trình xử lý, toàn bộ thay đổi phải rollback.
Gợi ý kỹ thuật: Dùng @Transactional cho phương thức addToCart.
Mức độ ưu tiên: High.
4. Acceptance Criteria gợi ý cho QA
Mã AC	Tiêu chí chấp nhận
CART-AC-01	Khi quantity = 0, API addToCart phải trả lỗi và không lưu CartItem
CART-AC-02	Khi quantity < 0, API addToCart phải trả lỗi và không làm giảm số lượng trong giỏ
CART-AC-03	Khi productId không tồn tại, API trả lỗi Product not found
CART-AC-04	Khi Product inactive/deleted, API không cho thêm vào giỏ
CART-AC-05	Khi quantity thêm mới vượt quá stock, API trả OutOfStockException
CART-AC-06	Khi sản phẩm đã có trong giỏ và tổng số lượng mới vượt stock, API trả OutOfStockException
CART-AC-07	Khi request hợp lệ và sản phẩm chưa có trong giỏ, hệ thống tạo CartItem mới
CART-AC-08	Khi request hợp lệ và sản phẩm đã có trong giỏ, hệ thống cộng dồn quantity đúng
CART-AC-09	Khi xảy ra lỗi validation, cartRepository.save không được gọi
CART-AC-10	Khi userId hoặc productId null, API trả lỗi validation rõ ràng
5. Kết luận
Đoạn code hiện tại trong CartService.addToCart() có lỗ hổng nghiệp vụ nghiêm trọng vì chưa kiểm tra quantity âm hoặc vượt quá tồn kho. Điều này có thể làm sai dữ liệu giỏ hàng, cho phép người dùng giảm số lượng bằng API thêm sản phẩm, hoặc thêm số lượng vượt quá khả năng cung ứng.

Prompt đưa vào Antigravity cần yêu cầu AI vừa đọc code để phát hiện lỗi, vừa chuyển lỗi đó thành Business Rules chuẩn SRS. Nhờ vậy, Dev có căn cứ rõ ràng để vá code, QA có thể viết test case, và tài liệu nghiệp vụ được cập nhật theo đúng hiện trạng hệ thống.