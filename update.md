Bạn là senior full-stack engineer kiêm security reviewer. Hãy đọc và sửa trực tiếp dự án Next.js/Prisma/SUI ecommerce tại:

D:/SUI/DuAn_Web_SUI/sui-ecommerce

Mục tiêu: đưa dự án từ mức demo lên gần production-ready, sửa các lỗi đã phát hiện và bổ sung chức năng thực tế. Trước khi sửa, hãy đọc cấu trúc dự án, package.json, Prisma schema, auth, checkout, admin, cart, product pages. Không reset git, không xóa thay đổi sẵn có, không commit trừ khi tôi yêu cầu.

Ưu tiên sửa lỗi P0 trước:

1. Sửa production build/typecheck
- Chạy:
  - npm.cmd run lint
  - npx.cmd tsc --noEmit
  - npm.cmd run build
  - npx.cmd prisma validate
- Sửa toàn bộ lỗi TypeScript hiện có, gồm:
  - Recharts Tooltip formatter trong admin/dashboard-charts.tsx
  - SUI client config trong components/providers.tsx
  - SUI JsonRpc client trong api/checkout/route.ts
  - Framer Motion variants bị lỗi type ease
  - các lỗi no-explicit-any quan trọng
  - các lỗi unescaped JSX text
- Mục tiêu: lint, tsc, build pass.

2. Sửa checkout/payment cho an toàn hơn
- Không tin dữ liệu giá, totalAmount, item price từ client.
- Backend phải lấy product từ DB theo productId, kiểm tra tồn kho, tính lại subtotal/total.
- Verify SUI transaction thật:
  - transaction status success
  - sender đúng wallet người dùng nếu có thể xác định
  - merchant address đúng NEXT_PUBLIC_MERCHANT_SUI_ADDRESS
  - số tiền nhận đúng amountMist cần thanh toán
  - txHash không bị dùng lại
- Tạo order, transaction và trừ stock trong một Prisma transaction.
- Thêm idempotency/chống replay cơ bản.
- Trả lỗi rõ ràng, không leak stack trace.

3. Sửa lỗi cart link 404
- Product detail dùng slug, nhưng cart đang link /products/{id}.
- Thêm slug vào CartItem hoặc đổi logic để cart link đúng /products/{slug}.
- Đảm bảo add-to-cart truyền đủ slug.

4. Thêm validation cho API
- Dùng zod cho login, register, products create/update, checkout, category/brand create, order status update, user role update.
- Validate email, password tối thiểu, số lượng, giá, stock, slug, address, item quantity.
- Trả 400 với message rõ.

5. Cải thiện auth/security
- Cookie JWT cần httpOnly, sameSite, secure khi production, path, maxAge.
- Thêm rate limit cơ bản cho login/register.
- Chuẩn hóa JWT secret check.
- Không để user thường truy cập admin APIs.
- Bổ sung password policy tối thiểu.
- Cân nhắc CSRF cho các API mutate dùng cookie auth.

6. Cải thiện tiền tệ/database
- Không dùng Float cho tiền nếu có thể. Chuyển sang Decimal hoặc lưu cents/MIST dạng integer.
- Nếu thay schema, tạo migration hợp lý và cập nhật code liên quan.
- Đảm bảo Prisma schema validate pass.

7. Sửa UX/routing
- /about đang 404 nhưng navbar và homepage có link tới /about. Hãy tạo trang About/How it works chuyên nghiệp hoặc bỏ link nếu không cần.
- Navbar search hiện là input tĩnh. Hãy làm search thật: khi nhập và submit/Enter thì đi tới /products?q=...
- Products page đọc query q, category, brand nếu có.
- Thêm empty state, loading state, error state hợp lý.

8. Cải thiện admin
- Admin products/orders/users hiện fetch client-side và có lint issues. Sửa sạch type.
- Thêm pagination hoặc limit cơ bản cho danh sách lớn.
- Admin product form nên validate, auto-generate slug từ tên nếu slug trống.
- Order status update nên có confirm/feedback rõ.

9. Test
- Thêm test setup phù hợp với stack hiện tại, ưu tiên Vitest cho unit/API helper và Playwright cho e2e nếu hợp lý.
- Tối thiểu test:
  - register/login validation
  - protected API unauthorized
  - product listing
  - cart item slug/link logic
  - checkout tính total từ DB, không tin client price
  - admin permission
- Thêm scripts trong package.json:
  - test
  - test:e2e nếu có Playwright
  - typecheck
- Chạy các test vừa thêm.

10. Dependency/security audit
- Chạy npm audit.
- Không chạy npm audit fix --force mù.
- Nếu có bản vá an toàn, cập nhật có kiểm soát.
- Ghi lại phần chưa thể xử lý nếu dependency upstream chưa có fix ổn định.

11. Cập nhật docs
- README đang nói Next.js 15 nhưng package dùng Next 16.2.6, hãy sửa README.
- Bổ sung hướng dẫn setup, env, migrate, seed, test, build, production notes.
- Bổ sung checklist bảo mật/payment cho SUI testnet/mainnet.

Chức năng nên thêm để dự án chuyên nghiệp hơn:

- Trang order detail cho user: /profile/orders/[id] hoặc /orders/[id]
- Quản lý địa chỉ giao hàng trong profile
- Lưu walletAddress vào user profile khi checkout hoặc có nút liên kết ví
- Wishlist/favorites cơ bản
- Product filters: search, category, brand, price range, stock status
- Product reviews/rating cơ bản nếu schema đã có Review
- Admin low-stock indicators
- Email notification mock hoặc abstraction để sau này tích hợp Resend/SMTP
- Trang chính sách: shipping, returns, privacy hoặc gom trong About

Yêu cầu chất lượng:

- Giữ style hiện có, không refactor lan man.
- Không thêm dependency nặng nếu không cần.
- Không dùng any trừ khi có lý do rõ và được isolate.
- Không mở image remote wildcard trong production; giới hạn domain hợp lý hoặc giải thích cấu hình.
- Sau khi sửa xong, chạy:
  - npm.cmd run lint
  - npm.cmd run typecheck
  - npm.cmd run build
  - npm.cmd test
  - npx.cmd prisma validate
- Báo cáo cuối cùng gồm:
  - file đã sửa
  - lỗi đã sửa
  - chức năng đã thêm
  - lệnh kiểm tra đã chạy và kết quả
  - phần còn rủi ro/chưa làm được
