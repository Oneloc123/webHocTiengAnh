# WebHocTiengAnh — bản nâng cấp

Ứng dụng học từ vựng tiếng Anh bằng flashcard, dùng HTML/CSS/JavaScript và lưu tiến độ trong `localStorage` của trình duyệt.

## Tính năng

- **Chọn chủ đề ngay trên màn hình học:** nút 📚 Chủ đề mở bảng lựa chọn bộ từ, hiển thị số lượng từ và tiến độ đã xem.
- **Các chế độ học:** 100 từ tổng hợp mỗi ngày; từ vựng tổng quát; từ vựng cơ bản cho mục tiêu dưới 65; từ vựng nâng cao cho mục tiêu từ 65 trở lên; cụm động từ; cụm danh từ.
- **Theo dõi riêng từng bộ:** tiến độ được lưu theo tên CSV gốc, giúp giữ tương thích với dữ liệu tiến độ đã lưu ở phiên bản trước.
- **Flashcard ngược Việt → Anh:** đổi giữa `EN → 🇻🇳` và `🇻🇳 → EN`.
- **Import CSV:** kéo thả hoặc chọn nhiều file CSV có cùng cấu trúc cột như `Từ vựng`, `Phiên âm`, `Nghĩa`, `Loại từ`, `Ví dụ`, `Ghi chú`. Có thể thêm cột `Chủ đề` để xuất hiện thêm các lựa chọn chủ đề.
- **Từ điển SQLite cục bộ:** có thể chọn file `.db/.sqlite` để bổ sung thông tin từ khi import CSV.
- **Giữ dữ liệu gốc:** tiến độ học và các từ đang lưu trong trình duyệt không bị xóa khi sắp xếp lại file.

## Cấu trúc thư mục

```text
webHocTiengAnh/
├── index.html
├── data/
│   ├── vocabulary-levels/
│   │   ├── Vocab_-_General_Vocab_-_Suitable_for_all_target_scores_2026-09-26.csv
│   │   ├── Basic_Vocab_-_Recommended_for_targets_below_65_2026-09-26.csv
│   │   └── Advanced_Vocab_-_Designed_for_targets_65_and_above_2026-09-26.csv
│   └── phrases/
│       ├── Phrasal_Verbs.csv
│       └── Noun_Phrases.csv
├── run_hocTiengAnh.bat
├── init
├── README.md
└── backup/
    └── index.before-upgrade.html
```

## Chạy trên Windows

1. Đảm bảo toàn bộ thư mục và file được giữ nguyên cấu trúc.
2. Cài Python 3 nếu máy chưa có.
3. Nhấn đúp `run_hocTiengAnh.bat`. Trình duyệt sẽ mở `http://127.0.0.1:8000/index.html`.
4. Để dừng máy chủ, đóng cửa sổ terminal đang chạy server.

Có thể mở website qua GitHub Pages hoặc một máy chủ HTTP/HTTPS để ứng dụng tự nạp các file CSV mặc định. Nếu mở trực tiếp bằng `file://`, trình duyệt sẽ chặn việc tự tải CSV.

## Ghi chú dữ liệu

Tên file gốc vẫn được dùng làm mã nguồn trong dữ liệu học, trong khi đường dẫn tải file được chuyển sang các thư mục tương ứng. Vì vậy, danh sách từ đã học, yêu thích và tiến độ theo bộ từ không bị đổi khóa chỉ vì sắp xếp thư mục.
