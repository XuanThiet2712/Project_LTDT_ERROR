# BUS MAP – UI/UX Refinement

## Phạm vi thay đổi
- Chuẩn hóa màu sắc, font chữ, nút, bảng dữ liệu và các control thông dụng thông qua `Forms/UiTheme.cs`.
- Điều chỉnh cửa sổ chính về kích thước khởi tạo 1366x768 và hạ kích thước tối thiểu để phù hợp màn hình nhỏ hơn.
- Thanh menu được thu gọn; vùng kết quả bên phải co giãn theo chiều rộng cửa sổ để ưu tiên diện tích bản đồ.
- Màn hình so sánh Dijkstra/A* hiển thị ba biểu đồ cột: độ dài đường đi (m), số giao lộ đã xét (đỉnh), thời gian thực thi (ms), có nhãn số liệu và đơn vị.
- Màn hình so sánh phương án xe buýt áp dụng cùng theme và kích thước mặc định gọn hơn.

## Bảo toàn chức năng
- Không sửa các lớp `Routing/RoadGraph.cs`, `Routing/PathFinder.cs`, `Routing/BusPlanner.cs` và `Routing/RoutePath.cs`.
- Không thay đổi công thức trọng số, heuristic, điều kiện dừng, cấu trúc dữ liệu đồ thị hoặc thuật toán tìm đường.
- Các thay đổi chủ yếu nằm ở giao diện, bố cục và trình bày số liệu.

## Kiểm tra
- Đã kiểm tra cấu trúc source và tính toàn vẹn gói ZIP.
- Môi trường tạo gói không có .NET SDK/MSBuild/Visual Studio nên chưa thể biên dịch hoặc chạy thử WinForms tại đây. Cần mở solution bằng Visual Studio trên Windows để xác nhận trực quan ở 1366x768 và 1920x1080.
