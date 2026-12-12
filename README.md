# Minimon Audio Library

Kho âm thanh dùng chung cho Minimon Battle (GAS và Vercel).

## Hiện trạng

- BGM: 53 file MP3 đã được đưa vào manifest.
- Battle: 40 track, tag `battle`.
- Menu: 13 track, tag `menu`.
- SFX: chưa có; sẽ bổ sung dần khi có file đã chọn lọc.
- Manifest: [manifest.json](./manifest.json).

## Cấu trúc dự kiến

```text
BGM/
  Menu/
  Battle/
  RPG/
  Other/
SFX/
  Battle/
  Skill/
  Minimon/
  UI/
  Environment/
manifest.json
README.md
```

Chỉ tạo thư mục khi có tài nguyên thực tế; không cần placeholder hoặc file âm thanh giả.

## Manifest schema

Manifest hiện là một JSON array. Mỗi track có các trường:

| Field | Ý nghĩa |
|---|---|
| `id` | ID ổn định, duy nhất; không đổi sau khi đã được game tham chiếu |
| `name` | Tên hiển thị |
| `type` | Loại tài nguyên: `BGM` hoặc `SFX` |
| `category` | Nhóm/thư mục, ví dụ `Battle`, `Menu`, `Skill` |
| `tag` | Nhãn phát nhạc tương thích khái niệm AudioHub, ví dụ `battle`, `menu` |
| `file` | Đường dẫn tương đối trong repository |
| `url` | URL HTTPS công khai tới file trên GitHub Raw |
| `mime` | MIME type |
| `kb` | Dung lượng xấp xỉ, KB |
| `loop` | Có lặp lại khi phát hay không |
| `vol` | Hệ số âm lượng riêng của track |
| `v` | Phiên bản tài nguyên; tăng khi thay file nhưng giữ nguyên ID |
| `enabled` | Bật/tắt track khỏi danh sách phát |

## URL phân phối

URL file được tạo theo mẫu:

`https://raw.githubusercontent.com/quangvt221-ux/minimon-audio/main/{file}`

Nên dùng URL trong trường `url` của manifest thay vì tự ghép đường dẫn ở từng nơi trong game.

## Tương thích AudioHub hiện tại

AudioHub GAS hiện tại trong `minimongame/audio.html` gọi hai hàm Apps Script:

- `audioManifest()`: trả danh sách track dạng JSON.
- `audioTrack(id)`: trả dữ liệu audio Base64.

Stub hiện tại đọc Google Sheets Manifest và tải file từ Google Drive bằng `fileId`. Vì vậy, manifest GitHub mới **chưa thể thay trực tiếp** cho Google Sheets/Drive trong phiên bản AudioHub hiện tại.

Vercel build game từ `minimongame/Index.html` qua `vercel-app/scripts/build-client.mjs`. Phần AudioHub hiện dùng `google.script.run`, nên Vercel cũng cần một adapter đọc manifest và tải trực tiếp URL trước khi chuyển sang dùng kho này.

Khi tích hợp, cần giữ nguyên API công khai phía client (`AUDIO.init`, `playBgm`, `next`, `pause`, `resume`, `setVolume`, `setMuted`, `duck`, `unduck`, `list`, `nowPlaying`) để tránh ảnh hưởng các màn chơi. Google Sheets/Drive AudioHub nên được giữ làm fallback trong giai đoạn chuyển đổi.

## Quy tắc bổ sung tài nguyên

1. Đặt file vào đúng thư mục và giữ tên file ổn định.
2. Thêm một object vào `manifest.json` với `id` duy nhất.
3. Đảm bảo `file` trùng chính xác đường dẫn và chữ hoa/thường.
4. Dùng `enabled: true` cho tài nguyên được phép phát.
5. Nếu thay nội dung file mà giữ nguyên `id`, tăng `v` để cache phía client làm mới.
6. Không xóa/đổi `id` đã được game sử dụng nếu chưa rà soát tham chiếu.
7. Chỉ thêm âm thanh đã chọn lọc và có quyền sử dụng phù hợp.

## Lưu ý về metadata ban đầu

Các track hiện tại được gán `loop: true`, `vol: 1` và tag theo thư mục dựa trên cấu trúc đang có. Đây là giá trị khởi tạo để quản lý; cần nghe/kiểm thử từng track trước khi tinh chỉnh loop point, âm lượng hoặc ngữ cảnh sử dụng trong game.
