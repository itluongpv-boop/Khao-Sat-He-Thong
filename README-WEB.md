# KHẢO SÁT HỆ THỐNG — v1.1.0

Bản Web tiếng Việt, giao diện tối, ưu tiên thiết kế trên máy tính và có bố cục responsive cho tablet/điện thoại. Cloud/Firebase/đăng nhập chưa tích hợp theo yêu cầu.

## Cách dùng nhanh (không cần cài đặt)
- Mở thư mục `web/` hoặc `dist/`.
- Mở `index.html` bằng trình duyệt hiện đại, hoặc tải thư mục lên dịch vụ hosting tĩnh.
- Dữ liệu được lưu trên trình duyệt của thiết bị đang sử dụng. Nên thường xuyên xuất file JSON để sao lưu.
- Nếu dùng trên iPhone, nên triển khai trang HTTPS để lưu trữ cục bộ ổn định hơn.

## Đưa lên Web
Có thể tải toàn bộ nội dung trong `dist/` lên:
- Netlify Drop / Netlify static hosting
- Cloudflare Pages
- GitHub Pages
- Firebase Hosting (chỉ Hosting tĩnh; chưa bật Firebase Database/Auth)

Không cần backend. Địa chỉ web HTTPS sẽ được nhà cung cấp hosting cấp sau khi deploy.

## Chạy bằng mã nguồn
Yêu cầu Node.js 20+:
1. `npm install`
2. `npm run dev`
3. Mở URL localhost do Vite hiển thị.
4. `npm run build` để tạo lại thư mục `dist/`.

## Chức năng v1.1.0
- Tạo dự án, nhập khách hàng, địa điểm và ghi chú.
- Quản lý nhiều tầng; mặt bằng lưới theo mét.
- Công cụ chọn, kéo thả, tường, phòng, đo khoảng cách, đi dây và xóa.
- Danh mục camera, Wi-Fi, mạng, âm thanh và an ninh.
- Camera: MP, góc nhìn, góc quay, tiêu cự, tầm IR; vùng quan sát và DORI ước tính.
- Wi-Fi: bán kính phủ sóng tham khảo trên mặt bằng.
- Quản lý vật tư: mã, tên, đơn vị, số lượng, hao hụt, đơn giá.
- Dự toán: thiết bị + vật tư, hao hụt, chiết khấu, thuế và tổng cộng.
- Báo cáo khảo sát, in / lưu PDF từ trình duyệt.
- Xuất CSV mở bằng Excel, DXF hình học cơ bản, PNG và JSON.
- Tự động lưu bản nháp cục bộ khi thay đổi và lưu thủ công.
- Hoàn tác / làm lại trong phiên làm việc.

## Giới hạn cần biết
- Đây là bản Web cục bộ, không có tài khoản, phân quyền, đồng bộ Cloud hoặc chia sẻ dữ liệu giữa các thiết bị.
- CSV là định dạng bảng tính, chưa phải XLSX có nhiều sheet và định dạng Excel chuyên nghiệp.
- DXF xuất các hình học cơ bản (LINE/POINT/TEXT), chưa phải bộ bản vẽ AutoCAD hoàn chỉnh.
- Vùng phủ Wi-Fi và DORI là ước tính sơ bộ, không thay thế khảo sát RF/đo kiểm tại hiện trường. Công thức DORI dựa trên độ phân giải, tỷ lệ khung hình giả định 16:9, góc nhìn ngang và khoảng cách đã nhập.
- PDF được tạo qua tính năng In / Save as PDF của trình duyệt.
- Nên thử nghiệm trên dữ liệu mẫu và xuất JSON sao lưu trước khi sử dụng cho dự án thực tế.

## Định dạng dữ liệu
File dự án JSON có `schemaVersion: 2`; bản nhập cũ có `project` và `floors` vẫn được chấp nhận.


## Bổ sung v1.1.0
- Nhập ảnh mặt bằng JPG/PNG làm nền tham chiếu cho từng tầng.
- Tự tối ưu ảnh nền trước khi lưu để hạn chế dung lượng dữ liệu đồng bộ Firestore.
- Hỗ trợ thao tác canvas bằng chuột/cảm ứng, kéo mặt bằng, zoom bánh xe và pinch hai ngón; lưu bản vẽ sau khi kết thúc kéo thiết bị.
- Ảnh nền là tài liệu tham chiếu; người dùng vẫn cần hiệu chuẩn tỷ lệ và kiểm tra số đo. Phiên bản này chưa tự động nhận dạng AI hoặc dựng CAD/3D từ ảnh.
