# Reaction Training — Terms & Privacy

Bộ tài liệu tiếng Anh được viết ngày 05/12/2026 sau khi đối chiếu source Reaction
Training và cách trình bày bộ pháp lý AR Drawing Sketchar. Không sửa app AR Drawing.

## File

- `index.html`: Privacy Policy, trang tĩnh để đưa lên web.
- `terms.html`: Terms of Use.
- `styles.css`: giao diện dùng chung, thích ứng điện thoại và hỗ trợ in.
- `privacy-policy.md`, `terms-of-use.md`: bản nội dung để chỉnh sửa/copy.
- `REVIEW.md`: bằng chứng source, nguồn đối chiếu và các việc trước phát hành.

Thông tin nhà phát triển dùng theo AR Drawing: **KhoaiStore**,
**hvdevelopapplication@gmail.com**. Tên trong tài liệu là **Reaction Training**,
đồng thời giải thích tên hiển thị Android hiện tại là **Reaction Lab**, package
`com.khoaidev.reactiontraining`.

## Repo và trang công khai

- Repo riêng: https://github.com/hoangvietonline/Reaction_Training_Privacy_Policy
- Privacy Policy: https://hoangvietonline.github.io/Reaction_Training_Privacy_Policy/
- Terms of Use: https://hoangvietonline.github.io/Reaction_Training_Privacy_Policy/terms.html

GitHub Pages dùng nhánh `main`, thư mục gốc. HTML không dùng JavaScript,
font/tài nguyên từ xa hoặc công cụ theo dõi; `.nojekyll` phục vụ file tĩnh.

Thư mục này có `.git` riêng và được `.gitignore` của app Android bỏ qua.
Commit/push từ thư mục này; không đưa mã nguồn Android hoặc khóa ký vào repo policy.
Ứng dụng mở hai trang này từ Cài đặt và màn Premium, kể cả khi Billing chưa được cấu hình.

Khi sửa nội dung, đồng bộ cả HTML và Markdown, cập nhật ngày và đối chiếu lại bản
release thực tế. Bản hiện tại mô tả AdMob rewarded, UMP và Google Play Billing Premium trọn đời.
Rà soát lại khi thay đổi SDK hoặc cách xử lý dữ liệu.
