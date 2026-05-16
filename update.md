<<<<<<< HEAD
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
=======
# Prompt Cap Nhat Du An SUI E-Commerce

Ban la senior full-stack engineer kiem security reviewer. Hay doc va sua truc tiep du an Next.js/Prisma/SUI ecommerce tai:

```text
D:/SUI/DuAn_Web_SUI/sui-ecommerce
```

Muc tieu: dua du an tu muc demo len gan production-ready, sua cac loi da phat hien va bo sung chuc nang thuc te. Truoc khi sua, hay doc cau truc du an, `package.json`, Prisma schema, auth, checkout, admin, cart, product pages. Khong reset git, khong xoa thay doi san co, khong commit tru khi duoc yeu cau.

## 1. Uu Tien Sua Loi P0

### 1.1. Sua production build/typecheck

Chay cac lenh:

```bash
npm.cmd run lint
npx.cmd tsc --noEmit
npm.cmd run build
npx.cmd prisma validate
```

Sua toan bo loi TypeScript hien co, gom:

- Recharts Tooltip formatter trong `src/app/admin/dashboard-charts.tsx`
- SUI client config trong `src/components/providers.tsx`
- SUI JsonRpc client trong `src/app/api/checkout/route.ts`
- Framer Motion variants bi loi type `ease`
- Cac loi `no-explicit-any` quan trong
- Cac loi unescaped JSX text

Tieu chi nghiem thu: `lint`, `typecheck`, `build`, `prisma validate` phai pass.

### 1.2. Sua checkout/payment cho an toan hon

Khong tin du lieu gia, `totalAmount`, `item.price` tu client.

Backend phai:

- Lay product tu DB theo `productId`
- Kiem tra product ton tai va con du ton kho
- Tinh lai subtotal/total tu DB
- Verify SUI transaction that:
  - transaction status la `success`
  - merchant address dung voi `NEXT_PUBLIC_MERCHANT_SUI_ADDRESS`
  - so tien merchant nhan dung voi `amountMist` can thanh toan
  - sender dung wallet nguoi dung neu co the xac dinh
  - `txHash` chua tung duoc dung
- Tao order, transaction va tru stock trong mot Prisma transaction
- Them idempotency/chong replay co ban
- Tra loi ro rang, khong leak stack trace

### 1.3. Sua loi cart link 404

Product detail dung slug, nhung cart dang link `/products/{id}`. Hay sua bang mot trong hai cach:

- Them `slug` vao `CartItem` va truyen slug khi add to cart
- Hoac doi logic route/link de cart tro dung den `/products/{slug}`

Dam bao bam ten san pham trong gio hang khong con 404.

## 2. Validation Va Security

### 2.1. Them validation cho API

Dung `zod` cho:

- Login
- Register
- Products create/update
- Checkout
- Category/brand create
- Order status update
- User role update

Can validate:

- Email dung dinh dang
- Password co do dai toi thieu
- Quantity la so nguyen duong
- Price/stock hop le
- Slug hop le
- Address day du
- Item quantity hop le

Tra status `400` voi message ro khi input sai.

### 2.2. Cai thien auth/security

- Cookie JWT can co `httpOnly`, `sameSite`, `secure` khi production, `path`, `maxAge`
- Them rate limit co ban cho login/register
- Chuan hoa JWT secret check
- Khong de user thuong truy cap admin APIs
- Bo sung password policy toi thieu
- Can nhac CSRF cho cac API mutate dung cookie auth

### 2.3. Cai thien tien te/database

- Khong nen dung `Float` cho tien. Chuyen sang `Decimal` hoac luu cents/MIST bang integer neu hop ly.
- Neu thay schema, tao migration hop ly va cap nhat code lien quan.
- Dam bao `npx.cmd prisma validate` pass.

## 3. UX Va Routing

### 3.1. Sua `/about`

`/about` dang 404 nhung navbar va homepage co link toi `/about`. Hay tao trang About/How it works chuyen nghiep hoac bo link neu khong can.

