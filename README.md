# Nâng cấp V4.0
Đọc UPGRADE_V4_VI.md trong bộ Membership đầy đủ. Giữ config.js; thay private member-app.html; cấu hình Edge Function và secrets nếu cần AI.

# Research Studio V3.2 Membership Edition
## Nâng cấp từ V3.1
- Sao lưu config.js hiện tại. Thay toàn bộ file public bằng V3.2 nhưng giữ URL và publishable key. Thay cả member-app.html trong bucket private bằng bản V3.2. Hai thành phần phải cùng phiên bản. Không cần tạo lại user hay chạy lại SQL nếu V3.1 đã hoạt động. Thêm URL /index-en.html vào danh sách redirect.
- Trên giao diện chọn English/Tiếng Việt; tải file R và kết quả trước khi chuyển ngôn ngữ. Phiên và dữ liệu cục bộ theo cùng origin/ID; R runtime và tệp đang nạp khởi động lại.
- Đây là hướng dẫn triển khai dành cho quản trị, không phải hướng dẫn người dùng. Hướng dẫn người dùng nằm trong website, tab User guide / Hướng dẫn sử dụng.
- [English deployment guide](README-en.md).

## 1. Cấu trúc & bảo mật
Guest dùng 3 demo không đăng nhập (Anscombe, Logistic mô phỏng, mã hóa định tính). Thành viên có Auth user + membership active + còn hạn mới được Storage trả nội dung đầy đủ. Quản trị viên đang bật có thể cấp quyền cho Auth user đã tạo, phân vai Lecturer/Researcher/Student, khóa và đặt hạn, nhóm/lớp. Tất cả vai trò thành viên có quyền sử dụng toàn bộ công cụ; chỉ admin quản lý membership.

**Chỉ upload nội dung thư mục public-site/ lên repository GitHub Pages. KHÔNG tải ZIP gốc, private-content/, SQL riêng hoặc full HTML lên repo Public.** Nếu từng công khai V3.0 trước đây, dùng repo mới hoặc đưa repo cũ về private/ngừng Pages cũ; lịch sử Git và bản đã tải có thể vẫn cho phép truy cập. Không thể thu hồi bản mà người dùng đã lưu.