### 3.2. Lam navbar search that

Navbar search hien chi la input tinh. Hay lam:

- Nguoi dung nhap tu khoa va bam Enter thi di toi `/products?q=...`
- Products page doc query `q`, `category`, `brand` neu co
- Co empty state, loading state, error state hop ly

### 3.3. Cai thien products page

Bo sung hoac hoan thien:

- Search
- Filter category
- Filter brand
- Price range neu hop ly
- Stock status
- Sort theo gia/ngay tao

## 4. Admin

Admin products/orders/users hien fetch client-side va co lint issues. Hay:

- Sua sach type
- Giam `any`
- Them pagination hoac limit co ban cho danh sach lon
- Admin product form validate input
- Auto-generate slug tu ten neu slug trong
- Order status update co confirm/feedback ro rang
- Low-stock indicators trong admin products/dashboard

## 5. Chuc Nang Nen Them De Chuyen Nghiep Hon

Hay bo sung cac chuc nang sau neu phu hop voi cau truc hien co:

- Trang order detail cho user: `/profile/orders/[id]` hoac `/orders/[id]`
- Quan ly dia chi giao hang trong profile
- Luu `walletAddress` vao user profile khi checkout hoac co nut lien ket vi
- Wishlist/favorites co ban
- Product reviews/rating co ban neu schema `Review` da co
- Email notification mock hoac abstraction de sau nay tich hop Resend/SMTP
- Trang chinh sach: shipping, returns, privacy hoac gom trong About

## 6. Test

Them test setup phu hop voi stack hien tai. Uu tien:

- Vitest cho unit/API helper
- Playwright cho e2e neu hop ly

Toi thieu can test:

- Register/login validation
- Protected API unauthorized
- Product listing
- Cart item slug/link logic
- Checkout tinh total tu DB, khong tin client price
- Admin permission

Them scripts trong `package.json`:

```json
{
  "test": "...",
  "typecheck": "tsc --noEmit",
  "test:e2e": "..."
}
```

Neu khong them duoc e2e vi gioi han moi truong, hay giai thich ro va van them unit/integration tests co the chay duoc.

## 7. Dependency Va Audit

Chay:

```bash
npm.cmd audit --omit=dev
```

Khong chay `npm audit fix --force` mu. Neu co ban va an toan thi cap nhat co kiem soat. Ghi lai phan chua the xu ly neu dependency upstream chua co fix on dinh.

## 8. Cap Nhat Docs

README dang noi Next.js 15 nhung `package.json` dung Next `16.2.6`. Hay sua README va bo sung:

- Setup local
- Env variables
- Prisma migrate/generate/seed
- Test
- Build
- Production notes
- Checklist bao mat/payment cho SUI testnet/mainnet

## 9. Yeu Cau Chat Luong

- Giu style hien co, khong refactor lan man
- Khong them dependency nang neu khong can
- Khong dung `any` tru khi co ly do ro va duoc isolate
- Khong mo image remote wildcard trong production; gioi han domain hop ly hoac giai thich cau hinh
- Khong reset git, khong revert thay doi khong phai cua minh
- Moi thay doi can co ly do ky thuat ro rang

## 10. Lenh Kiem Tra Cuoi

Sau khi sua xong, chay:

```bash
npm.cmd run lint
npm.cmd run typecheck
npm.cmd run build
npm.cmd test
npx.cmd prisma validate
```

Neu co them e2e:

```bash
npm.cmd run test:e2e
```

## 11. Bao Cao Cuoi Cung

Bao cao bang tieng Viet, ngan gon nhung du thong tin:

- File da sua
- Loi da sua
- Chuc nang da them
- Lenh kiem tra da chay va ket qua
- Phan con rui ro/chua lam duoc
- Huong dan tiep theo neu can migrate DB hoac set env
>>>>>>> 057e5e74145c811e6f44c3003e8809a4228c31c6