## 2. Cài đặt theo đúng thứ tự
### A. GitHub Pages (Guest)
1. Giải nén ZIP V3.2. Tạo repo Public mới, chẳng hạn research-studio-membership.
2. Add file > Upload files. Upload **các file bên trong public-site/**: index.html, index-en.html, styles.css, demos.js, demos-en.js, membership.js, membership-en.js, config.js, README.md, README-en.md và .nojekyll (tùy chọn; nếu bị ẩn thì dùng Add file để tạo). Không upload cả thư mục cha; index.html ở root.
3. Commit main. Settings > Pages > Deploy from a branch > main > /(root) > Save. Mở địa chỉ https://USERNAME.github.io/research-studio-membership/. Guest có thể chạy demo ngay cả khi config trống. Có thể mở index.html cục bộ để thử guest; login cần site qua HTTPS và kết nối Internet.
### B. Supabase (xác thực, lưu trữ)
4. Tạo/chọn project tại https://supabase.com/dashboard. SQL Editor > New query > dán nội dung **supabase/setup_membership.sql** trong ZIP > Run. Migration giữ bảng workspace V3 cũ nếu có.
5. Storage > Buckets > studio-members. Kiểm tra bucket Private (không bật Public). Upload chính xác file **private-content/member-app.html** vào root của bucket. Nếu cập nhật version, thay thế file cùng tên. Không tạo signed URL. Chính sách RLS yêu cầu member active, đúng hạn mới download bằng JWT.
6. Authentication > Sign In / Providers: Email ON, Confirm email ON (hoặc xác minh thủ công email người do bạn cấp), Allow new users to sign up OFF, anonymous sign-ins OFF. Nếu nút tạo người dùng không hiện, dùng Dashboard/owner API theo tài liệu chính thức; không dùng secret key trong frontend.
7. Authentication > URL Configuration: đặt Site URL và Redirect URLs = URL GitHub Pages đầy đủ, gồm dấu / cuối và URL trang tiếng Anh cùng thư mục /index-en.html. Ví dụ https://USERNAME.github.io/research-studio-membership/. Với chức năng quên mật khẩu gửi email, cấu hình SMTP phù hợp; giới hạn dịch vụ mặc định có thể không gửi tới người ngoài.
8. Connect/Settings > API Keys: lấy Project URL và publishable key (legacy anon key cũng hợp lệ). Sửa public-site/config.js trên GitHub, điền supabaseUrl, supabasePublishableKey. Không chèn service_role, secret, database password. Commit, chờ deploy.
### C. Khởi tạo quản trị viên, cấp người dùng
9. Supabase > Authentication > Users > Add user > Create new user: tạo email thật + mật khẩu riêng mạnh cho chủ quản trị. Xác minh email qua luồng phù hợp; không xác minh thay người ngoài nếu chưa kiểm tra.
10. SQL Editor: mở **supabase/bootstrap_admin.sql**, thay email mẫu bằng email Auth vừa tạo, chạy. Kết quả phải có admin đúng email. Admin không thể tự sửa/khóa admin khác trong website; chủ project dùng SQL để quản lý admin.
11. Mở website > Đăng nhập. Admin > Quản lý sẽ xuất hiện. Admin có toàn quyền sử dụng.
12. Với từng sinh viên/đồng nghiệp: tạo Auth user và mật khẩu riêng trong Dashboard (như bước 9). Trên website admin chọn Quản lý > tìm email > chọn role, tick Hoạt động, chọn hạn (trống = không hết hạn), điền lớp hoặc nhóm > Lưu. Nếu cần khóa, bỏ tick Hoạt động và Lưu.
13. Gửi riêng URL, email, mật khẩu ban đầu cho người được cấp. Người dùng có thể đổi/quên mật khẩu. Không gửi mật khẩu chung trong nhóm. Nếu muốn bắt buộc đổi mật khẩu lần đầu cần thiết kế luồng bổ sung; bản này chưa ép buộc.
14. Kiểm tra bằng 2 tài khoản: A thành viên active, B Auth chưa cấp membership; B không được tải workspace, A được dùng đầy đủ. Khóa A và thử refresh: UI đóng workspace khi kiểm tra định kỳ (60 giây) hoặc khi chuyển tab; RLS chặn tải mới ngay. Không thể thu hồi bản nội dung đã tải.
15. Kiểm tra Quên mật khẩu từ email thật, đăng nhập lại, đổi mật khẩu, đồng bộ RLS theo user_id. Không mở cho dữ liệu thật trước khi kiểm tra.

## 3. Sử dụng
- Guest: không cần login, ba demo độc lập, không workspace cloud.
- Member: đăng nhập → mở workspace đầy đủ → dùng toàn bộ giáo trình, ca JS, kho dữ liệu, WebR 51 mẫu, định tính, bài tập, viết báo, hướng dẫn sử dụng từng module (VI/EN). Tài khoản & đồng bộ giữ tiến độ/sổ tay; có tùy chọn lưu codebook và mã R khi không chứa dữ liệu nhạy cảm. File dữ liệu, runtime, console chưa đồng bộ.
- Admin: nút Quản lý, tìm email (tối đa 200 hàng mỗi tìm kiếm), đặt role, hoạt động, ngày giờ hết hạn (theo múi giờ trình duyệt), lớp/nhóm. Tạo/xóa Auth users và cấp/mật khẩu ban đầu tại Dashboard, không có API secret trên website. Không có thu phí/tự động thanh toán.
- Thành viên có thể tải mã R/TXT/PNG từ chức năng tương ứng; WebR chỉ hỗ trợ package có binary WASM và không bảo đảm mọi CRAN packages. Lỗi package có thể tải mã .R và thực thi native RStudio.
- Nếu gặp lỗi 404: kiểm tra index.html, các JS, CSS và cấu hình branch root. Nếu tải member-app thất bại: kiểm tra tên bucket, đường dẫn file, bucket private, RLS, active/expiry, tránh signed URL.
- Bảo vệ thông tin: đừng upload dữ liệu cá nhân, secret, bản thảo mật lên GitHub. Dữ liệu cloud được giới hạn bởi RLS. Dữ liệu riêng lưu local theo account ID nhưng vẫn tồn tại trong trình duyệt sau sign out; trên máy công cộng backup và xóa site data.
- Sau khi tải full HTML, trình duyệt thành viên hợp lệ nhìn thấy mã nguồn/nội dung; membership hạn chế tải mới, không phải DRM hoặc ngăn chụp/copy.

## 4. Tài liệu chính thức
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://supabase.com/docs/guides/storage/buckets/fundamentals
- https://supabase.com/docs/guides/storage/serving/downloads
- https://supabase.com/docs/guides/database/row-level-security
- https://supabase.com/docs/guides/database/functions
- https://supabase.com/docs/guides/auth/general-configuration
- https://supabase.com/docs/reference/javascript/auth-resetpasswordforemail
- https://docs.r-wasm.org/webr/latest/serving.html
